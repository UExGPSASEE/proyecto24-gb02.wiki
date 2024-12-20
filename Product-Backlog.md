# DEFINICIÓN DE LOS REQUISITOS

Para definir los requisitos del proyecto, seguiremos un enfoque basado en épicos y las historias de usuario correspondientes, asegurando una adecuada granularidad en la implementación de cada funcionalidad.

## Épicos

- **E1**: Gestionar los contenidos multimedia de la plataforma
- **E2**: Gestionar los usuarios y sus perfiles
- **E3**: Gestionar recomendaciones y otras interacciones de los usuarios con el contenido
- **E4**: Desarrollar una interfaz accesible

## Historias de usuario y condiciones de aceptación

### Épico 1: Gestionar los contenidos multimedia de la plataforma

- **HU1.1**: Como administrador de contenido, quiero agregar nuevas películas y series al catálogo para que estén disponibles para los usuarios.

  **Condiciones de aceptación**:
  - El administrador puede acceder a un formulario para agregar contenido nuevo.
  - El formulario incluye campos como título, descripción, duración, género y elenco.
  - Al enviar el formulario, el nuevo contenido aparece en el catálogo disponible para los usuarios.
  - El sistema confirma la adición exitosa del contenido con un mensaje.

- **HU1.2**: Como administrador, quiero poder editar la información de una película o serie para mantener el catálogo actualizado.

  **Condiciones de aceptación**:
  - El administrador puede seleccionar una película o serie existente desde una lista o buscador.
  - Al seleccionar, se abre un formulario relleno con la información actual.
  - El administrador puede modificar cualquier campo y guardar los cambios.
  - Al guardar, la actualización se refleja inmediatamente en el catálogo y en la información que ven los usuarios.
  - El sistema confirma la edición exitosa con un mensaje.

- **HU1.3**: Como administrador, quiero eliminar contenido del sistema.

  **Condiciones de aceptación**:
  - El administrador puede seleccionar contenido desde una lista o buscador.
  - El contenido se elimina completamente de la base de datos del sistema.
  - El sistema confirma la eliminación con un mensaje.

- **HU1.4**: Como usuario, quiero ver información detallada de una película o serie, como su descripción, duración, elenco y género, para elegir qué ver.

  **Condiciones de aceptación**:
  - Al hacer clic en una película o serie desde el catálogo, se muestra una página de detalles.
  - La página incluye título, descripción, duración, elenco y género.
  - El usuario puede ver la imagen del cartel de la película/serie.

- **HU1.5**: Como administrador, quiero poder categorizar el contenido por géneros para que los usuarios puedan navegar por categorías.

  **Condiciones de aceptación**:
  - El administrador puede asignar un género a cada película o serie.
  - Los géneros asignados se muestran en la página de detalles y permiten filtrar el contenido en el catálogo.
  - Los usuarios pueden navegar por géneros desde una página de categorías.
  - El sistema permite agregar y eliminar estos géneros manualmente.

- **HU1.6**: Como administrador, quiero poder gestionar temporadas y capítulos para organizar las series de manera estructurada.

  **Condiciones de aceptación**:
  - El administrador puede crear nuevas temporadas y agregar capítulos a una serie.
  - Los capítulos incluyen título, número de episodio y duración.
  - Los usuarios ven la estructura de temporadas y capítulos organizados en la página de detalles de la serie.

- **HU1.7**: Como administrador, quiero asociar actores y directores a cada película o serie, para que los usuarios puedan descubrir otros trabajos del elenco.

  **Condiciones de aceptación**:
  - El administrador puede agregar o editar actores y directores para cada película o serie.
  - El nombre del elenco y los directores se muestran en la página de detalles.
  - Los usuarios pueden hacer clic en los nombres de los actores o directores para ver otras películas/series en las que participan.

### Épico 2: Gestionar los usuarios y sus perfiles

- **HU2.1**: Como usuario, quiero registrarme en la plataforma usando mi correo electrónico y crear una contraseña para acceder al servicio.

  **Condiciones de aceptación**:
  - El formulario de registro solicita correo electrónico y contraseña.
  - El sistema valida el correo para verificar si ya está registrado.
  - El usuario puede iniciar sesión inmediatamente después de registrarse.

- **HU2.2**: Como usuario, quiero iniciar sesión en la plataforma usando mis credenciales para acceder a mi cuenta.

  **Condiciones de aceptación**:
  - El usuario ingresa su correo electrónico y contraseña en el formulario de inicio de sesión.
  - El sistema valida las credenciales.
  - Si las credenciales son correctas, el usuario accede a su cuenta.
  - Si son incorrectas, se muestra un mensaje de error.

- **HU2.3**: Como usuario, quiero editar mi perfil (nombre, contraseña, idioma, preferencia de contenido) para personalizar mi experiencia.

  **Condiciones de aceptación**:
  - El usuario puede acceder a la configuración de su perfil desde su cuenta.
  - Puede modificar su nombre, contraseña, idioma preferido y preferencias de contenido.
  - Los cambios son guardados inmediatamente y reflejados en su perfil.
  - El sistema confirma los cambios con un mensaje.

