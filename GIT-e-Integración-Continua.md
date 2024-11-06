# Definición de roles de recursos en ProjectLibre y gestión del tiempo

Como se ha establecido, se definirá un nuevo archivo de ProjectLibre para cada Sprint que se realice. En concreto, serán cuatro los tramos incrementales a realizar, debido a que el tiempo estipulado para la entrega de desarrollo en la asignatura de Arquitecturas Software para Entornos Empresariales. Los roles definidos en los recursos en dichos ficheros atribuyen que:

- Amanda Merino será la Product Owner (PO).
- Pablo Pérez será el Scrum Master (SM).
- Jaime Masa será el Desarrollador Sénior (DS).
- Alexis Sancho será el Desarrollador Júnior (DJ).

NOTA: Debido al desfase entre las asignaturas de Gestión de Proyectos Software y Arquitecturas Software para Entornos Empresariales, hubo que retrasar las fechas de cada Sprint en dos semanas, razón por la que dichos tiempos no coincidirán entre los documentos de planificación por Sprints y Epics en ProjectLibre (y su traspaso de datos a la aplicación Jira) y los documentos de planificación de cada Sprint en específico.

# GIT e integración con JIRA
Durante el desarrollo hacemos uso de la tecnología de control de versiones a través de GIT. Esto nos permite conocer el estado del desarrollo a través de las ramas y commits. Una vez definidas dentro de JIRA las subtareas de cada historia de usuario, creamos una rama por cada una de ellas. Podemos conocer las ramas sobre las que se trabaja y las tareas dentro de JIRA que están en progreso, terminadas o por hacer, gracias a que hemos instalado GITHUB para JIRA y hemos enlazado el repositorio sobre el que trabajamos.  
El procedimiento consiste en trabajar de manera consecutiva dentro de la misma rama, y hacer uso de los smartcommits. Los smartcommits nos permiten enlazar los commits con los _issues_ de JIRA, incluyendo el ID de la tarea en el mensaje del commit, añadir comentarios sobre los _issues_, registrar el tiempo que hemos tardado en realizar la tarea y modificar su estado (en progreso, terminado o por hacer).
Se hace uso a su vez de unos campos que denominamos etiquetas, incorporadas dentro de las tareas, que nos permite hacer uso del query language integrado dentro de JIRA para filtrar y recuperar las tareas.
Una vez desarrollada y probada la historia de usuario, es llevada a una rama principal de nuestro repositorio en GITHUB que conocemos como _'Develop'_, que irá anexando todas las historias de usuario.