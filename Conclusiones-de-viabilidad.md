# Estimación de Horas-Esfuerzo y Cálculo de Costes del Proyecto

El proyecto consiste en el desarrollo de una plataforma de contenido donde los usuarios pueden registrarse, visualizar películas o series, interactuar con el contenido mediante diversas funcionalidades (por ejemplo, marcar “me gusta”, obtener recomendaciones, etc.), y donde los administradores tienen el control sobre la gestión del catálogo.

A continuación, se presenta una estimación de las horas-esfuerzo necesarias para completar los diferentes requisitos de usuarios y administradores, divididos en los épicos, así como el coste total del proyecto basado en el esfuerzo de los roles involucrados.


## E1. Gestionar los contenidos

- **HU1.1**: Agregar nuevas películas y series al catálogo **(4.5 horas)**.
- **HU1.2**: Editar información de películas o series **(2.25 horas)**.
- **HU1.3**: Eliminar contenido del sistema **(1.25 horas)**.
- **HU1.4**: Ver información detallada del contenido **(0.75 horas)**.
- **HU1.5**: Categorizar contenido por géneros y etiquetas **(3 horas)**.
- **HU1.6**: Gestionar temporadas y capítulos de series **(2.25 horas)**.
- **HU1.7**: Asociar actores y directores a películas o series **(3 horas)**.

## E2. Gestionar los usuarios y sus perfiles

- **HU2.1**: Registro en la plataforma **(2.25 horas)**.
- **HU2.2**: Iniciar sesión en la plataforma **(1.25 horas)**.
- **HU2.3**: Editar perfil **(2 horas)**.
- **HU2.4**: Agregar método de pago seguro **(0.75 horas)**.
- **HU2.5**: Cancelar suscripción o cambiar el plan **(0.75 horas)**.

## E3. Gestionar las interacciones

- **HU3.1**: Recibir recomendaciones de contenido **(3.75 horas)**.
- **HU3.2**: Marcar películas o series con "me gusta" **(0.75 horas)**.
- **HU3.3**: Ver lista de contenido visto recientemente **(0.75 horas)**.
- **HU3.4**: Agregar películas o series a la lista personalizada **(1.25 horas)**.
- **HU3.5**: Ver sugerencias de contenido nuevo o popular **(4.5 horas)**.

## E4. Desarrollar una interfaz accesible

- **HU4.1**: Interfaz clara y fácil de navegar **(3 horas)**.
- **HU4.2**: Barra de búsqueda para contenido específico **(2.25 horas)**.
- **HU4.3**: Interfaz adaptativa para diferentes dispositivos **(3 horas)**.
- **HU4.4**: Optimización para usuarios con discapacidades **(1.5 horas)**.


## Esfuerzo Total

El esfuerzo total estimado para implementar todas las funcionalidades descritas es de **44,75 horas**.

# Dependencias entre requisitos.

Para determinar qué relaciones existen entre las historias de usuario de nuestro proyecto, se ha llevado a cabo un análisis para establecer el orden en el que se deben desarrollar para que exista una armonía en la planificación. En primer lugar, la primera historia de usuario (HU1.1) conforma un inicio del proyecto, pues consiste en agregar contenido a la aplicación, por ello la mayoría de la aplicación depende de ella. Además, existen otros requisitos con un alto grado de dependencia como la HU1.4, con ella el usuario puede ver información detallada de los contenidos y, por tanto, todas las historias relacionadas con la interacción con el contenido como el “me gusta”, las recomendaciones personalizadas o el historial de visualización. Sin embargo, la HU2.1 conforma el registro de usuarios en la aplicación, por ello, las historias que tratan de editar perfil o inicio de sesión dependen de ella. Por último, existen historias que no poseen dependencia alguna como las centradas en crear una interfaz y que no están estrictamente relacionadas con que exista un contenido en la aplicación.

