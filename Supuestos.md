## Supuestos para Requerimientos Funcionales

Dado que la información sobre las especificaciones de la plataforma estaba incompleta, se asumieron los siguientes puntos para definir los requerimientos funcionales:

* **Acceso autenticado**:
  Se asume que todo usuario debe estar registrado y autenticado para acceder a funciones clave. Solo usuarios con cuenta activa pueden buscar, agendar, publicar o calificar servicios.

* **Paneles diferenciados por rol**:
  Se asume que cada tipo de usuario (Buscador / Prestador / Administrador) cuenta con su propio panel de control personalizado.

* **Sin gestión de pagos**:
  Se asume que la plataforma no gestiona pagos ni transacciones. Las citas se consideran acuerdos externos entre las partes.

* **Agenda del prestador**:
  Se asume que los prestadores definen manualmente su agenda desde su panel personal.

* **Reserva sujeta a disponibilidad**:
  Se asume que solo se pueden reservar servicios que tengan horarios disponibles en la agenda del prestador. *(Aún no se implementa)*

* **Servicios visibles según disponibilidad**:
  Se asume que el perfil de un prestador solo es visible si tiene al menos un servicio activo.

* **Restricción de calificaciones**:
  Se asume que las calificaciones solo pueden emitirse si la cita fue efectivamente completada.

* **Una calificación por cita**:
  Se asume que cada cita puede ser calificada una sola vez y que la reseña no puede ser editada ni eliminada después de emitida.

* **Validación visual inmediata**:
  Se asume que los formularios del sistema cuentan con validación inmediata y retroalimentación visual.

* **Notificaciones por rol**:
  Se asume que las notificaciones del sistema son automáticas y diferenciadas por rol. *(Aún no se implementa)*

* **Restricción de fechas pasadas**:
  Se asume que el sistema impide el agendamiento de servicios con fechas ya pasadas.

* **Moderación manual de reportes**:
  Se asume que los reportes enviados por usuarios son gestionados manualmente por el administrador. *(Aún no se implementa)*

* **Arquitectura por roles**:
  Se asume una arquitectura basada en roles claramente separados.

* **Unicidad de correo electrónico**:
  Se asume que el sistema bloquea la creación de cuentas con correos electrónicos duplicados.

* **Multiplicidad de roles por usuario**:
  Se asume que un usuario puede tener múltiples roles sin requerir cuentas separadas. *(Aún no se implementa)*

* **Asociación de calificaciones a citas**:
  Se asume que las calificaciones están asociadas a una cita completada, no directamente al perfil del prestador.

---

## Supuestos para Requerimientos No Funcionales

* **Stack tecnológico obligatorio**:
  Se asume que el sistema será desarrollado usando React.js para el frontend, Spring Boot para el backend y MySQL como base de datos, manteniendo este stack de forma uniforme durante todo el desarrollo.

* **Pruebas unitarias automatizadas**:
  Se asume que se realizarán pruebas unitarias automatizadas usando Jest (frontend) y JUnit 5 con Mockito (backend).

* **Pruebas funcionales manuales**:
  Se asume que se realizarán pruebas manuales tanto en backend como frontend para verificar los flujos principales desde la perspectiva del usuario. Estas pruebas complementarán las pruebas unitarias.

* **Cifrado de contraseñas**:
  Se asume que las contraseñas se almacenarán cifradas en la base de datos utilizando algoritmos robustos.

* **Comunicación segura (HTTPS)**:
  Se asume que todas las instancias del sistema utilizarán HTTPS desde el desarrollo hasta la producción.

* **Tiempo de carga optimizado**:
  Se asume que se seguirán buenas prácticas de desarrollo web para lograr una carga rápida de la vista inicial.

* **Validación inmediata en formularios**:
  Se asume que la validación se aplicará en el frontend, proporcionando retroalimentación visual instantánea.

* **Acceso rápido a funcionalidades clave**:
  Se asume que el diseño UX facilitará tareas esenciales como buscar, agendar y publicar servicios, con navegación simplificada.

* **Registro de acciones administrativas**:
  Se asume que se mantendrá un log seguro para registrar únicamente las acciones críticas realizadas por administradores.