- **HU2.4**: Como usuario, quiero agregar un método de pago seguro para suscribirme a la plataforma.

  **Condiciones de aceptación**:
  - El usuario puede seleccionar el método de pago que prefiera.
  - El sistema confirma la adición exitosa con un mensaje.

- **HU2.5**: Como usuario, quiero cancelar mi suscripción o cambiar el plan en cualquier momento para gestionar mi cuenta según mis preferencias.

  **Condiciones de aceptación**:
  - El usuario puede acceder a la página de gestión de suscripciones desde su cuenta.
  - Puede cancelar su suscripción o cambiar de plan fácilmente.
  - El sistema confirma la cancelación o el cambio con un mensaje.

### Épico 3: Gestionar recomendaciones y otras interacciones de los usuarios con el contenido

- **HU3.1**: Como usuario, quiero recibir recomendaciones de contenido basadas en mis preferencias y mi historial de visualización para descubrir nuevas películas o series que me interesen.

  **Condiciones de aceptación**:
  - El sistema sugiere contenido basado en el historial de visualización y las preferencias de género del usuario.
  - Las recomendaciones aparecen en la página de inicio o en una sección dedicada.

- **HU3.2**: Como usuario, quiero poder marcar películas o series con "me gusta" para influir en las recomendaciones futuras.

  **Condiciones de aceptación**:
  - El usuario puede hacer clic en un botón de "me gusta" en la página de detalles del contenido.
  - Los "me gusta" influyen en las futuras recomendaciones de contenido.
  - El usuario puede ver una lista de sus "me gusta" en su perfil.

- **HU3.3**: Como usuario, quiero ver una lista de los contenidos que he visto recientemente para retomar el contenido que dejé a medias.

  **Condiciones de aceptación**:
  - El sistema guarda automáticamente el historial de visualización.
  - El usuario puede acceder a una lista de contenido visto recientemente desde su cuenta o página de inicio.

- **HU3.4**: Como usuario, quiero poder agregar películas o series a mi lista personalizada para verlas más tarde.

  **Condiciones de aceptación**:
  - El usuario puede agregar contenido a su lista desde la página de detalles.
  - La lista personalizada es accesible desde su perfil o página de inicio.

- **HU3.5**: Como usuario, quiero que el sistema sugiera contenido nuevo o tendencias populares para estar al tanto de lo que es popular.

  **Condiciones de aceptación**:
  - El sistema muestra una sección de contenido popular o tendencias en la página de inicio.
  - Las tendencias se actualizan periódicamente basadas en la actividad de los usuarios.

### Épico 4: Desarrollar una interfaz accesible

- **HU4.1**: Como usuario, quiero una interfaz clara y fácil de navegar para explorar el contenido de manera eficiente.

  **Condiciones de aceptación**:
  - La interfaz de usuario es sencilla e intuitiva, con menús claros y accesibles.
  - Los usuarios pueden explorar el contenido fácilmente desde la página de inicio y menús desplegables.
  - La plataforma tiene tiempos de respuesta rápidos al interactuar con menús, filtros de búsqueda y carga de contenido.
  - La interfaz utiliza una paleta de colores armoniosa y consistente a lo largo de la plataforma.

- **HU4.2**: Como usuario, quiero una barra de búsqueda en la interfaz para encontrar contenido específico rápidamente por título o categoría.

  **Condiciones de aceptación**:
  - La barra de búsqueda es visible en la página de inicio y cabecera de todas las páginas.
  - Los usuarios pueden buscar por título, actores o géneros.
  - Si no hay resultados que coincidan, se ofrece un mensaje informando de la situación.

- **HU4.3**: Como usuario, quiero que la interfaz se adapte a diferentes dispositivos (móviles, tablets, escritorio) para poder ver contenido en cualquier lugar, es decir, responsive.

  **Condiciones de aceptación**:
  - La plataforma es responsive y se adapta a diferentes tamaños de pantalla (móvil, tablet, escritorio).
  - Las funcionalidades y la navegación se mantienen coherentes en todos los dispositivos.
  - Los elementos interactivos (como botones y enlaces) tienen un tamaño adecuado para ser tocados con facilidad en pantallas táctiles.

- **HU4.4**: Como usuario, quiero que la plataforma esté optimizada para usuarios con discapacidades, como soporte para subtítulos y navegación con teclado para garantizar la accesibilidad.

  **Condiciones de aceptación**:
  - El contenido ofrece subtítulos para usuarios con discapacidades auditivas.
  - El sistema permite navegar usando solo el teclado.
  - La plataforma cumple con estándares de accesibilidad (por ejemplo, WCAG).
  - Los botones y enlaces son lo suficientemente grandes como para ser seleccionados con facilidad por usuarios con movilidad reducida o usando dispositivos de asistencia.


