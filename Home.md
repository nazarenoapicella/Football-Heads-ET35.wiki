<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Football Heads - ET35</h1>
<p>Videojuego de fútbol arcade 2D inspirado en el género <strong>Football Heads</strong>, desarrollado en Java con <strong>LibGDX</strong> por estudiantes de la ET35. Dos jugadores se enfrentan en partidos de 1 minuto, en una misma computadora o en red local (LAN) entre dos computadoras.</p>
<p>Esta wiki describe el juego <strong>tal como está implementado hoy</strong>. El historial de cambios está en el <a href="https://github.com/nazarenoapicella/Football-Heads-ET35/blob/main/CHANGELOG.md">CHANGELOG</a> del repositorio.</p>
<h2>Contenido</h2>

Página | Qué encontrás
-- | --
Guía de juego | Modos, controles, menús y flujo de una partida.
Arquitectura | Módulos, clases, máquina de estados y ciclo de cada cuadro.
Física y reglas | Valores y comportamiento de jugadores, pelota, viento, arcos y goles.
Red UDP | Cómo se conectan las computadoras y qué mensajes intercambian.
Compilar y ejecutar | Requisitos, tareas de Gradle y empaquetado.
Limitaciones conocidas | Qué no hace el juego o hace con restricciones.


<h2>Integrantes</h2>
<p>Apicella Nazareno, Bartero Lautaro, Manteiga Agustin, Mihovilcevic Mirko y Navarro Patricio.</p></body></html><!--EndFragment-->
</body>
</html># Football Heads - ET35

Videojuego de fútbol arcade 2D inspirado en el género **Football Heads**, desarrollado en Java con **LibGDX** por estudiantes de la ET35. Dos jugadores se enfrentan en partidos de 1 minuto, en una misma computadora o en red local (LAN) entre dos computadoras.

Esta wiki describe el juego **tal como está implementado hoy**. El historial de cambios está en el [[CHANGELOG](https://github.com/nazarenoapicella/Football-Heads-ET35/blob/main/CHANGELOG.md)](https://github.com/nazarenoapicella/Football-Heads-ET35/blob/main/CHANGELOG.md) del repositorio.

## Contenido

| Página | Qué encontrás |
|---|---|
| [[Guía de juego](https://claude.ai/chat/Guia-de-juego)](Guia-de-juego) | Modos, controles, menús y flujo de una partida. |
| [[Arquitectura](https://claude.ai/chat/Arquitectura)](Arquitectura) | Módulos, clases, máquina de estados y ciclo de cada cuadro. |
| [[Física y reglas](https://claude.ai/chat/Fisica-y-reglas)](Fisica-y-reglas) | Valores y comportamiento de jugadores, pelota, viento, arcos y goles. |
| [[Red UDP](https://claude.ai/chat/Red-UDP)](Red-UDP) | Cómo se conectan las computadoras y qué mensajes intercambian. |
| [[Compilar y ejecutar](https://claude.ai/chat/Compilar-y-ejecutar)](Compilar-y-ejecutar) | Requisitos, tareas de Gradle y empaquetado. |
| [[Limitaciones conocidas](https://claude.ai/chat/Limitaciones-conocidas)](Limitaciones-conocidas) | Qué no hace el juego o hace con restricciones. |

## Datos rápidos

| | |
|---|---|
| Lenguaje | Java (código compatible con Java 8; Gradle se ejecuta con JDK 21) |
| Framework | LibGDX 1.14.2 con backend LWJGL3 |
| Mundo de juego | 800 x 480 unidades, ventana inicial de 640 x 480 |
| Duración del partido | 60 segundos |
| Red | UDP, puerto 5000, un anfitrión y un invitado |
| Repositorio | https://github.com/nazarenoapicella/Football-Heads-ET35 |

## Integrantes

Apicella Nazareno, Bartero Lautaro, Manteiga Agustin, Mihovilcevic Mirko y Navarro Patricio.