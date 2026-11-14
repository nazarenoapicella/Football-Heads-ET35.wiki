<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Red UDP</h1>
<p>El modo en red conecta dos computadoras de la misma red local mediante sockets UDP (<code>java.net.DatagramSocket</code>). Usa una arquitectura de <strong>anfitrión autoritativo</strong>:</p>
<ul>
<li>El <strong>anfitrión</strong> (Jugador 1) ejecuta toda la simulación, incluida la del Jugador 2 a partir de los controles que recibe.</li>
<li>El <strong>invitado</strong> (Jugador 2) no simula: envía sus controles y dibuja la última "fotografía" del estado que le llega.</li>
</ul>
<h2>Parámetros</h2>

Parámetro | Valor | Dónde
-- | -- | --
Puerto del anfitrión | UDP 5000 (fijo, no se puede cambiar desde el juego) | ServidorUDP.PUERTO_POR_DEFECTO
Puerto del invitado | Libre, asignado por el sistema | ClienteUDP
Tamaño del búfer de recepción | 1200 bytes | Ambos
Codificación | Texto UTF-8, campos separados por \| | Ambos
Frecuencia de envío del estado | 30 por segundo (cada 1/30 s) | FootballHeads
Frecuencia de envío de controles | Un mensaje por cuadro de renderizado del invitado | FootballHeads
Reintento de conexión | Cada 500 ms | ClienteUDP
Tiempo máximo para conectar | 15 s | ClienteUDP
Tiempo límite sin datos | 6 s (en ambos lados) | ServidorUDP, ClienteUDP

</body></html><!--EndFragment-->
</body>
</html>