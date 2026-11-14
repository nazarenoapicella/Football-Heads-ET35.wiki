<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Compilar y ejecutar</h1>
<h2>Requisitos</h2>

Requisito | Detalle
-- | --
JDK | 21 para ejecutar Gradle (gradle/gradle-daemon-jvm.properties fija toolchainVersion=21 y settings.gradle incluye el plugin foojay, que puede descargar el JDK automáticamente). El código se compila con compatibilidad Java 8 (en lwjgl3 con release 8).
Gradle | Se usa el wrapper incluido (gradlew y gradlew.bat), versión 9.6.1. No hace falta instalar Gradle.
Conexión a Internet | Necesaria la primera vez para descargar Gradle, el JDK (si falta) y las dependencias.
Módulo java.desktop | El diálogo para ingresar la IP usa Swing, así que el entorno de ejecución debe incluirlo.


<p>Las versiones se definen en <code>gradle.properties</code> (<code>gdxVersion</code>, <code>lwjgl3Version</code>).</p>
<h2>Ejecutar</h2>
<ul>
<li><strong>Desde Eclipse o IntelliJ:</strong> importá la carpeta como proyecto Gradle existente, esperá la sincronización y ejecutá <code>lwjgl3/src/main/java/com/apicella/footballheads/lwjgl3/Lwjgl3Launcher.java</code> como aplicación Java.</li>
<li><strong>Desde la terminal:</strong> <code>./gradlew lwjgl3:run</code> (en Windows, <code>gradlew.bat lwjgl3:run</code>). La tarea usa la carpeta <code>assets/</code> como directorio de trabajo y agrega <code>--enable-native-access=ALL-UNNAMED</code> (y <code>-XstartOnFirstThread</code> en macOS).</li>
</ul>
<p>La ventana se abre en 640 x 480 con sincronización vertical (vsync) y limita los cuadros por segundo a la frecuencia de actualización del monitor más uno.</p>
<h2>Generar un JAR ejecutable</h2>
<p><code>./gradlew lwjgl3:jar</code> genera <code>lwjgl3/build/libs/FootballHeads-&lt;projectVersion&gt;.jar</code>, que incluye las dependencias y se ejecuta con <code>java -jar</code>. También existen las tareas <code>jarWin</code>, <code>jarLinux</code> y <code>jarMac</code>, que producen un JAR solo con lo necesario para ese sistema operativo (más liviano), y <code>dist</code>, que equivale a <code>jar</code>.</p>
<blockquote>
<p><strong>Atención con la versión.</strong> El nombre del JAR sale de <code>projectVersion</code> en <code>gradle.properties</code>, que hoy vale <code>1.0.0</code> y no coincide con la última versión documentada en el CHANGELOG (0.12.0). Conviene alinearlas.</p>
</blockquote>
<h2>Empaquetado nativo (Construo)</h2>
<p>El módulo <code>lwjgl3</code> aplica el plugin Construo, que empaqueta el juego con su propio JDK (Temurin 21, descargado de GitHub durante el empaquetado) para estos destinos: Linux x64, macOS ARM64, macOS x64 y Windows x64. El JDK incluido se reduce con <code>jlink</code> a los módulos <code>java.base</code>, <code>java.management</code>, <code>java.desktop</code> y <code>jdk.unsupported</code>. La configuración está en el bloque <code>construo</code> de <code>lwjgl3/build.gradle</code>.</p>
<h2>Archivos generados que no se versionan</h2>
<p><code>.gradle/</code>, <code>build/</code>, <code>bin/</code> de cada módulo y <code>assets/assets.txt</code> (lista de recursos que genera la tarea <code>generateAssetList</code>) están en <code>.gitignore</code> y no forman parte del código fuente.</p></body></html><!--EndFragment-->
</body>
</html>