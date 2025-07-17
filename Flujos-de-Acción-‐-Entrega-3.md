# Flujo de Acciones y Requerimientos Implementados (Entrega 3)

Durante el desarrollo de la aplicación **Conectados** en esta tercera entrega, se han mejorado funcionalidades clave que mejoran la experiencia de búsqueda y agendamiento, la gestión de citas por parte de los prestadores, y la visualización de información crucial. Estas mejoras fortalecen la interacción y la usabilidad de la plataforma tanto para **buscadores** como para **prestadores**.



## Flujo del Usuario con Rol **BUSCADOR**

El usuario con rol **BUSCADOR** se beneficia de las siguientes mejoras:

- **Búsqueda y Exploración Mejorada**:  
  Ahora es posible ordenar los resultados de búsqueda por criterios como **precio** (ascendente/descendente) y **valoración** (mayor valoración primero). Esto permite una exploración más eficiente de los servicios disponibles.

- **Vista de Inicio Enriquecida**:  
  La página de inicio ha sido actualizada para mostrar una sección de **Servicios Destacados** y **Testimonios de usuarios**. Esta información se carga a partir de datos *mock*, brindando una vista previa relevante de los servicios y la experiencia de otros usuarios.

- **Feedback de Agendamiento Claro**:  
  Al intentar agendar una cita, el sistema ahora maneja y muestra **mensajes de error específicos** desde el frontend cuando un horario o fecha no están disponibles. Esto proporciona retroalimentación inmediata y útil al usuario, mejorando la fluidez del proceso de reserva.

- **Visualización de Valoraciones**:  
  Las valoraciones de los servicios y testimonios ahora se representan de forma visual con **estrellas completas y medias** (*RFN-11*), haciendo más clara y atractiva la información sobre la calidad de los servicios.


## Flujo del Usuario con Rol **PRESTADOR**

El usuario con rol **PRESTADOR** cuenta con una funcionalidad crucial para la gestión de sus compromisos:

- **Reprogramación de Citas**:  
  Desde su panel personal, los prestadores ahora pueden reprogramar citas de manera sencilla. Un botón **"Reprogramar"** abre un modal que permite seleccionar una nueva fecha y hora para la cita, gestionando así cambios en su agenda de forma eficiente (*RFN-05*).

- **Visualización de Valoraciones**:  
  Al igual que para los buscadores, la visualización de las valoraciones en los servicios ofrecidos por el prestador y en las reseñas de su perfil ahora se muestra con **estrellas visuales** (*RFN-11*), proporcionando una retroalimentación clara sobre la calidad de sus servicios.


## Requerimientos Funcionales Implementados/mejorados (Entrega 3)

Los siguientes requerimientos fueron implementados como parte de los flujos funcionales abordados en esta tercera entrega:

- **RFN-02** – Mostrar servicios destacados en la vista de inicio *(Implementado usando datos mock)*  
- **RFN-03** – Ordenar resultados de búsqueda  
- **RFN-05** – Reprogramar citas  
- **RFN-11** – Mostrar estrellas en reseñas  

Adicionalmente, se mejoró el **manejo de mensajes de error específicos en el frontend para el agendamiento de citas** (*KAN-48*), lo cual optimiza la experiencia del usuario.


## Requerimientos No Implementados (Pendientes)

Los siguientes requerimientos no se abordaron en esta entrega:

- **RFN-08** – Acceso al perfil del prestador (No se ha implementado una vista directa al perfil desde la búsqueda o el detalle del servicio)
- **RFN-09** - Notificaciones automáticas por eventos (Aún no se genera ni muestra notificación automática en panel ni por correo)
- **RFN-12** – Edición de perfil personal del usuario (No se ha habilitado aún la funcionalidad para modificar correo, contraseña o imagen)
- **RFN-13** – Panel de administración del sistema (No se encuentra implementado el panel exclusivo para gestionar contenido y usuarios)

