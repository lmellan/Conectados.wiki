# Tests Unitario - Frontend 

**30-06-2025: Se actualizaron las pruebas con los nuevos cambios en el Front-end para la entrega 3**

Este documento describe las pruebas automatizadas realizadas con **Jest + React Testing Library** en la aplicación **Conectados**.


## Cómo ejecutar las pruebas

Asegúrate de tener Jest y React Testing Library instalados. Puedes ejecutar todas las pruebas con:

```bash
npm test
```

También puedes correr un archivo específico, por ejemplo:

```bash
npm test CreateServicePage.test.jsx
```

Para ver la cobertura de pruebas:

```bash
npm test -- --coverage
```



### Pruebas en Context:

```
PASS src/context/AuthContext.test.jsx
  AuthContext
    ✓ debería inicializarse con valores nulos si no hay nada en localStorage (571 ms)
    ✓ debería inicializarse con datos de localStorage si existen (23 ms)
    ✓ login debería establecer user, token, rolActivo y navegar (333 ms)
    ✓ logout debería limpiar user, token, rolActivo y navegar (97 ms)
    ✓ useEffect debería configurar el header de autorización cuando el token está presente (6 ms)
    ✓ useEffect debería eliminar el header de autorización cuando el token es nulo (62 ms)
    switchRole
      ✓ debería actualizar el rol activo y navegar al dashboard correcto si la API es exitosa (58 ms)
      ✓ debería mostrar una alerta si no hay usuario o token (49 ms)
      ✓ debería mostrar una alerta si la llamada a la API falla (60 ms)
```

### Pruebas en Pages:

