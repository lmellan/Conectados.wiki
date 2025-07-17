# • Requerimiento 1

**ID:** RFN-01  
**Nombre:** Registro de usuarios y selección de rol  
**Prioridad:** Alta → Es el punto de entrada obligatorio al sistema. Sin esto, no hay interacción.  

**Descripción:**  
El sistema deberá permitir el registro de nuevos usuarios mediante un formulario accesible desde la página principal.
Si el usuario selecciona la opción "Buscar servicios", el formulario solicitará nombre completo, correo electrónico y contraseña.
En cambio, si elige la opción "Ofrecer servicios", además de los datos anteriores, deberá ingresar su disponibilidad, profesión, zona de atención y una descripción general de los servicios que ofrece.
Una vez enviado el formulario, se habilitarán las funcionalidades correspondientes según el rol seleccionado.

**Criterios de aceptación:**
1. El sistema debe registrar correctamente la cuenta si todos los datos son válidos.  
2. El sistema no permite continuar si falta información obligatoria.  
3. El usuario puede seleccionar solo un rol inicial al finalizar el registro.  
4. El sistema no permite la creación de 2 cuentas con el mismo correo.

**Restricciones y validaciones:**
1. El correo debe ser único y válido (formato estándar).  
2. El campo nombre debe contener solo letras, diacríticas y espacios.**



# • Requerimiento 2

**ID:** RFN-02  
**Nombre:** Creación y publicación de servicios ofrecidos  
**Prioridad:** Alta → Es el núcleo de la oferta en la plataforma

**Descripción:**  
El sistema deberá permitir que los prestadores creen y publiquen servicios
personalizados que deseen ofrecer. Cada servicio incluirá:
1. Un título
2. Una Categoría
3. Una descripción del servicio
4. Un precio
5. Una imagen (opcional)
6. La zona de atención
El servicio será visible para los usuarios buscadores una vez que todos los campos obligatorios
estén completos y validados.

**Criterios de aceptación:**
1. El sistema permite al prestador crear múltiples servicios desde su panel. 
2. El sistema impide publicar un servicio si falta alguno de los campos obligatorios. 
3. Al guardar un servicio exitosamente, este queda visible en los resultados de búsqueda. 
4. El sistema muestra un mensaje de éxito al publicar correctamente. 


**Restricciones y validaciones:**
1. El precio debe ser un número mayor a 0. 
2. La imagen debe estar en formato .jpg o .png y no superar los 5 MB. 
3. La zona de atención y la categoría deben seleccionarse desde una lista disponible en el sistema. 
4. El título debe tener entre 5 y 100 caracteres. 
5. La descripción debe tener entre 10 y 500 caracteres.



# • Requerimiento 3

**ID:** RFN-03  
**Nombre:** Búsqueda de servicios con filtros  
**Prioridad:** Alta → Es la función esencial para que los buscadores encuentren lo que necesitan.

**Descripción:**  
El sistema deberá permitir que los usuarios consulten servicios disponibles mediante una búsqueda que combine múltiples filtros: nombre del servicio, categoría, zona de atención y rango de precios.  
Los resultados se mostrarán en tiempo real o al hacer clic en el botón “Buscar”. Si no se encuentran coincidencias, se mostrará un mensaje informativo.

**Criterios de aceptación:**
1. El sistema muestra resultados que cumplen con todos los filtros aplicados.  
2. El usuario puede combinar múltiples filtros en una misma búsqueda.  
3. Si no hay coincidencias, se muestra el mensaje: “No se encontraron servicios que coincidan con tu búsqueda”.  
4. Los resultados se actualizan tras cada búsqueda ejecutada.

**Restricciones y validaciones:**
1. Los campos de búsqueda no deben quedar vacíos al presionar "Buscar".   
2. La zona de atención y la categoría deben seleccionarse desde una lista disponible en el sistema.


# • Requerimiento 4

**ID:** RFN-04  
**Nombre:** Visualización detallada de un servicio seleccionado  
**Prioridad:** Alta → Proporciona la información necesaria para que los usuarios decidan si contratar un servicio. Refuerza la confianza y claridad previa a la acción.

