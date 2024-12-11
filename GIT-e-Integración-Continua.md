# Definición de roles de recursos en ProjectLibre y gestión del tiempo

Como se ha establecido, se definirá un nuevo archivo de ProjectLibre para cada Sprint que se realice. En concreto, serán cuatro los tramos incrementales a realizar, debido a que el tiempo estipulado para la entrega de desarrollo en la asignatura de Arquitecturas Software para Entornos Empresariales son cuatro semanas y nuestras iteraciones coinciden con las mismas.
Los roles definidos en los recursos en dichos ficheros atribuyen que:

- Amanda Merino será la _Product Owner_ (PO).
- Pablo Pérez será el _Scrum Master_ (SM).
- Jaime Masa será el Desarrollador Sénior (DS).
- Alexis Sancho será el Desarrollador Júnior (DJ).

# GIT e integración con JIRA
Durante el desarrollo hacemos uso de la tecnología de control de versiones a través de GIT. Esto nos permite conocer el estado del desarrollo a través de las ramas y commits. Una vez definidas dentro de JIRA las subtareas de cada historia de usuario, creamos una rama por cada una de ellas. Podemos conocer las ramas sobre las que se trabaja y las tareas dentro de JIRA que están en progreso, terminadas o por hacer, gracias a que hemos instalado GITHUB para JIRA y hemos enlazado el repositorio sobre el que trabajamos.  
El procedimiento consiste en hacer uso de los _smartcommits_, que nos permiten enlazar los _commits_ con las _issues_ de JIRA, incluyendo el ID de la tarea en el mensaje del _commit_, añadir comentarios sobre las _issues_, registrar el tiempo que hemos tardado en realizar la tarea y modificar su estado (en progreso, terminado o por hacer).
Se hace uso a su vez de unos campos que denominamos etiquetas, incorporadas dentro de las tareas, que nos permite hacer uso del _query language_ integrado dentro de JIRA para filtrar y recuperar las tareas.
Una vez desarrollada y probada la historia de usuario, es llevada a una rama principal de nuestro repositorio en GITHUB que conocemos como _'Develop'_, que irá anexando todas las historias de usuario.

# Integracion Continua mediante Github Actions
Se ha configurado un workflow en GitHub Actions para garantizar la calidad y la estabilidad del proyecto mediante la implementación de un proceso de integración continua (CI). Este workflow automatiza varias tareas críticas, asegurando que el código sea funcional, cumpla con los estándares establecidos y esté listo para integrarse de manera segura en el proyecto principal.

Como parte del workflow, se ha incluido la herramienta flake8 para realizar análisis estático del código Python. Esta herramienta permite detectar errores comunes, como problemas de sintaxis y conflictos relacionados con importaciones o variables. Algunos de los errores que verifica son los de tipo E9, que identifican problemas de sintaxis, y los de tipo F63, F7 y F82, que aseguran que las importaciones sean correctas y que no existan conflictos con variables. En caso de que flake8 detecte errores, el workflow detendrá su ejecución automáticamente, garantizando así que solo el código limpio y funcional progrese en el proceso.

Además, se ha integrado el uso de Docker Compose para verificar la construcción y ejecución de los servicios del proyecto definidos en el archivo docker-compose.yml. Este proceso incluye la construcción de las imágenes Docker necesarias y la ejecución de los servicios en segundo plano mediante el comando docker-compose up --build -d. Posteriormente, se valida que los contenedores se encuentren en ejecución utilizando el comando docker ps, lo que permite identificar de manera temprana posibles fallos en la configuración o el funcionamiento de los servicios.

El workflow está diseñado para ejecutarse automáticamente cada vez que se realiza un push en la rama develop. Esto asegura que todos los cambios sean revisados de manera continua, previniendo errores antes de que lleguen a entornos de producción. Al realizar estas validaciones de manera automatizada, el flujo de trabajo de los desarrolladores se vuelve más eficiente, ya que pueden centrarse en la implementación de nuevas funcionalidades mientras el sistema supervisa la calidad del código.

Este enfoque también refuerza la colaboración en el equipo, ya que garantiza que la rama develop se mantenga estable y lista para futuras integraciones en ramas principales como main. De esta forma, se logra un proceso más seguro y organizado para el desarrollo del proyecto.

En resumen, la integración continua en este proyecto ayuda a identificar problemas en una etapa temprana, mejora la eficiencia del desarrollo y asegura un nivel elevado de calidad en el código y los servicios. La configuración del workflow es un paso clave para garantizar que el proyecto se mantenga estable y funcional a medida que se realizan cambios constantes.
