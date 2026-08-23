# Propuesta del Proyecto - Football Heads ET35

## 1. Introducción

### 1.1 Objetivo
El objetivo del trabajo final es desarrollar un videojuego de fútbol arcade en 2D para PC, inspirado en la serie de juegos de navegador Football Heads, adaptándolo a las posibilidades y conocimientos del grupo.

El juego estará basado en partidos de fútbol simples y rápidos, en los que los jugadores deberán desplazarse, saltar y golpear una pelota para intentar marcar goles. Se buscará mantener las características principales del género, como la vista lateral en 2D, la física de la pelota, los rebotes y la interacción entre los jugadores, pero sin intentar reproducir exactamente todos los elementos del juego original.

Una característica fundamental de la propuesta será la incorporación de un modo multijugador en red, permitiendo que dos computadoras se conecten y que los jugadores puedan participar simultáneamente en una misma partida.

El proyecto será desarrollado utilizando Java como lenguaje de programación (Versión del Eclipse del laboratorio). Para la comunicación entre las computadoras se investigarán y utilizarán las herramientas de comunicación en red disponibles en Java, priorizando una implementación que pueda ser comprendida y desarrollada por el grupo.

El objetivo principal no será obtener un videojuego con gráficos profesionales, sino conseguir que las mecánicas principales y especialmente la comunicación en red funcionen correctamente. Los aspectos gráficos y visuales se mantendrán inicialmente simples para poder concentrar el trabajo en la programación y posteriormente mejorarlos si el tiempo y los conocimientos adquiridos lo permiten.

El proyecto permitirá aplicar conocimientos de programación y, al mismo tiempo, investigar nuevos contenidos que todavía no fueron desarrollados completamente en clase, especialmente aquellos relacionados con la programación de videojuegos, gráficos 2D y comunicación entre computadoras mediante una red.

### 1.2 Alcance
El alcance del proyecto comprende el desarrollo de una versión simplificada y funcional de un videojuego de fútbol arcade 2D.

**Alcance mínimo obligatorio:**
- Desarrollo del juego utilizando Java.
- Creación de una cancha en 2D.
- Incorporación de dos jugadores.
- Movimiento horizontal de los jugadores.
- Posibilidad de saltar.
- Incorporación de una pelota con movimiento y rebotes.
- Detección de colisiones básicas entre jugadores, pelota y elementos de la cancha.
- Incorporación de dos arcos.
- Detección de goles.
- Contador de goles.
- Implementación de una partida con duración determinada.
- Implementación de la comunicación en red entre dos computadoras.
- Posibilidad de que ambos jugadores participen simultáneamente en una misma partida.
- Sincronización de las acciones y posiciones principales de los jugadores y de la pelota entre los equipos conectados.

**Alcance deseable** (si el funcionamiento básico está correctamente implementado):
- Mejoras en la representación gráfica.
- Animaciones simples.
- Diferentes escenarios o canchas.
- Selección de personajes.
- Diferentes equipos o apariencias.
- Efectos de sonido.
- Menús.
- Diferentes modos de juego.
- Mejoras en la física de la pelota.
- Algún sistema sencillo de juego contra la computadora.
- Posibilidad de agregar reglas o modificaciones inspiradas en las versiones originales de Football Heads.

Estas características serán secundarias respecto del funcionamiento del juego y de la comunicación en red. En caso de no poder completar todos los elementos deseables, se considerará cumplido el objetivo principal si se obtiene una partida 2D funcional para dos jugadores conectados mediante una red, desarrollada en Java.

## 2. Descripción de la propuesta

La propuesta consiste en desarrollar un videojuego de fútbol arcade 2D inspirado en Football Heads, pero realizando una versión propia y simplificada. El juego tendrá una vista lateral y una cancha de dimensiones reducidas. Cada jugador controlará un personaje que podrá desplazarse horizontalmente, saltar y golpear la pelota. El objetivo será marcar goles en el arco contrario antes de que finalice el tiempo de la partida.

La propuesta no busca desarrollar un simulador de fútbol realista, sino un juego sencillo basado principalmente en la interacción entre los jugadores y la pelota. La física de la pelota y las colisiones serán una parte importante del funcionamiento, ya que permitirán generar rebotes y diferentes trayectorias.

Una diferencia importante respecto de la idea original será la implementación del multijugador en red como uno de los principales objetivos técnicos del proyecto. La intención es que los jugadores puedan utilizar dos computadoras conectadas a una misma red y participar en una misma partida.

El desarrollo se realizará de manera progresiva, comenzando por una versión local y funcional del juego y posteriormente incorporando la comunicación en red. De esta manera, se podrá comprobar el funcionamiento de cada parte antes de integrar todo el sistema.