**Descripción:**  
Tras realizar una búsqueda, el sistema deberá permitir que el usuario acceda a una vista detallada del servicio seleccionado.  
Esta vista mostrará todos los datos del servicio y del prestador que lo ofrece, así como todas las reseñas asociadas. La vista deberá incluir:  
- Nombre del servicio  
- Descripción completa  
- Precio  
- Zona de atención
- Disponibilidad del prestador  
- Imágen del servicio 
- Nombre y valoración del prestador  
- Listado completo de reseñas con fecha, comentario y puntuación

**Criterios de aceptación:**
1. El sistema muestra todos los datos públicos del servicio en una vista clara y ordenada.  
2. Se presentan todas las reseñas asociadas al servicio.  
3. Si el servicio no tiene reseñas, se muestra el mensaje: “Este servicio aún no ha sido calificado”.  
4. El usuario puede acceder al perfil del prestador desde esta vista.

**Restricciones y validaciones:**
1. Si hay muchas reseñas, la interfaz debe soportar scroll o paginación fluida.


# • Requerimiento 5

**ID:** RFN-05  
**Nombre:** Agendamiento de servicios (citas) 
**Prioridad:** Alta → Es el puente entre búsqueda y contratación real.

**Descripción:**  
Desde el servicio, el sistema deberá mostrar una sección que le permita al usuario con rol "BUSCADOR" seleccionar una fecha y hora disponible para agendar un servicio.  
El sistema verificará que el horario esté libre antes de registrar la cita y notificará a ambas partes una vez confirmada.

**Criterios de aceptación:**
1. El usuario puede ver los horarios disponibles y seleccionar uno.  
2. El sistema bloquea horarios ya reservados y no disponibles.  
3. Tras confirmar la cita, se guarda en el historial del buscador y del prestador.  
4. Se envían notificaciones automáticas a ambas partes.

**Restricciones y validaciones:**
1. No se pueden agendar fechas pasadas.  
2. Solo se pueden reservar horarios definidos por el prestador.  
3. Un usuario no podrá tener dos citas en la misma franja horaria.  
4. Solo servicios activos y prestadores habilitados pueden ser agendados.


# • Requerimiento 6

**ID:** RFN-06  
**Nombre:** Panel personal del usuario Buscador  
**Prioridad:** Alta-Media → Centraliza las funciones principales del buscador como gestión de citas, chats y calificaciones, lo que mejora la experiencia y el control del usuario.

**Descripción:**  
El sistema deberá proporcionar a los usuarios con rol **"Buscador"** un panel personal desde donde podrán:  
- Consultar su historial de citas (completadas, canceladas)  
- Visualizar sus próximas citas (citas agendadas pendientes)  
- Cancelar citas agendadas antes de su fecha y hora programadas  
- Acceder a los servicios agendados y calificarlos si desea  
- Visualizar y administrar sus conversaciones de chat  
- Recibir y gestionar notificaciones relevantes  
- Editar su información personal  

**Criterios de aceptación:**
1. El usuario puede acceder a su panel tras ingresar a su cuenta.  
2. El usuario puede cancelar citas pendientes desde el panel, si aún no han sido realizadas.  
3. El usuario puede calificar servicios completados directamente desde el panel.  
4. El usuario puede ver su bandeja de chat activa y el historial de mensajes.  

**Restricciones y validaciones:**
1. Solo usuarios autenticados con rol **“Buscador”** podrán acceder a este panel.  
2. No se permite cancelar citas una vez que la fecha y hora programadas hayan pasado.  
 


# • Requerimiento 7

**ID:** RFN-07  
**Nombre:** Panel personal del usuario Prestador  
**Prioridad:** Alta-Media → Permite al prestador mantener sus servicios, agenda y comunicaciones organizadas, mejorando así la eficiencia de la contratación.

**Descripción:**  
El sistema deberá proporcionar a los usuarios con rol **"PRESTADOR"** un panel personal desde donde podrán:  
- Visualizar sus servicios
- Visualizar y gestionar su agenda de citas  
- Publicar nuevos servicios y editar o eliminar los existentes  
- Consultar las reseñas y calificaciones recibidas  
- Acceder a su bandeja de mensajes para gestionar la comunicación con buscadores  
- Editar su información profesional 

**Criterios de aceptación:**
1. El prestador puede acceder a su panel tras ingresar a su cuenta.  
2. Puede visualizar su agenda (citas programadas) ordenada cronológicamente.  
3. Puede modificar o eliminar servicios publicados directamente desde el panel.  
4. Puede responder mensajes de buscadores en tiempo real.

