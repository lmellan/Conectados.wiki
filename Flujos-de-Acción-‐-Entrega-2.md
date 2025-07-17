# Flujo de Acciones y Requerimientos Implementados



Durante el desarrollo de la aplicación **Conectados** en la entrega 2, se incorporaron nuevas funcionalidades que fortalecen la personalización, interacción y autonomía de los usuarios dentro del sistema. Se abordaron mejoras clave en los flujos de uso tanto para buscadores como prestadores, cubriendo aspectos como la flexibilidad en los roles y la comunicación directa. A continuación, se detallan los flujos implementados y los requerimientos funcionales involucrados:



## Flujo del Usuario con Rol *BUSCADOR*



El usuario con rol **BUSCADOR** mantiene el flujo básico de búsqueda y agendamiento desarrollado en la entrega anterior, pero ahora cuenta con funcionalidades adicionales que enriquecen su experiencia.



En su panel personal, ahora tiene la opción de contactar directamente al **prestador** desde la sección de **Citas Programadas**. Si el buscador ha agendado un servicio, podrá comunicarse con el prestador de manera directa mediante un enlace a **WhatsApp** usando el número de teléfono del prestador ([RFN-10](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-10)). **Nota:** La comunicación solo se generará si el prestador tiene su número de teléfono registrado en el sistema. Si no tiene el número registrado, el sistema indicará que el usuario no tiene su número registrado.



Asimismo, el **buscador** ahora puede ingresar a su panel personal y acceder a la opción **“Cambiar rol”**. Si desea ofrecer servicios además de buscar, puede cambiar su rol a **Prestador**, accediendo al formulario correspondiente para completar su perfil profesional ([RFN-14](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-14)). Esta funcionalidad habilita ambos roles sin perder el historial ni la información anterior.



## Flujo del Usuario con Rol *PRESTADOR*



El usuario con rol **PRESTADOR** también se ha beneficiado de nuevas funcionalidades implementadas en esta entrega.



Desde su panel personal, ahora tiene la opción de contactar directamente al **buscador** que agendó un servicio. Esto es posible desde la sección de **Citas Programadas**, donde el prestador puede ver las citas agendadas y comunicarse con el buscador mediante un enlace a **WhatsApp** utilizando el número de teléfono del buscador ([RFN-10](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-10)). **Nota:** Al igual que en el caso del buscador, la comunicación solo se generará si el buscador tiene su número registrado en el sistema. Si no tiene el número registrado, el sistema indicará que el usuario no tiene su número registrado.



Además, si el prestador desea también buscar servicios, puede acceder a la opción **“Cambiar rol”** y activar el rol de *Buscador*, accediendo así al flujo completo de búsqueda y agendamiento sin necesidad de crear una nueva cuenta ([RFN-14](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-14)).



De este modo, los prestadores ahora tienen mayor control sobre su información y mayor flexibilidad de uso, gestionando su identidad y roles desde una interfaz integrada.



## Requerimientos Funcionales Implementados (Entrega 2)



Los siguientes requerimientos fueron implementados total o parcialmente como parte de los flujos funcionales abordados en esta segunda entrega:



* **RFN-10** – Chat interno entre usuarios (implementado como enlace a WhatsApp a través del número de teléfono del prestador o buscador)  

* **RFN-14** – Cambio de rol posterior al registro



## Requerimientos No Implementados (Pendientes)



Los siguientes requerimientos **no se abordaron en esta entrega** y están pendientes para próximas iteraciones:



* **RFN-08** – Acceso al perfil del prestador 

* **RFN-12** – Edición de perfil personal del usuario *(No se implementó en esta entrega, los usuarios no pueden editar su perfil personal aún)*  

* **RFN-09** – Notificaciones automáticas por eventos *(Aún no se genera ni muestra notificación automática en panel ni por correo)*  

* **RFN-13** – Panel de administración del sistema *(No se encuentra implementado el panel exclusivo para gestionar contenido y usuarios)*