![diagrama_dependencias](https://github.com/user-attachments/assets/97af9503-a164-4d67-8136-e2d984d79479)

# Planificación de Tareas por Sprints

Para determinar la prioridad de las historias, que hemos incluido en este apartado, hemos valorado tanto la complejidad de su desarrollo como las historias de usuario que dependen de ellas. Así, una mayor complejidad en combinación con una mayor cantidad de historias dependientes será más prioritaria para nosotros.

Además, esto nos permite determinar con mayor facilidad, debido a problemas de coste o tiempo, qué historias de usuario pueden ser descartadas o pospuestas, siendo estas aquellas sin historias de usuario dependientes y mayor dificultad de desarrollo.

Los niveles de prioridad que hemos establecido y las razones de su asignación son:

* Alta. Aquellas historias de usuario que sean esenciales para proceder con la implementación de nuestro proyecto, es decir, aquellas que en el apartado anterior no dependan de nada pero tengas multitud de historias dependientes de ellas. Aquí incluiríamos también las tareas que estén totalmente libres de relaciones que, en nuestro caso, son las relacionadas con la interfaz, ya que precisamos de esta para que el usuario pueda interactuar fácilmente con nuestro producto
* Media. Las historias de usuario que dependan de pocas tareas, pero sean necesarias para la implementación de otras.
* Baja. Aquellas historias que dependan de otras, pero sin ser necesarias para continuar el desarrollo. Podrían llegar a desecharse de considerar que no añaden valor a las historias de usuario de las que dependen y ver que el tiempo o los costes se podrían exceder de considerarlas.

## Sprint 1 - Prioridad en funcionalidades de administración básicas
Este sprint incluye las funcionalidades más básicas y esenciales para el administrador, ya que las operaciones como agregar, editar y eliminar contenido son esenciales para que el sistema tenga datos que puedan ser visualizados por los usuarios.

| Código  | Descripción                                                                   | Prioridad | Complejidad |
|---------|-------------------------------------------------------------------------------|-------------|-----------|
| **HU1.1** | Como administrador, quiero agregar nuevas películas y series al catálogo.     | Alta      | 7         |
| **HU1.2** | Como administrador, quiero editar la información de una película o serie.     | Media      | 5         |
| **HU1.3** | Como administrador, quiero eliminar contenido del sistema.                    | Media      | 3         |
| **HU1.4** | Como usuario, quiero ver información detallada de una película o serie.       | Media     | 7         |
| **HU1.5** | Como administrador, quiero categorizar el contenido por géneros y etiquetas.  | Media       | 5         |

La complejidad es media en general, las funcionalidades de agregar y editar son más complejas por la necesidad de manejar formularios, validaciones y bases de datos. La eliminación es más simple, pero dependiente del contenido previamente agregado.

## Sprint 2 - Prioridad en gestión de usuarios y administración avanzada
Este sprint cubre funcionalidades más avanzadas para la gestión de series y actores, así como las funcionalidades básicas para los usuarios, como el registro y la gestión de sus perfiles.

| Código  | Descripción                                                               | Prioridad | Complejidad |
|---------|---------------------------------------------------------------------------|-------------|-----------|
| **HU1.6** | Como administrador, quiero gestionar temporadas y capítulos.               | Media        | 7         |
| **HU1.7** | Como administrador, quiero asociar actores y directores a las películas o series. | Baja       | 6         |
| **HU2.1** | Como usuario, quiero registrarme en la plataforma.                        | Alta        | 7         |
| **HU2.2** | Como usuario, quiero iniciar sesión.                                      | Media        | 5         |
| **HU2.3** | Como usuario, quiero editar mi perfil.                                    | Baja        | 5         |
| **HU2.4** | Como usuario, quiero agregar un método de pago seguro.                    | Baja       | 6         |
| **HU2.5** | Como usuario, quiero cancelar mi suscripción o cambiar de plan.          | Baja       | 5         |

La complejidad es media para HU1.6 (gestión de series) ya que incluye estructuras más complejas (temporadas/capítulos). El registro e inicio de sesión son más complejos, ya que son esenciales para habilitar la personalización. El resto de funcionalidades son más sencillas.

## Sprint 3 - Priorización de personalización y recomendaciones
Este sprint cubre funcionalidades más orientadas a la experiencia de usuario, especialmente en personalización y recomendaciones.

| Código  | Descripción                                                               | Prioridad | Complejidad |
|---------|---------------------------------------------------------------------------|-------------|-----------|
| **HU3.1** | Como usuario, quiero recibir recomendaciones basadas en mis preferencias e historial. | Baja        | 8         |
| **HU3.2** | Como usuario, quiero marcar contenido con "me gusta".                    | Baja        | 5         |
| **HU3.3** | Como usuario, quiero ver una lista de los contenidos que he visto recientemente. | Baja       | 7         |
| **HU3.4** | Como usuario, quiero agregar películas o series a una lista personalizada. | Media       | 6         |
| **HU3.5** | Como usuario, quiero ver contenido nuevo o tendencias populares.          | Media        | 8         |

La complejidad es media-baja en general, ya que involucran algoritmos de recomendación y análisis de tendencias. Son funcionalidades relativamente más sencillas.

## Sprint 4 - Priorización de interfaz y accesibilidad
Este último sprint cubre mejoras en la interfaz y la experiencia de usuario, enfocándose en navegabilidad, búsqueda y accesibilidad.

| Código  | Descripción                                                               | Prioridad | Complejidad |
|---------|---------------------------------------------------------------------------|-------------|-----------|
| **HU4.1** | Como usuario, quiero una interfaz clara y fácil de navegar.              | Alta       | 7         |
| **HU4.2** | Como usuario, quiero una barra de búsqueda para encontrar contenido específico. | Media       | 7         |
| **HU4.3** | Como usuario, quiero una interfaz responsive para acceder desde cualquier dispositivo. | Alta       | 6         |
| **HU4.4** | Como usuario, quiero una plataforma accesible para usuarios con discapacidades. | Alta       | 6         |

La complejidad es alta para todas las funcionalidades de interfaz, ya que involucra diseño de front-end responsive y optimización para accesibilidad.

# ESTUDIO DE VIABILIDAD
Para el estudio de la viabilidad se ha hecho uso de la métrica de horas-hombre u horas ideales. El estudio de viabilidad general incluye los requisitos agrupados dentro de cada sprint y la capacidad total del equipo de trabajo.

![image](https://github.com/user-attachments/assets/f44af197-5333-49df-b4f9-5e273b8a41f5)

El estudio de viabilidad por rol está orientado a poder observar la capacidad de cada miembro del equipo por rol frente a las necesidades de cada historia de usuario.

![image](https://github.com/user-attachments/assets/17b14bfb-03b9-4671-a1aa-96b60601c7b3)



# Estimación del proyecto

Llegados a este punto de la planificación, contamos con una estimación de las horas-esfuerzo requeridas para desarrollar cada una de las historias de usuario, de manera ideal. La suma total de estas horas es 44,75.

Además, se han calculado las horas totales de esfuerzo ideales que tiene cada miembro del equipo. El total de estas horas para dedicarle al proyecto es de 23.2 horas por cada sprint. No obstante, se debe tener en cuenta la suma de horas totales durante la duración del proyecto, el cuál se divide en cuatro sprints. Por ello, las horas de esfuerzo ideales multiplicadas por los cuatro sprints es de 92,8.

Por tanto, si realizamos la diferencia entre estas dos cifras, nos da un resultado de 48,05 horas del proyecto que no estarán dedicadas al desarrollo de los requisitos y nos servirían de margen para posibles cambios u obstáculos inesperados.

# Cálculo de Costes

| **Rol**               | **Horas-esfuerzo disponibles** | **Coste/Hora (€)** | **Coste total para 4 sprints (€)** |
|-----------------------|-------------------------------|--------------------|------------------------------------|
| **Product Owner**      | 6                             | 50                 | 1200                              |
| **Scrum Master**       | 6.8                            | 40                 | 1088                              |
| **Desarrollador Senior**| 4.4                            | 35                 | 616                              |
| **Desarrollador Junior**| 6                           | 20                 | 480                                |
| **Total**              | 23.2                            | 145                | **3384**                          |

El coste total del proyecto, basado en 4 sprints de desarrollo y la disponibilidad de los roles involucrados, es de **3384 €**.