**Restricciones y validaciones:** 
1. Las citas pasadas no pueden ser editadas ni eliminadas, solo visualizadas como historial.


# • Requerimiento 8

**ID:** RFN-08  
**Nombre:** Acceso al perfil del prestador  
**Prioridad:** Media → Permite conocer la trayectoria completa y los servicios de un prestador, así como contactar. Es importante para la toma de decisión informada.

**Descripción:**  
El sistema deberá permitir que los usuarios con rol **“BUSCADOR”** accedan al perfil completo de un prestador, ya sea desde los resultados de búsqueda o desde la vista de un servicio.  
El perfil incluirá:  
- Descripción del prestador  
- Servicios publicados y sus detalles
- Agenda de disponibilidad  
- Valoración general  

El perfil también deberá permitir agendar un servicio o iniciar un chat.

**Criterios de aceptación:**
1. El usuario puede acceder al perfil desde resultados o desde la vista de servicio.  
2. Toda la información pública del prestador se muestra correctamente.  
3. El usuario puede ver y seleccionar botones como "Chatear".

**Restricciones y validaciones:**
1. El chat solo se puede iniciar si el buscador ha iniciado sesión y no ha sido bloqueado por el prestador previamente.
2. Los servicios inactivos o eliminados por el prestador no se mostrarán en el perfil.  
3. El perfil no puede ser accedido si el prestador ha sido suspendido o bloqueado por el sistema.  


# • Requerimiento 9

**ID:** RFN-09  
**Nombre:** Notificaciones automáticas por eventos  
**Prioridad:** Alta-Media → Asegura que los usuarios estén informados de cambios relevantes, reduciendo errores y mejorando la experiencia general de uso.

**Descripción:**  
El sistema deberá generar notificaciones automáticas asociadas a eventos relevantes según el rol activo del usuario. Estas notificaciones serán almacenadas en el sistema y se mostraran en el panel de cada usuario.

Cada tipo de usuario recibirá notificaciones adaptadas a sus actividades:

- **Buscadores:** Por confirmación, cancelación o modificación de citas, recepción de nuevos mensajes y recordatorios de servicios próximos.  
- **Prestadores:** Por nuevas reservas, cancelaciones de clientes, mensajes nuevos y nuevas reseñas recibidas.  
- **Administradores:** Por reportes de usuarios o contenido, actividad inusual o alertas del sistema.

Las notificaciones deberán incluir al menos:

- Fecha y hora  
- Tipo (CitaConfirmada, MensajeNuevo, CitaCancelada, ReseñaNueva, ReporteRecibido, entre otros)  
- Contenido (resumen textual del evento)

**Criterios de aceptación:**
1. El sistema debe generar una notificación en tiempo real cada vez que ocurra un evento relevante, de acuerdo con el rol del usuario.  
2. Las notificaciones deben mostrarse en la interfaz de usuario (panel personal).  
3. El contenido de la notificación debe ser claro, indicando tipo de evento, fecha y personas involucradas si aplica.  
4. El historial de notificaciones debe estar disponible para consulta desde el panel personal.

**Restricciones y validaciones:**
1. No se deben duplicar notificaciones para un mismo evento y cuenta.  
2. Las notificaciones deben almacenarse con su fecha, hora, tipo y contenido.
3. Las notificaciones deben mostrarse en orden cronológico.


# • Requerimiento 10

**ID:** RFN-10  
**Nombre:** Chat interno entre usuarios  
**Prioridad:** Media → Facilita coordinación, sin embargo, el sistema podría funcionar inicialmente sin esta opción.

**Descripción:**  
El sistema deberá permitir que los usuarios con rol *BUSCADOR* se comuniquen directamente con prestadores mediante una interfaz de chat en tiempo real.  
El historial de mensajes será accesible desde el panel personal.

**Criterios de aceptación:**
1. El usuario puede iniciar una conversación desde el perfil del prestador.  
2. Los mensajes se envían y reciben en tiempo real.  
3. El sistema guarda todo el historial y lo muestra correctamente.

**Restricciones y validaciones:**
1. El mensaje debe tener un máximo de 1000 caracteres.  
2. No se permiten archivos adjuntos ni enlaces externos.



# • Requerimiento 11

**ID:** RFN-11  
**Nombre:** Calificación de servicios  
**Prioridad:** Media → Mejora la comunicación directa entre buscador y prestador. Aunque no esencial para operar, reduce fricciones y malentendidos.