```

PASS src/pages/HomePage.test.jsx
  Página Principal (HomePage)
    Sección Hero
      ✓ debería renderizar el título principal, la descripción y los botones de acción (161 ms)
    Sección de Servicios Destacados
      ✓ debería mostrar solo los 3 servicios con la calificación más alta (102 ms)
      ✓ debería mostrar un mensaje si no hay servicios disponibles (27 ms)
    Sección de Testimonios
      ✓ debería renderizar una tarjeta por cada testimonio en los datos (60 ms)
      ✓ debería mostrar un mensaje si no hay testimonios disponibles (51 ms)
    Sección de Llamada a la Acción (CTA)
      ✓ debería renderizar el título y el botón de registro para profesionales (105 ms)

PASS src/pages/CreateReviewPage.test.jsx (5.412 s)
  Página de Creación de Reseña (CreateReviewPage)
    ✓ debería mostrar "Cargando..." mientras se obtienen los datos de la cita (450 ms)
    ✓ debería mostrar el formulario después de cargar los datos de la cita (857 ms)
    ✓ debería redirigir si el usuario no tiene el rol de "BUSCADOR" (18 ms)
    ✓ debería actualizar la valoración al hacer clic en las estrellas (115 ms)
    ✓ debería mostrar errores de validación si el formulario está incompleto (299 ms)
    ✓ debería enviar la reseña y navegar al dashboard exitosamente (305 ms)
    ✓ debería manejar un error si la API falla al crear la reseña (954 ms)

PASS src/pages/UserDashboard.test.jsx (5.626 s)
  UserDashboard
    ✓ no renderiza nada y no hace llamadas a la API si no hay usuario (448 ms)
    ✓ debe renderizar la información del usuario y el botón para buscar servicios (299 ms)
    ✓ debe mostrar el banner "Conviértete en Profesional" si el usuario no es profesional (122 ms)
    ✓ no debe mostrar el banner "Conviértete en Profesional" si el usuario es profesional (54 ms)
    ✓ debe cargar y mostrar las citas pendientes (502 ms)
    ✓ debe mostrar mensaje de "No tienes citas programadas" si no hay pendientes (134 ms)
    ✓ debe cambiar a la pestaña "Completada" y mostrar las citas completadas (322 ms)
    ✓ debe mostrar "Dejar Reseña" si la cita no ha sido reseñada y "Ya has dejado una reseña" si sí (218 ms)
    ✓ debe cancelar una cita pendiente al hacer clic en el botón "Cancelar" (140 ms)
    ✓ no debe cancelar la cita si el usuario cancela la confirmación (79 ms)
    ✓ debe abrir WhatsApp con el mensaje correcto al hacer clic en "Contactar por WhatsApp" (84 ms)
    ✓ debe mostrar una alerta si el prestador no tiene un número de WhatsApp (86 ms)
    ✓ debe registrar un error en la consola si falla la carga de citas (146 ms)
    ✓ debe mostrar una alerta de error si falla la cancelación de una cita (133 ms)

PASS src/pages/CreateServicePage.test.jsx
  Página de Creación de Servicio (CreateServicePage)
    ✓ no debería renderizar el formulario si el usuario no ha iniciado sesión (52 ms)
    ✓ debería renderizar todos los campos del formulario y los botones (259 ms)
    ✓ debería actualizar el estado de los campos de texto al recibir entrada (146 ms)
    ✓ debería actualizar el estado de los campos de selección al elegir una opción (84 ms)
    ✓ debería mostrar la vista previa de la imagen cuando se selecciona un archivo (67 ms)
    ✓ debería mostrar errores de validación para campos requeridos al enviar el formulario vacío (97 ms)
    ✓ debería mostrar un error si el precio no es un número positivo (220 ms)
    ✓ debería enviar el formulario exitosamente y navegar al panel de control (204 ms)
    ✓ debería mostrar un mensaje de error si la creación del servicio falla en la API (159 ms)
    ✓ el botón Cancelar debería navegar al panel de control (110 ms)

PASS src/pages/EditServicePage.test.jsx
  Página de Edición de Servicio (EditServicePage)
    ✓ debería mostrar el estado de carga inicialmente (199 ms)
    ✓ debería obtener los datos del servicio y rellenar el formulario en el renderizado inicial (192 ms)
    ✓ debería redirigir si el usuario identificado no es el propietario del servicio (31 ms)
    ✓ debería manejar un error de carga (fetch) y redirigir (35 ms)
    ✓ debería actualizar los campos del formulario al recibir entrada del usuario (54 ms)
    ✓ debería mostrar la nueva vista previa de la imagen cuando se selecciona un archivo (118 ms)
    ✓ debería mostrar errores de validación al enviar un formulario inválido (85 ms)
    ✓ debería enviar los datos actualizados del formulario y navegar exitosamente (153 ms)
    ✓ debería navegar al panel de control al hacer clic en el botón Cancelar (125 ms)

PASS src/pages/ServiceDetailPage.test.jsx
  Página de Detalles del Servicio (ServiceDetailPage)
    ✓ debería mostrar el estado de carga inicialmente (56 ms)
    ✓ debería mostrar los detalles del servicio después de obtenerlos (61 ms)
    ✓ debería mostrar 'Servicio no encontrado' si la API devuelve un error (60 ms)
    ✓ debería mostrar el formulario de reserva para un usuario 'BUSCADOR' (125 ms)
    ✓ NO debería mostrar el formulario de reserva si el usuario es un 'PRESTADOR' (50 ms)
    ✓ NO debería mostrar el botón de solicitar servicio si el usuario NO está logueado (21 ms)
    ✓ debería mostrar errores de validación si no se selecciona fecha u hora (101 ms)
    ✓ debería reservar un servicio exitosamente y mostrar un modal de éxito (80 ms)
    ✓ debería mostrar un error de la API si la reserva falla (98 ms)

PASS src/pages/BecomeProPage.test.jsx
  BecomeProPage
    ✓ debe renderizar todos los elementos clave del formulario (445 ms)
    ✓ debe actualizar los valores de los campos de texto y select al escribir/seleccionar (157 ms)
    ✓ debe permitir seleccionar y deseleccionar categorías y días de disponibilidad (150 ms)
    ✓ debe enviar el formulario exitosamente y navegar al dashboard (171 ms)
    ✓ debe mostrar un error si el usuario no está identificado (user.correo es nulo) (149 ms)
    ✓ debe mostrar un error si no se selecciona categoría o disponibilidad (84 ms)
    ✓ debe mostrar un mensaje de error si la llamada a la API falla (175 ms)

PASS src/pages/SearchPage.test.jsx
  Página de Búsqueda (SearchPage)
    ✓ debería obtener y mostrar todos los servicios, ordenados por valoración por defecto (109 ms)
    ✓ debería filtrar los servicios según el término de búsqueda (58 ms)
    ✓ debería filtrar los servicios al seleccionar una categoría (67 ms)
    ✓ debería reordenar los servicios por precio ascendente (69 ms)
    ✓ debería reordenar los servicios por precio descendente (53 ms)
    ✓ debería resetear todos los filtros al hacer clic en "Limpiar filtros" (152 ms)
    ✓ debería mostrar un mensaje si ningún servicio coincide con los filtros (90 ms)

PASS src/pages/ProDashboard.test.jsx
  Panel de Profesional (ProDashboard)
    ✓ debería mostrar "Acceso denegado" si el usuario no es un prestador (33 ms)
    ✓ debería cargar y mostrar los servicios del profesional en la pestaña por defecto (80 ms)
    ✓ debería cambiar a la pestaña de citas y mostrar las citas pendientes (158 ms)
    ✓ debería cambiar a la pestaña de historial y mostrar las citas completadas (129 ms)
    ✓ debería abrir el modal de confirmación y eliminar un servicio al confirmar (206 ms)
    ✓ debería abrir el modal de reprogramación al hacer clic en "Reprogramar" (140 ms)

PASS src/pages/ProProfilePage.test.jsx
  Página de Perfil de Profesional (ProProfilePage)
    ✓ debería mostrar el estado de carga inicialmente (49 ms)
    ✓ debería mostrar un mensaje de "Profesional no encontrado" si el ID no es válido (26 ms)
    ✓ debería mostrar el perfil completo del profesional después de cargar (74 ms)
    ✓ debería mostrar solo los servicios que pertenecen al profesional (81 ms)
    ✓ debería calcular la calificación general y mostrar las reseñas correctas (63 ms)
    ✓ debería mostrar un mensaje cuando el profesional no tiene servicios publicados (12 ms)

PASS src/pages/RegisterPage.test.jsx
  Página de Registro (RegisterPage)
    ✓ debería renderizar todos los campos del formulario y el botón de registro (89 ms)
    ✓ debería actualizar los campos del formulario al llenarlos (18 ms)
    ✓ debería mostrar un error si las contraseñas no coinciden (72 ms)
    ✓ debería mostrar un error si el formato del número de celular es incorrecto (41 ms)
    ✓ debería enviar el formulario y navegar a /login en un registro exitoso (146 ms)
    ✓ debería mostrar un mensaje de error de la API si el registro falla (157 ms)

PASS src/pages/LoginPage.test.jsx
  Página de Inicio de Sesión (LoginPage)
    ✓ debería renderizar el formulario de inicio de sesión correctamente (209 ms)
    ✓ debería actualizar los campos de email y contraseña al escribir (29 ms)
    ✓ debería llamar a la API, ejecutar login y navegar al dashboard en un inicio de sesión exitoso (42 ms)
    ✓ debería mostrar un mensaje de error si las credenciales son incorrectas (71 ms)
    ✓ debería tener un enlace a la página de registro (10 ms)
```



