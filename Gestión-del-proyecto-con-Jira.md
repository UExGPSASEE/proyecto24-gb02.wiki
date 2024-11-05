**Jira** es una plataforma ampliamente utilizada para la gestión de proyectos, especialmente en entornos que siguen metodologías ágiles como Scrum. Permite a los equipos planificar, rastrear y gestionar su trabajo mediante la creación de "issues" que pueden ser categorizados en diferentes tipos, como épicos, historias de usuario, tareas y subtareas, que será el formato que nosotros seguiremos.

En nuestro equipo, la distribución del trabajo en Jira se ha organizado de la siguiente manera:

- Amanda se encargó de revisar, modificar y añadir campos a los diferentes tipos de incidencias para asegurarnos de añadir toda la información relevante.
- Jaime se encargó de crear las epics y las historias de usuario, definiendo los grandes bloques de trabajo y las funcionalidades específicas que debe cumplir nuestra plataforma.
- Posteriormente, en colaboración con Alexis, rellenaron los campos correspondientes para cada elemento y finalizaron la configuración del proyecto en Jira.
- Finalmente, se hizo una reunión de todo el equipo donde se revisó todo el trabajo realizado en Jira, se hicieron los ajustes pertinentes y se preparó la entrega definitiva.

Este proceso ha permitido estructurar el proyecto de forma eficiente, facilitando la asignación de tareas y el seguimiento del progreso en la plataforma.

### Consideraciones y decisiones sobre Jira
* A la hora de asignar los recursos, se han creado equipos de trabajo. Estos son _Manegement_, que incluye Project Owner y Scrum Master; _Project Control_, con Project Owner, Scrum Master y Desarrollador Senior; y por úlimo _Project Develpment_, que aglutina al Scrum Master, al Desarrollador Senior y al Desarrollador Junior. **Sin embargo**, lo anteriormente comentado sólo es posible como un campo dentro del elemento (tanto Incidencias como Historias); la asignación en Jira como tal se produce unívocamente, pudiendo elegir solo un miembro del equipo. Es así que hemos tomado la **decisión** de que **el miembro del equipo que más horas desempeña es el asignado**.

* Se pusieron las dependencias de las subtareas de forma que no puedan realizarse las propias de una historia de usuario posterior a las que ya se están haciendo en ese momento (p. ej., si se está realizando la implementación de una subtarea de la HU1.1, no puede realizarse ninguna de la HU1.2, obligando así a realizar el trabajo de forma secuencial). De esta manera, las subtareas de cada historia de usuario "heredan" de su predecesora.