**Descripción:**  
El sistema deberá permitir a los usuarios con rol *BUSCADOR* calificar un servicio luego de su realización.  
La calificación podrá realizarse desde el historial de citas del usuario, únicamente si la cita correspondiente ha sido marcada como "completada".

La evaluación incluirá:
- Una puntuación entre 1 y 5 estrellas  
- Un comentario   

Cada usuario podrá emitir una única calificación por servicio reservado.  
Las calificaciones serán visibles en desde el detalle del servicio del prestador.

**Criterios de aceptación:**
1. El sistema muestra un botón “Dejar reseña” solo para servicios completados.  
2. El usuario puede dejar una calificación desde su historial de citas.  
3. El sistema acepta solo una calificación por cada cita.  
4. La calificación se publica automáticamente en el perfil del prestador.  
5. El sistema confirma visualmente el éxito del envío.

**Restricciones y validaciones:**
1. El comentario debe tener entre 5 y 500 caracteres.  
2. El usuario no podrá modificar ni eliminar la calificación después de enviarla.


# • Requerimiento 12

**ID:** RFN-12  
**Nombre:** Edición de perfil personal del usuario  
**Prioridad:** Media → Permite mantener la información actualizada, pero su impacto es más complementario que esencial.

**Descripción:**  
El sistema deberá permitir que cualquier usuario registrado edite su información personal desde su panel personal.  
Los campos editables incluyen: correo electrónico, contraseña y foto de perfil.  
Los cambios se aplican de inmediato tras su validación.

**Criterios de aceptación:**
1. El usuario puede acceder a “Editar perfil” desde su panel.  
2. El sistema valida los datos antes de guardarlos.  
3. Se muestra un mensaje de confirmación tras editar correctamente.  
4. El nuevo correo no debe coincidir con otro ya registrado.

**Restricciones y validaciones:**
1. La contraseña debe tener al menos 8 caracteres, una mayúscula y un número.  
2. El nuevo correo debe tener formato válido y ser único en el sistema.  
3. Los cambios se reflejan de forma inmediata.



# • Requerimiento 13

**ID:** RFN-13  
**Nombre:** Panel de administración del sistema  
**Prioridad:** Medio-Baja → Permite controlar contenido y comportamiento de usuarios, pero no interviene directamente en el flujo central de contratación.

**Descripción:**  
El sistema deberá incluir un panel exclusivo para el administrador que permita gestionar usuarios, servicios publicados, reseñas y reportes.  
Desde este panel, el administrador podrá aprobar, editar, suspender o eliminar contenidos, y emitir advertencias.  
Toda acción deberá ser registrada para auditoría.

**Criterios de aceptación:**
1. El administrador puede visualizar listados filtrables por tipo de contenido.  
2. Puede aplicar acciones sobre cada elemento con confirmación previa.  
3. El acceso al panel está restringido a cuentas con rol administrativo.

**Restricciones y validaciones:**
1. Solo usuarios autenticados con privilegios de administrador pueden acceder al panel.  
2. No se permite eliminar contenido sin una confirmación explícita del administrador.



# • Requerimiento 14

**ID:** RFN-14  
**Nombre:** Cambio de rol posterior al registro  
**Prioridad:** Baja → Aumenta la flexibilidad de los usuarios, pero no es imprescindible para el funcionamiento inicial de la plataforma.

**Descripción:**  
El sistema deberá permitir que los usuarios registrados puedan cambiar su rol inicial desde el panel personal.  
El usuario podrá pasar de “Buscador” a “Prestador” o viceversa.  
Si selecciona “Ofrecer servicios”, deberá completar su perfil de prestador antes de activar el nuevo rol.  
Las funcionalidades del nuevo rol se habilitarán una vez validada la información correspondiente.

**Criterios de aceptación:**
1. El usuario puede acceder a la opción “Cambiar rol” desde su panel personal.  
2. Si selecciona “Prestador”, el sistema lo redirige al formulario de creación de perfil.  
3. El sistema valida los datos y confirma el cambio de rol.  
4. Se habilitan las funcionalidades del nuevo rol sin afectar el rol anterior.

**Restricciones y validaciones:**
1. El usuario no puede eliminar su rol anterior, solo añadir un nuevo rol.  
2. El cambio de rol requiere completar todos los campos obligatorios del nuevo perfil.  
3. El cambio de rol debe quedar registrado en el historial del usuario.




