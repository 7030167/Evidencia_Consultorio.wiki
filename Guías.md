# Configuracón

1. Instala [[JDK 17](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html)](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html).

2. Despues de configurar el entorno de desarrollo puedes clonar el repositorio del proyecto en Github:

git clone <//.git>https://github.com/7030167/Evidencia_Consultorio.git
cd <SistemaAdministracionCitas>

# Ejecución del Programa

Para ejecutar un archivo .JAR correctamente, necesitas asegurarte de cumplir con estos requisitos:

1. Tener Java instalado: Asegúrate de tener instalada la versión correcta del Java Runtime Environment (JRE). Puedes descargarlo desde el sitio oficial de Oracle aquí.
https://www.oracle.com/mx/java/technologies/javase/javase8-archive-downloads.html 

2. Configurar las variables de entorno: Es importante que las variables de entorno estén configuradas correctamente para que tu sistema reconozca los comandos de Java. Esto incluye agregar la ruta de instalación de Java a la variable PATH.

3. Conocer el comando básico: Para ejecutar un archivo .JAR, usa el siguiente comando en tu terminal o línea de comandos:

 java -jar nombreDelArchivo.jar

4. Permisos adecuados: Asegúrate de tener los permisos necesarios en tu sistema para ejecutar archivos .JAR.

# Creación de Archivo JAR

1. Para generar un .jar de nuestro proyecto en intelliJIDEA, tenemos que ir al menu principal de la parte superior, en el apartado que dice File, sobre la opción Project Structure o tambien podemos usar su atajo que viene siendo “Ctrl+Alt+Mayus+S.”

2. Ahora bien, en el menú de la izquierda, vamos a Project Setting y luego en el sub-menu de artifacts.

3. Hacemos click en el + y posteriormente en el menú contextual seleccionamos: JAR >> From modules with dependencias.

4. En la ventana que nos apareció, configuramos el proyecto y seleccionamos la clase principal de todo el proyecto, después de haber configurado todo, damos en OK y aplicamos los cambios.

5. Posteriormente, nos vamos al apartado superior “Build” y después seleccionamos “Build Artifacts”, nos saldrá para elegir (dependiendo del cual vamos a construir), seleccionamos el que queremos construir; en la ventana de “Action” seleccionamos “Build” y se empezará a crear nuestro archivo.

6. Finalmente podremos visualizar nuestro archivo .jar en la carpeta “out/artifacts/” de nuestro proyecto.