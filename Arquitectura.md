<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Arquitectura</h1>
<h2>Módulos</h2>
<p>El proyecto Gradle tiene dos módulos, generados con gdx-liftoff:</p>

Módulo | Contenido
-- | --
core | Todo el juego: lógica, física, red y dibujo. Código en core/src/main/java/com/apicella/footballheads/.
lwjgl3 | Lanzador de escritorio (Lwjgl3Launcher, StartupHelper), empaquetado y recursos de la ventana.


<p>Los sprites se dibujan a un tamaño mucho menor que el de la imagen (jugador de 50 x 60, botín de 20 x 20, pelota de 25 x 25). <code>assets/assets.txt</code> lo genera la tarea Gradle <code>generateAssetList</code> y está excluido del control de versiones.</p></body></html><!--EndFragment-->
</body>
</html># Arquitectura

## Módulos

El proyecto Gradle tiene dos módulos, generados con gdx-liftoff:

| Módulo | Contenido |
|---|---|
| `core` | Todo el juego: lógica, física, red y dibujo. Código en `core/src/main/java/com/apicella/footballheads/`. |
| `lwjgl3` | Lanzador de escritorio (`Lwjgl3Launcher`, `StartupHelper`), empaquetado y recursos de la ventana. |

Los recursos del juego están en la carpeta `assets/` de la raíz y se cargan con `Gdx.files.internal`.

## Clases de `core`

| Clase | Responsabilidad |
|---|---|
| `FootballHeads` | Punto de entrada de LibGDX (`ApplicationAdapter`). Maneja la máquina de estados, los tres modos de juego, los menús, la red (crea y cierra `ServidorUDP` y `ClienteUDP`) y todo el texto en pantalla. |
| `Partido` | Reúne `Jugador` x2, `Pelota` y `GameplayManager`. Ejecuta un paso de simulación, aplica las reglas (travesaños, goles, reinicios), lleva el reloj y convierte su estado en un `EstadoPartidaRed` (y viceversa). No dibuja nada. |
| `Jugador` | Movimiento, salto, gravedad, animación y hitbox del botín, colisión con el otro jugador y dibujo. Guarda sus propias órdenes (`actualizarControles`). |
| `Pelota` | Física de la pelota (viento, rebotes, rotación), patadas, cabezazos, empuje, pellizco y travesaños, y dibujo. |
| `GameplayManager` | Marcador y viento. |
| `ControlesFlechas`, `ControlesWASD` | Leen el teclado y llaman a `Jugador.actualizarControles`. Cada `Jugador` desconoce de dónde vienen sus órdenes. |

Paquete `red`:

| Clase | Responsabilidad |
|---|---|
| `ServidorUDP` | Hilo del anfitrión: recibe `CONECTAR` y `ENTRADA`, guarda la última entrada válida y envía los estados. |
| `ClienteUDP` | Hilo del invitado: reintenta `CONECTAR`, envía `ENTRADA` y guarda el último `ESTADO` recibido. |
| `EstadoPartidaRed` | Objeto inmutable con la "fotografía" completa de la partida y su conversión a/desde texto. |
| `EntradaJugadorRed` | Objeto inmutable con los controles del invitado y su conversión a/desde texto. |
| `RedUtils` | Obtiene la IPv4 que el anfitrión muestra en pantalla. |

La lógica del juego corre únicamente en el hilo de renderizado de LibGDX. Los hilos de red reciben datagramas y dejan el resultado en `AtomicReference` o campos `volatile` (última entrada del invitado, último estado del anfitrión) para que el hilo principal los consulte; el hilo del servidor también responde `ACEPTADO` o `RECHAZADO`.

## Máquina de estados de `FootballHeads`