### Pruebas en Components:

```

PASS src/components/RescheduleAppointmentModal.test.jsx
  RescheduleAppointmentModal
    ✓ debe renderizar el modal con la información de la cita y el calendario de disponibilidad (331 ms)
    ✓ debe inicializar la fecha y hora con los valores de la reserva (48 ms)
    ✓ debe mostrar horas disponibles correctamente según el rango del prestador (36 ms)
    ✓ debe mostrar un mensaje de error si se intenta reprogramar sin seleccionar fecha (116 ms)
    ✓ debe mostrar un mensaje de error si se intenta reprogramar sin seleccionar hora (63 ms)
    ✓ debe mostrar un error si se intenta reprogramar una fecha en el pasado (101 ms)
    ✓ debe llamar a la API de reprogramación con los datos correctos al confirmar (107 ms)
    ✓ debe mostrar un mensaje de error si la llamada a la API falla (180 ms)
    ✓ debe deshabilitar los botones mientras la reprogramación está en progreso (255 ms)
    ✓ debe llamar a onClose cuando se hace clic en el botón Cancelar (68 ms)
    ✓ no debe renderizar el modal si booking es nulo (3 ms)

PASS src/components/Header.test.jsx
  Header
    ✓ debe mostrar los enlaces "Iniciar Sesión" y "Registrarse" cuando el usuario no está autenticado (127 ms)
    ✓ debe tener un enlace a la página principal con el texto "Conectados" (28 ms)
    ✓ debe mostrar el enlace "Buscar Servicios" siempre (31 ms)
    ✓ debe navegar a /login al hacer clic en "Iniciar Sesión" (38 ms)
    ✓ debe navegar a /register al hacer clic en "Registrarse" (26 ms)
    ✓ debe mostrar enlaces de usuario autenticado (Mi Panel, Saludo, Cerrar Sesión) y no el selector de rol si tiene un solo rol (100 ms)
    ✓ debe navegar a /dashboard al hacer clic en "Mi Panel" (24 ms)
    ✓ debe llamar a logout y navegar a la página principal al hacer clic en "Cerrar Sesión" (24 ms)
    ✓ debe mostrar el selector de rol cuando el usuario tiene múltiples roles (63 ms)
    ✓ debe llamar a switchRole con el nuevo rol cuando se selecciona una opción en el combobox (33 ms)
    ✓ debe mostrar "Profesional" para el rol "PRESTADOR" y "Buscador" para otros roles en el selector (54 ms)

PASS src/components/Footer.test.jsx
  Footer
    ✓ debe renderizar las secciones principales del footer: Conectados, Enlaces y Contacto (198 ms)
    ✓ debe renderizar el texto descriptivo de la sección "Conectados" (13 ms)
    ✓ debe renderizar los enlaces de navegación con las rutas correctas (81 ms)
    ✓ debe renderizar la información de contacto (email y teléfono) (14 ms)
    ✓ debe renderizar el texto de copyright con el año actual (8 ms)
    ✓ el footer debe tener la clase de fondo bg-gray-100 (10 ms)

PASS src/components/ConfirmationModal.test.jsx
  ConfirmationModal
    ✓ debe renderizar el título y el mensaje correctamente (17 ms)
    ✓ debe mostrar los botones de "Confirmar" y "Cancelar" por defecto (51 ms)
    ✓ debe usar el texto personalizado para el botón de confirmar (34 ms)
    ✓ debe usar el texto personalizado para el botón de cancelar (25 ms)
    ✓ no debe mostrar el botón de cancelar cuando showCancel es falso (15 ms)
    ✓ debe llamar a onConfirm cuando se hace clic en el botón de confirmar (24 ms)
    ✓ debe llamar a onCancel cuando se hace clic en el botón de cancelar (32 ms)
    ✓ el botón de confirmar debe tener clases de estilo destructivo cuando isDestructive es verdadero (30 ms)
    ✓ el botón de confirmar debe tener clases de estilo no destructivo por defecto (28 ms)
    ✓ el modal debe tener el rol de diálogo (implícito por estructura o explícito) (17 ms)

PASS src/components/ServiceCard.test.jsx
  ServiceCard
    ✓ should render service name, description, category, and price (152 ms)
    ✓ should render the provider name and avatar (21 ms)
    ✓ should display the service image from the service object (40 ms)
    ✓ should use a placeholder image when service.foto is null or undefined (29 ms)
    ✓ should use UI Avatars for provider image when service.prestador.imagen is null or undefined (56 ms)
    ✓ should render "Ver detalles" link pointing to the correct service ID (87 ms)
    ✓ should apply the line-clamp-2 class to the description paragraph (39 ms)

PASS src/components/CategoryList.test.jsx
  CategoryList
    ✓ debe renderizar todas las categorías definidas en el array (91 ms)
    ✓ cada enlace de categoría debe navegar a la URL de búsqueda correcta (36 ms)
    ✓ debe renderizar el ícono correcto para cada categoría (17 ms)
    ✓ el contenedor principal debe tener las clases CSS de grid correctas (42 ms)
    ✓ cada enlace de categoría debe tener las clases de estilo correctas (14 ms)

PASS src/components/FeaturedServiceCard.test.jsx
  FeaturedServiceCard
    ✓ debe renderizar la información principal del servicio correctamente (85 ms)
    ✓ debe usar la imagen del servicio si está disponible (7 ms)
    ✓ debe usar un placeholder si la imagen del servicio no está disponible (9 ms)
    ✓ debe usar la imagen del prestador si está disponible (7 ms)
    ✓ debe generar un avatar si la imagen del prestador no está disponible (8 ms)
    ✓ debe renderizar StarRatingDisplay con el rating correcto (multiplicado por 2) (7 ms)
    ✓ debe renderizar StarRatingDisplay con rating 0 si no hay rating (11 ms)
    ✓ debe mostrar el conteo de reseñas si está disponible (9 ms)
    ✓ no debe mostrar el conteo de reseñas si no está disponible (10 ms)

PASS src/components/AvailabilityCalendar.test.jsx
  AvailabilityCalendar
    ✓ debe renderizar el título y los 7 días de la semana correctamente cuando no hay disponibilidad (61 ms)
    ✓ debe marcar los días correctos como disponibles (Sí y verde) (17 ms)
    ✓ debe mostrar todos los días como disponibles (Sí y verde) cuando se le pasa todos los índices (16 ms)
    ✓ debe mostrar todos los días como no disponibles (No y gris) cuando se le pasa un arreglo vacío (18 ms)
    ✓ el orden de los días en la prop availability no debe afectar el renderizado (18 ms)
    ✓ debe comportarse como si no hubiera disponibilidad si la prop availability es undefined o null (24 ms)
    ✓ debe mostrar el mensaje de horario habitual (15 ms)

PASS src/components/SearchBar.test.jsx
  SearchBar
    ✓ debe renderizar el campo de entrada de búsqueda y un botón "Buscar" (49 ms)
    ✓ debe actualizar el valor del input cuando el usuario escribe (13 ms)
    ✓ debe navegar a la página de resultados de búsqueda con la consulta correcta al enviar el formulario (23 ms)
    ✓ debe navegar a la búsqueda con una consulta vacía si el término de búsqueda está vacío (21 ms)
    ✓ debe aplicar la className personalizada pasada a través de las props al formulario (13 ms)

PASS src/components/StarRatingDisplay.test.jsx
  StarRatingDisplay
    ✓ debe mostrar 5 estrellas completas para un rating de 10 (41 ms)
    ✓ debe mostrar 0 estrellas completas y 5 vacías para un rating de 0 (18 ms)
    ✓ debe mostrar 3 estrellas completas, 1 media y 1 vacía para un rating de 7 (3.5 en escala de 5) (14 ms)
    ✓ debe mostrar 2 estrellas completas, 1 media y 2 vacías para un rating de 5 (2.5 en escala de 5) (25 ms)
    ✓ debe mostrar 0 estrellas completas, 1 media y 4 vacías para un rating de 1 (0.5 en escala de 5) (7 ms)
    ✓ debe mostrar 1 estrella completa, 0 medias y 4 vacías para un rating de 2 (1 en escala de 5) (8 ms)
    ✓ debe mostrar 4 estrellas completas, 0 medias y 1 vacía para un rating de 8 (4 en escala de 5) (13 ms)

PASS src/components/TestimonialCard.test.jsx
  Tarjeta de Testimonio (TestimonialCard)
    ✓ debería renderizar el nombre de usuario, el texto del testimonio y el nombre del servicio (98 ms)
    ✓ debería mostrar la imagen del usuario obtenida del objeto de testimonio (8 ms)
    ✓ debería usar una imagen de reemplazo (placeholder) si userImage es nulo o indefinido (16 ms)
    ✓ debería mostrar el número correcto de estrellas rellenas según la calificación (9 ms)
    ✓ debería mostrar las 5 estrellas rellenas para una calificación de 5 estrellas (6 ms)
    ✓ debería mostrar las 5 estrellas vacías para una calificación de 0 estrellas (25 ms)

PASS src/components/RequireRole.test.jsx
  RequireRole
    ✓ debe renderizar los componentes hijos cuando el rol activo coincide con el rol requerido (22 ms)
    ✓ debe redirigir a /login si rolActivo es null (3 ms)
    ✓ debe redirigir a /dashboard/rolactivo cuando el rol activo no coincide con el rol requerido (4 ms)
    ✓ la redirección debe usar la propiedad "replace" cuando rolActivo es diferente (3 ms)

PASS src/components/RoleRedirector.test.jsx
  RoleRedirector
    ✓ should not redirect on the first render (initial mount) (10 ms)
    ✓ should redirect to the dashboard of the active role when rolActivo changes after first render (5 ms)
    ✓ should redirect to the dashboard of the new role when rolActivo changes subsequent times (3 ms)
    ✓ should not redirect if rolActivo is null/undefined after initial run and does not become a role (2 ms)
    ✓ should always use { replace: true } when redirecting (5 ms)

PASS src/components/ProtectedRoute.test.jsx
  ProtectedRoute
    ✓ debe redirigir al usuario a /login si no está autenticado (43 ms)
    ✓ debe renderizar los componentes hijos si el usuario está autenticado (10 ms)
```


