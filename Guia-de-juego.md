<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Guía de juego</h1>
<h2>Modos de juego</h2>
<p>El menú principal se maneja con el teclado:</p>

Tecla | Modo | Qué hace
-- | -- | --
L | Local | Empieza un partido para dos jugadores en esta computadora.
H | Anfitrión | Abre el puerto UDP 5000 y espera a un invitado. Esta computadora juega como Jugador 1 y calcula toda la física.
C | Invitado | Pide la IP del anfitrión en un cuadro de diálogo y se conecta. Juega como Jugador 2.


<p>Mientras el juego está en pausa el reloj y la física se detienen. Al invitado se le muestra el cartel "PARTIDA PAUSADA POR EL ANFITRION".</p>
<h2>Jugar en red paso a paso</h2>
<ol>
<li><strong>Antes de empezar:</strong> las dos computadoras deben estar en la misma red local, con la misma versión del juego, y el firewall del anfitrión debe permitir UDP en el puerto 5000.</li>
<li><strong>Anfitrión:</strong> presiona <code>H</code>. Aparece "PARTIDA HOSPEDADA" con la IP y el puerto UDP para compartir.</li>
<li><strong>Invitado:</strong> presiona <code>C</code>, escribe la IP del anfitrión en el cuadro de diálogo y confirma. Si cancela o deja el campo vacío, vuelve al menú.</li>
<li>La pantalla "CONECTANDO A LA PARTIDA" reintenta durante 15 segundos como máximo. Al conectarse, el partido empieza solo.</li>
<li>Durante el partido, el invitado solo puede mover a su jugador. El anfitrión controla la pausa, el reinicio y el final del partido; el invitado ve "Esperando al anfitrion" en la pantalla de resultado.</li>
<li>Si la conexión se pierde o hay un error, aparece "NO SE PUDO CONTINUAR" con el motivo, y <code>ESC</code> vuelve al menú.</li>
</ol>
<p>Para el detalle técnico, ver <a href="https://claude.ai/chat/Red-UDP">Red UDP</a>; para lo que el modo en red no hace, ver <a href="https://claude.ai/chat/Limitaciones-conocidas">Limitaciones conocidas</a>.</p></body></html><!--EndFragment-->
</body>
</html># Guía de juego

## Modos de juego

El menú principal se maneja con el teclado:

| Tecla | Modo | Qué hace |
|---|---|---|
| `L` | Local | Empieza un partido para dos jugadores en esta computadora. |
| `H` | Anfitrión | Abre el puerto UDP 5000 y espera a un invitado. Esta computadora juega como Jugador 1 y calcula toda la física. |
| `C` | Invitado | Pide la IP del anfitrión en un cuadro de diálogo y se conecta. Juega como Jugador 2. |

## Controles

| Acción | Jugador 1 (derecha) | Jugador 2 (izquierda) |
|---|---|---|
| Mover a la izquierda | Flecha izquierda | A |
| Mover a la derecha | Flecha derecha | D |
| Saltar | Flecha arriba | W |
| Patear | P | Tab |

- En modo local, cada jugador usa su columna.
- En modo red, el anfitrión es siempre el Jugador 1 y el invitado siempre el Jugador 2. El invitado usa A, D, W y Tab en su propia computadora.
- El Jugador 1 aparece a la derecha y mira hacia la izquierda; el Jugador 2 aparece a la izquierda y mira hacia la derecha. Cada uno anota en el arco del lado contrario al que defiende: el Jugador 1 marca en el arco izquierdo y el Jugador 2 en el derecho.

## Pantalla de juego

- **Marcador** (arriba, centro): primero los goles del Jugador 2 (izquierda) y después los del Jugador 1 (derecha).
- **Reloj** (debajo del marcador): cuenta regresiva en formato `mm:ss`; se pone rojo en los últimos 10 segundos.
- **Viento** (arriba a la izquierda): intensidad entera y dirección (`->` hacia la derecha, `<-` hacia la izquierda), o "Sin viento".
- La ventana se puede redimensionar; la cancha mantiene su proporción y se agregan franjas negras si hace falta.

## Flujo de una partida

1. Con `L`, o cuando el invitado se conecta al anfitrión, el partido empieza con el reloj en 1:00.
2. Cada gol suma un punto y devuelve a los dos jugadores y a la pelota a sus posiciones iniciales (no hay pausa ni repetición).
3. Al llegar el reloj a cero, el partido termina solo y se muestra la pantalla de resultado: gana quien tenga más goles o "EMPATE".
4. En la pantalla de resultado, Enter o Espacio empiezan un partido nuevo y `ESC` vuelve al menú principal.

## Pausa

`ESC` abre y cierra el menú de pausa (solo en modo local y para el anfitrión). Se elige con las flechas arriba/abajo o W/S (la selección se detiene en la primera y la última opción) y se confirma con Enter o Espacio.

| Opción | Efecto |
|---|---|
| Continuar | Vuelve al partido. |
| Reiniciar | Pone el marcador en 0, el reloj en 1:00 y reposiciona todo. |
| Finalizar | Termina el partido de inmediato y muestra el resultado. |

Mientras el juego está en pausa el reloj y la física se detienen. Al invitado se le muestra el cartel "PARTIDA PAUSADA POR EL ANFITRION".

## Jugar en red paso a paso

1. **Antes de empezar:** las dos computadoras deben estar en la misma red local, con la misma versión del juego, y el firewall del anfitrión debe permitir UDP en el puerto 5000.
2. **Anfitrión:** presiona `H`. Aparece "PARTIDA HOSPEDADA" con la IP y el puerto UDP para compartir.
3. **Invitado:** presiona `C`, escribe la IP del anfitrión en el cuadro de diálogo y confirma. Si cancela o deja el campo vacío, vuelve al menú.
4. La pantalla "CONECTANDO A LA PARTIDA" reintenta durante 15 segundos como máximo. Al conectarse, el partido empieza solo.
5. Durante el partido, el invitado solo puede mover a su jugador. El anfitrión controla la pausa, el reinicio y el final del partido; el invitado ve "Esperando al anfitrion" en la pantalla de resultado.
6. Si la conexión se pierde o hay un error, aparece "NO SE PUDO CONTINUAR" con el motivo, y `ESC` vuelve al menú.

Para el detalle técnico, ver [[Red UDP](https://claude.ai/chat/Red-UDP)](Red-UDP); para lo que el modo en red no hace, ver [[Limitaciones conocidas](https://claude.ai/chat/Limitaciones-conocidas)](Limitaciones-conocidas).