**Etapas generales de desarrollo:**
1. Crear la ventana y la estructura básica del juego.
2. Crear la cancha y sus límites.
3. Crear un jugador controlable.
4. Incorporar movimiento y salto.
5. Incorporar la pelota.
6. Implementar gravedad y rebotes básicos.
7. Incorporar las colisiones.
8. Incorporar el segundo jugador.
9. Implementar los arcos y la detección de goles.
10. Incorporar el marcador y el tiempo de partida.
11. Realizar pruebas del juego local.
12. Investigar e implementar la comunicación mediante red.
13. Separar las funciones de servidor y cliente, si resulta necesario para la arquitectura elegida.
14. Sincronizar los estados principales de la partida entre las computadoras.
15. Realizar pruebas con dos equipos conectados.
16. Corregir errores y mejorar la estabilidad.
17. Finalmente, incorporar mejoras gráficas y de presentación si el funcionamiento principal ya se encuentra terminado.

### 2.1 Tácticas de trabajo
Debido a que algunas de las herramientas y técnicas necesarias para desarrollar el proyecto no fueron trabajadas en profundidad durante las clases, se realizará una etapa de investigación y aprendizaje autónomo.

Se investigarán principalmente:
- Desarrollo de gráficos y ventanas 2D utilizando las herramientas disponibles en Java.
- Manejo de eventos y entradas del teclado.
- Movimiento de objetos en un entorno 2D.
- Conceptos básicos de física para videojuegos, como velocidad, gravedad y rebotes.
- Detección de colisiones.
- Manejo de animaciones simples, en caso de ser necesario.
- Comunicación entre computadoras utilizando Java.
- Conceptos de cliente y servidor.
- Manejo de conexiones y envío/recepción de información.
- Sincronización de los datos necesarios para mantener una misma partida en las dos computadoras.
- Organización del código para separar la lógica del juego de la comunicación en red.

### 2.2 Gráficos o bocetos ilustrativos
El juego contará inicialmente con gráficos simples, priorizando el funcionamiento sobre la calidad visual. La representación básica estará compuesta por:
- Una cancha rectangular.
- Dos arcos.
- Dos personajes.
- Una pelota.
- Un marcador.
- Un indicador de tiempo.

Los personajes podrán representarse inicialmente mediante figuras geométricas o gráficos simples realizados por el propio grupo. Posteriormente, si el funcionamiento del juego ya está asegurado, se podrán reemplazar estos elementos por sprites o gráficos 2D más elaborados.

Como referencia visual se utilizará la estética general de los juegos de fútbol de cabezones, especialmente la representación lateral, los personajes caricaturescos y la cancha pequeña. Los bocetos permitirán definir previamente la distribución de los elementos principales de la pantalla antes de realizar su implementación.

*(Agregar aquí los bocetos/imágenes de referencia de la cancha y del jugador)*

### 2.3 Otros aspectos a tener en cuenta
Uno de los principales desafíos del proyecto será la implementación de la comunicación en red, debido a que este tema requiere investigar conceptos que no fueron trabajados completamente por el grupo. Por este motivo, se comenzará desarrollando el juego de manera local y luego se incorporará progresivamente la comunicación entre las computadoras.

La red se utilizará para transmitir únicamente la información necesaria para mantener la partida sincronizada. Entre los datos que podrían ser necesarios se encuentran:
- posición de los jugadores;
- acciones realizadas por los jugadores;
- posición de la pelota;
- movimiento de la pelota;
- marcador;
- estado de la partida;
- tiempo restante.

Se analizará durante el desarrollo qué información debe enviarse y con qué frecuencia, buscando evitar una implementación innecesariamente compleja. También se tendrá en cuenta que una conexión de red puede presentar retrasos o pérdida de información.

Por este motivo, se realizarán pruebas en una red local antes de considerar otras posibilidades. El proyecto tendrá como prioridad el correcto funcionamiento de la partida y la comunicación entre los jugadores. Los gráficos, sonidos, animaciones y demás elementos visuales serán considerados mejoras posteriores.

## 3. Aportes

El principal aporte del proyecto será desarrollar una versión propia de un videojuego de fútbol arcade 2D que incorpore multijugador en red, utilizando Java como lenguaje principal. La propuesta toma como referencia un género de juegos conocido y simplifica sus características para adaptarlas a los conocimientos y posibilidades del grupo. De esta manera, no se busca copiar exactamente el juego original, sino utilizarlo como referencia para desarrollar una implementación propia.

Una de las principales características que diferencia la propuesta será la importancia de la programación en red. El proyecto permitirá aplicar los conocimientos de programación junto con conceptos relacionados con comunicación entre computadoras, cliente-servidor y sincronización de información.

También será un aporte el proceso de investigación necesario para incorporar herramientas que todavía no fueron desarrolladas completamente durante las clases. Esto permitirá ampliar los conocimientos del grupo en áreas relacionadas con:
- programación orientada a objetos;
- desarrollo de aplicaciones gráficas;
- desarrollo de videojuegos;
- física y colisiones en 2D;
- comunicación en red;
- arquitectura cliente-servidor;
- sincronización de datos;
- trabajo colaborativo.

Además, el proyecto podrá evolucionar durante su desarrollo. La primera versión tendrá como prioridad ser funcional y posteriormente se podrán incorporar mejoras visuales y nuevas características, siempre que éstas no comprometan el funcionamiento de los objetivos principales. En este sentido, el proyecto se plantea con una metodología progresiva: primero lograr que el juego funcione correctamente y luego mejorar su presentación y características.