Metrica Total: 


```
Test Suites: 27 passed, 27 total
Tests:       196 passed, 196 total
Snapshots:   0 total
Time:        15.693 s
Ran all test suites.
```


## Errores de Testing y Soluciones Aplicadas

###Componente Header (Encabezado)

 - **Problema Inicial**: El Header mostraba opciones inconsistentes para usuarios autenticados y no autenticados. Por ejemplo, "Iniciar Sesión" seguía visible después de iniciar sesión, o "Mi Panel" aparecía para usuarios no logueados. Además, el selector de rol se mostraba siempre, incluso si el usuario solo tenía un rol, generando redundancia.

 - **Solución Clave**: Los casos de prueba TC-007 (autenticado con un solo rol) y TC-008 (autenticado con múltiples roles) obligaron a refinar la lógica de renderizado condicional. Ahora, el Header muestra dinámicamente las opciones relevantes al estado de autenticación y a la cantidad de roles del usuario, mejorando significativamente la experiencia de usuario.

Componente AvailabilityCalendar (Calendario de Disponibilidad)
 - **Problema Inicial**: Si la propiedad availability (que define los días disponibles) se pasaba como null o undefined en lugar de un arreglo vacío, el componente podía fallar o mostrar un estado inesperado.

 - **Solución Clave**: El caso de prueba TC-004 ("debe comportarse como si no hubiera disponibilidad si la prop availability es undefined o null") fue crucial. Se implementó una gestión robusta de la propiedad, asegurando que el calendario siempre renderice todos los días como "No disponibles" si la prop no es un arreglo válido, previniendo errores y garantizando un comportamiento predecible.