```mermaid
stateDiagram-v2
    [*] --> MENU
    MENU --> JUGANDO: L (local)
    MENU --> ESPERANDO_INVITADO: H (anfitrión)
    MENU --> CONECTANDO: C + IP (invitado)
    ESPERANDO_INVITADO --> JUGANDO: invitado conectado
    ESPERANDO_INVITADO --> MENU: ESC
    CONECTANDO --> MENU: ESC
    CONECTANDO --> JUGANDO: estado recibido del anfitrión (o PAUSA / FINALIZADO, según lo que informe)
    JUGANDO --> PAUSA: ESC (local o anfitrión)
    JUGANDO --> FINALIZADO: reloj en cero
    PAUSA --> JUGANDO: Continuar / Reiniciar / ESC
    PAUSA --> FINALIZADO: Finalizar
    FINALIZADO --> JUGANDO: Enter o Espacio
    FINALIZADO --> MENU: ESC
    MENU --> ERROR: no se pudo abrir el puerto o IP inválida
    CONECTANDO --> ERROR: rechazo, sin respuesta o falla
    JUGANDO --> ERROR: conexión perdida
    PAUSA --> ERROR: conexión perdida (solo invitado)
    FINALIZADO --> ERROR: conexión perdida (solo invitado)
    ERROR --> MENU: ESC
```

En el invitado, los estados `JUGANDO`, `PAUSA` y `FINALIZADO` no los decide el teclado sino el campo de estado de cada mensaje `ESTADO` del anfitrión (ver [[Red UDP](https://claude.ai/chat/Red-UDP)](Red-UDP)). Por eso el invitado no tiene transiciones por `ESC` en esos tres estados.

## Ciclo de cada cuadro

`render()` calcula `delta = Gdx.graphics.getDeltaTime()`, ejecuta `actualizar(delta)` y luego `dibujar()`.

En `JUGANDO`, un paso de `Partido.actualizar(delta)` hace, en este orden:

1. Descuenta el reloj y actualiza el viento.
2. Actualiza a los dos jugadores (entrada, gravedad, límites de cancha, animación de pateo) y mueve la pelota.
3. Resuelve la colisión entre jugadores.
4. Resuelve pelota contra jugadores (pellizco o empuje de cuerpo).
5. Procesa cabezazos y después patadas.
6. Resuelve los travesaños de ambos arcos.
7. Comprueba si hubo gol.

El paso usa el `delta` real de cada cuadro: no hay un paso de simulación fijo (ver [[Limitaciones conocidas](https://claude.ai/chat/Limitaciones-conocidas)](Limitaciones-conocidas)).

**Modo anfitrión:** además, cada cuadro aplica la última entrada recibida del invitado al `Jugador` 2 y, cada 1/30 s, envía un `ESTADO`. El envío continúa durante la pausa y la pantalla de resultado.
**Modo invitado:** no ejecuta `Partido.actualizar`; en cada cuadro envía sus controles y aplica el último `ESTADO` recibido con `Partido.aplicarEstadoRemoto`.

## Dibujo

`FootballHeads.dibujar()` usa un único `SpriteBatch`, una cámara ortográfica y un `FitViewport` de 800 x 480. El fondo, los jugadores, la pelota y el texto se dibujan en ese orden; el texto usa una sola `BitmapFont` escalada según cada uso. `Jugador` y `Pelota` contienen su propio método `dibujar`.

## Recursos (`assets/`)

| Archivo | Tamaño en píxeles | Uso |
|---|---|---|
| `MapaReferencia.jpeg` | 1600 x 954 | Fondo de la cancha |
| `nazaNeutro.png` | 1024 x 1536 | Sprite del Jugador 1 (derecha) |
| `mirkoNeutro.png` | 1161 x 1354 | Sprite del Jugador 2 (izquierda) |
| `botin.png` | 1161 x 1354 | Botín de ambos jugadores (se anima al patear) |
| `pelota.png` | 407 x 397 | Pelota |

Los sprites se dibujan a un tamaño mucho menor que el de la imagen (jugador de 50 x 60, botín de 20 x 20, pelota de 25 x 25). `assets/assets.txt` lo genera la tarea Gradle `generateAssetList` y está excluido del control de versiones.