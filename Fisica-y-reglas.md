<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Física y reglas</h1>
<p>Las unidades son las del mundo de juego (800 x 480): posiciones en unidades, velocidades en unidades por segundo y aceleraciones en unidades por segundo al cuadrado. El suelo está en <code>y = 10</code>. Los valores salen de las constantes de <code>Jugador</code>, <code>Pelota</code>, <code>Partido</code> y <code>GameplayManager</code>.</p>
<h2>Partido</h2>

Regla | Valor
-- | --
Duración | 60 s (el reloj se muestra en mm:ss, en rojo en los últimos 10 s)
Ganador | Quien tenga más goles al terminar; si hay igualdad, empate
Después de un gol | Jugadores y pelota vuelven a su posición inicial; el marcador y el reloj siguen
Reiniciar partido | Marcador en 0, reloj en 60 s, viento en 0 y todo reposicionado


<p>La velocidad horizontal de la pelota se pone en 0 cuando es menor que 1 y no hay viento.</p></body></html><!--EndFragment-->
</body>
</html># Física y reglas

Las unidades son las del mundo de juego (800 x 480): posiciones en unidades, velocidades en unidades por segundo y aceleraciones en unidades por segundo al cuadrado. El suelo está en `y = 10`. Los valores salen de las constantes de `Jugador`, `Pelota`, `Partido` y `GameplayManager`.

## Partido

| Regla | Valor |
|---|---|
| Duración | 60 s (el reloj se muestra en `mm:ss`, en rojo en los últimos 10 s) |
| Ganador | Quien tenga más goles al terminar; si hay igualdad, empate |
| Después de un gol | Jugadores y pelota vuelven a su posición inicial; el marcador y el reloj siguen |
| Reiniciar partido | Marcador en 0, reloj en 60 s, viento en 0 y todo reposicionado |

Posiciones iniciales: Jugador 1 en `x = 640`, Jugador 2 en `x = 110`, pelota en `x = 387.5`, `y = 260`.

## Jugadores

| Parámetro | Valor |
|---|---|
| Tamaño del sprite | 50 x 60 |
| Hitbox del cuerpo | Círculo de radio 20 centrado en el sprite |
| Velocidad horizontal | 130 |
| Salto (velocidad inicial) | 275 (solo si está en el suelo) |
| Gravedad | -750 |
| Límites de la cancha (posición `x` del sprite) | de 44 a 700 |

**Choque entre jugadores.** Si los círculos se superponen, cada uno se desplaza la mitad de la superposición en sentidos opuestos. Si uno queda por encima del otro, se considera apoyado (velocidad vertical 0 y en el suelo).

**Patada.** Dura 0,35 s y no se puede reiniciar mientras está en curso. El botín tiene una hitbox propia (círculo de radio 10) que se extiende hacia adelante y arriba siguiendo `sin(progreso · π)`, y gira de -15° a 60°. Cada patada puede golpear la pelota **una sola vez**.

## Pelota

| Parámetro | Valor |
|---|---|
| Tamaño y hitbox | 25 x 25, círculo de radio 12,5 |
| Gravedad | -750 |
| Rebote contra el piso y las paredes laterales | 62 % de la velocidad |
| Fricción con el piso | La velocidad horizontal se multiplica por 0,95 **en cada cuadro** en que la pelota está en el suelo (ver [[Limitaciones conocidas](https://claude.ai/chat/Limitaciones-conocidas)](Limitaciones-conocidas)) |
| Efecto del viento en el aire | 85 % del efecto en el suelo |
| Límites horizontales | de 0 a 775 |

### Patada

| | Pelota quieta | Pelota en movimiento |
|---|---|---|
| Criterio | Velocidad horizontal ≤ 30 | Velocidad horizontal > 30 |
| Ángulo de salida | 55° | 30° |
| Potencia inicial | 800 | 900 |

La potencia final es la inicial menos hasta 200, de forma proporcional a la distancia entre los centros del botín y la pelota (máxima pérdida si apenas se tocan). La pelota sale en la dirección hacia la que mira el jugador y recibe un giro de 220. Si ambos botines tocan la pelota en la misma actualización, solo se aplica la del Jugador 1.

### Pellizco, empuje y cabezazo

En cada paso de simulación se resuelven en este orden: primero el pellizco o el empuje de cuerpo y después el cabezazo. Mientras dura la inmunidad de colisión (0,35 s tras un pellizco) se ignoran los tres.

| Situación | Resultado |
|---|---|
| La pelota toca a ambos jugadores, o toca a uno y queda atrapada entre los dos | **Pellizco**: velocidad horizontal 0, vertical 450 hacia arriba, sin giro, e inmunidad de 0,35 s. "Atrapada" significa que la pelota está entre los centros de ambos jugadores, que estos están a 65 unidades o menos entre sí, y que la pelota no está sobre la cabeza del que la toca. |
| La pelota toca a un jugador por el cuerpo (no por encima de la cabeza) | **Empuje**: se la separa horizontalmente y sale con velocidad 25 más la velocidad horizontal con la que el jugador se acerca a ella. |
| La pelota toca a un jugador y está por encima de su cabeza (más de 35 unidades sobre su base) | **Cabezazo**: la pelota sale en la dirección que va del centro del jugador al centro de la pelota, con velocidad 430. |

## Arcos y goles

| Elemento | Valor |
|---|---|
| Travesaño izquierdo | Rectángulo de `x = 0`, `y = 130`, 45 de ancho y 6 de alto |
| Travesaño derecho | El mismo rectángulo, del lado derecho (`x = 755`) |
| Gol | La pelota por debajo de `y = 120` y a menos de 17 unidades de la línea de fondo (hacia adentro del arco) |
| Quién suma | El arco izquierdo da el punto al Jugador 1; el derecho, al Jugador 2 |

**Travesaño.** Si la pelota cae sobre él, se apoya arriba y gira (±40). Si permanece más de 0,6 s apoyada, sale hacia la cancha con velocidad horizontal de 100. Si lo golpea desde abajo, rebota hacia abajo con el 50 % de la velocidad vertical.

## Viento

El viento afecta solo a la pelota, no a los jugadores.

| Parámetro | Valor |
|---|---|
| Intensidad objetivo | Un valor aleatorio entre -5 y 5 |
| Cambio de objetivo | Cada 4 a 9 s |
| Rapidez de transición | 2,5 unidades de intensidad por segundo |
| Aceleración sobre la pelota | intensidad x 12 (máximo 60 unidades por segundo al cuadrado) |
| Giro | Con la pelota en el suelo, el viento la hace rodar (20 por unidad de aceleración) |
| Indicador | Intensidad redondeada y dirección; "Sin viento" si es 0 |

La velocidad horizontal de la pelota se pone en 0 cuando es menor que 1 y no hay viento.