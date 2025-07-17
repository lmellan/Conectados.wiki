# Tests Unitario - Frontend 

**13-05-2025: Tras finalizar las modificaciones de la entrega 1, queda pendiente completar los ajustes correspondientes en los casos de prueba.**

Este documento describe las pruebas automatizadas realizadas con **Jest + React Testing Library** en la aplicación **Conectados**.

---

## Índice

- [Componentes](#componentes)
  - [AvailabilityCalendar](#availabilitycalendartestjsx)
  - [CategoryList](#categorylisttestjsx)
  - [ConfirmationModal](#confirmationmodaltestjsx)
  - [Footer](#footertestjsx)
  - [Header](#headertestjsx)
  - [SearchBar](#searchbartestjsx)
  - [ServiceCard](#servicecardtestjsx)
  - [TestimonialCard](#testimonialcardtestjsx)
- [Contextos](#contextos)
  - [AuthContext](#authcontexttestjsx)
- [Páginas](#páginas)
  - [CreateServicePage](#createservicepagetestjsx)
  - [EditServicePage](#editservicepagetestjsx)
  - [HomePage](#homepagetestjsx)
  - [LoginPage](#loginpagetestjsx)
  - [ProDashboard](#prodashboardtestjsx)
  - [ProProfilePage](#proprofilepagetestjsx)
  - [RegisterPage](#registerpagetestjsx)
  - [RegisterProPage](#registerpropagetestjsx)
  - [SearchPage](#searchpagetestjsx)
  - [ServiceDetailPage](#servicedetailpagetestjsx)
  - [UserDashboard](#userdashboardtestjsx)

---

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

---

### Pruebas en páginas

```
src/pages/ServiceDetailPage.test.jsx
  ServiceDetailPage
    ✓ muestra el loader al inicio (203 ms)
    ✓ renderiza correctamente los datos del servicio (576 ms)
    ✓ muestra mensaje si el servicio no existe (509 ms)
    ✓ muestra modal si el usuario no está logueado (632 ms)
    ✓ muestra errores si no se elige fecha u hora (570 ms)
    ✓ permite agendar servicio y muestra modal de éxito (577 ms)

src/pages/ProProfilePage.test.jsx
  ProProfilePage
    ✓ muestra loader inicial (708 ms)
    ✓ renderiza los datos del profesional (566 ms)
    ✓ renderiza servicios ofrecidos (612 ms)
    ✓ renderiza reseñas del profesional (580 ms)
    ✓ muestra mensaje si el profesional no existe (614 ms)
    ✓ muestra mensajes si no hay servicios ni reseñas (521 ms)

src/pages/EditServicePage.test.jsx
  EditServicePage
    ✓ redirige si el usuario no está logueado (35 ms)
    ✓ redirige si el usuario no es profesional (3 ms)
    ✓ redirige si el servicio no existe (20 ms)
    ✓ redirige si el servicio no pertenece al usuario (9 ms)
    ✓ renderiza el formulario con valores pre-cargados (89 ms)
    ✓ muestra errores si el formulario está incompleto (63 ms)
    ✓ actualiza el servicio y redirige (1135 ms)

src/pages/CreateServicePage.test.jsx
  CreateServicePage
    ✓ redirecciona si no hay usuario (37 ms)
    ✓ redirecciona si el usuario no es profesional (2 ms)
    ✓ renderiza el formulario correctamente si el usuario es profesional (52 ms)
    ✓ muestra errores si se envía el formulario vacío (84 ms)
    ✓ envía el formulario y redirige al dashboard (1148 ms)

src/pages/RegisterPage.test.jsx
  Página de Registro (RegisterPage)
    ✓ renderiza el formulario completo (120 ms)
    ✓ muestra error si las contraseñas no coinciden al intentar enviar (92 ms)
    ✓ muestra error si el email ya está registrado al intentar enviar (125 ms)
    ✓ abre el modal de términos y condiciones al hacer clic en el checkbox (42 ms)
    ✓ abre el modal de términos y condiciones al hacer clic en el enlace de texto (40 ms)
    ✓ el botón 'Aceptar' en el modal está inicialmente deshabilitado (59 ms)
    ✓ scrollear el contenido del modal habilita el botón 'Aceptar' (71 ms)
    ✓ hacer clic en 'Aceptar' en el modal cierra el modal y acepta los términos (80 ms)
    ✓ hacer clic en 'Cancelar' en el modal cierra el modal pero no acepta los términos (67 ms)
    ✓ registra correctamente y redirige al dashboard después de aceptar los términos (160 ms)
    ✓ muestra error y NO registra si los términos no están aceptados (70 ms)

src/pages/RegisterProPage.test.jsx
  RegisterProPage
    ✓ renderiza todos los campos (124 ms)
    ✓ muestra error si contraseñas no coinciden (106 ms)
    ✓ muestra error si no se selecciona disponibilidad (204 ms)
    ✓ muestra error si el email ya está registrado (216 ms)
    ✓ registra correctamente y redirige a /pro-dashboard (153 ms)

src/pages/HomePage.test.jsx
  HomePage
    ✓ renderiza el título y el texto principal (134 ms)
    ✓ renderiza el botón 'Buscar Servicios' y 'Ofrecer mis Servicios' (173 ms)
    ✓ renderiza el componente SearchBar (20 ms)
    ✓ renderiza secciones de Categorías, Destacados y Testimonios (33 ms)
    ✓ renderiza al menos un servicio destacado (33 ms)
    ✓ renderiza al menos un testimonio (25 ms)
    ✓ renderiza sección CTA para profesionales (84 ms)

src/pages/SearchPage.test.jsx
  SearchPage
    ✓ renderiza el título y barra de búsqueda (50 ms)
    ✓ muestra servicios filtrados por término de búsqueda (48 ms)
    ✓ filtra por categoría correctamente (70 ms)
    ✓ filtra por rango de precio (53 ms)
    ✓ muestra mensaje cuando no hay resultados (32 ms)
    ✓ restablece los filtros al hacer clic en 'Limpiar filtros' (86 ms)

src/pages/ProDashboard.test.jsx
  ProDashboard
    ✓ redirige a /login si no hay usuario (49 ms)
    ✓ redirige a /user-dashboard si no es profesional (2 ms)
    ✓ muestra servicios del profesional (27 ms)
    ✓ cambia a pestaña de citas programadas y muestra la cita (47 ms)
    ✓ muestra modal de confirmación al eliminar un servicio (16 ms)
    ✓ elimina un servicio al confirmar desde el modal (22 ms)

src/pages/LoginPage.test.jsx
  LoginPage
    ✓ renderiza el formulario y enlaces (141 ms)
    ✓ muestra error si las credenciales son incorrectas (36 ms)
    ✓ redirige a /pro-dashboard si el usuario es profesional (36 ms)
    ✓ redirige a /user-dashboard si el usuario es normal (20 ms)
```

### Pruebas en Contextos:

```
src/context/AuthContext.test.jsx
  AuthContext
    ✓ carga usuario desde localStorage si existe (18 ms)
    ✓ login guarda usuario en estado y localStorage (25 ms)
    ✓ register guarda usuario en estado y localStorage (20 ms)
    ✓ logout limpia usuario del estado y localStorage (29 ms)
```

### Pruebas en Componentes:

```
src/components/CategoryList.test.jsx
  CategoryList
    ✓ renderiza todas las categorías (38 ms)
    ✓ cada categoría tiene un enlace correcto (213 ms)

src/components/ConfirmationModal.test.jsx
  ConfirmationModal
    ✓ renderiza el título y el mensaje (24 ms)
    ✓ muestra botones con los textos personalizados (6 ms)
    ✓ llama a onConfirm al hacer clic en Confirmar (34 ms)
    ✓ llama a onCancel al hacer clic en Cancelar (32 ms)
    ✓ no renderiza el botón Cancelar si showCancel es false (4 ms)
    ✓ botón Confirmar tiene clase destructiva si isDestructive es true (5 ms)
    ✓ botón Confirmar tiene clase segura si isDestructive es false (4 ms)

src/components/Footer.test.jsx
  Footer
    ✓ renderiza el nombre del sitio y descripción (42 ms)
    ✓ renderiza los títulos de secciones (11 ms)
    ✓ renderiza todos los enlaces de navegación (80 ms)
    ✓ renderiza la información de contacto (10 ms)
    ✓ renderiza el año actual en el copyright (8 ms)

src/components/Header.test.jsx
  Header
    ✓ muestra enlaces de login y registro si no hay usuario (35 ms)
    ✓ muestra 'Mi Panel' y 'Cerrar Sesión' si el usuario está logueado (7 ms)
    ✓ dirige a /pro-dashboard si el usuario es profesional (8 ms)
    ✓ al hacer clic en Cerrar Sesión se ejecuta logout y redirige (7 ms)
    ✓ abre y cierra el menú móvil al hacer clic en el botón (37 ms)

src/components/SearchBar.test.jsx
  SearchBar
    ✓ renderiza el título, categoría y nombre del proveedor (53 ms)
    ✓ actualiza el valor del input cuando se escribe (7 ms)
    ✓ navega a la ruta de búsqueda al enviar el formulario (6 ms)
    ✓ aplica la clase adicional pasada por props (3 ms)

src/components/AvailabilityCalendar.test.jsx
  AvailabilityCalendar
    ✓ renderiza el título correctamente (25 ms)
    ✓ renderiza todos los días de la semana (10 ms)
    ✓ marca correctamente los días disponibles como 'Sí' (9 ms)
    ✓ marca correctamente los días no disponibles como 'No' (8 ms)
    ✓ muestra la nota de horario habitual (10 ms)

src/components/TestimonialCard.test.jsx
  TestimonialCard
    ✓ muestra nombre del usuario y testimonio (17 ms)
    ✓ muestra imagen del usuario o imagen por defecto (8 ms)
    ✓ usa imagen por defecto si no hay imagen del usuario (6 ms)
    ✓ muestra exactamente 5 estrellas (svg) (8 ms)
    ✓ colorea correctamente las estrellas según el rating (7 ms)

src/components/ServiceCard.test.jsx
  ServiceCard
    ✓ renderiza el título, categoría y nombre del proveedor (22 ms)
    ✓ muestra la descripción y precio correctamente (8 ms)
    ✓ el botón 'Ver detalles' lleva al enlace correcto (18 ms)
    ✓ usa imágenes proporcionadas si están disponibles (4 ms)
    ✓ usa imágenes por defecto si no hay imágenes disponibles (9 ms)
```

### Total de Pruebas Unitarias en Frontend

```
Test Suites: 20 passed, 20 total
Tests:       106 passed, 106 total
Snapshots:   0 total
Time:        11.86 s
Ran all test suites.
```



## Errores de Testing y Soluciones Aplicadas

### Página: `HomePage.test.jsx`

#### ⚠️ Problemas Detectados

1. **Advertencia de `act` obsoleto**  
   - **Mensaje:** `ReactDOMTestUtils.act is deprecated...`
   - **Causa:** `@testing-library/react` internamente usa `react-dom/test-utils` si no se provee `React.act` correctamente.
   - **Solución:** Aceptar la advertencia por ahora, o actualizar manualmente los tests usando `import { act } from 'react'` si fuese necesario. No bloquea ejecución.

2. **Error en `renderiza al menos un servicio destacado`**  
   - **Mensaje:** `Unable to find an element with the text: Electricista certificado`
   - **Causa:** No existe un servicio con ese título en `mockData`.
   - **Solución aplicada:**
     ```js
     expect(screen.getByText("Instalación eléctrica completa")).toBeInTheDocument();
     ```

3. **Error en `renderiza al menos un testimonio`**
   - **Mensaje:** `Unable to find an element with the text: Laura`
   - **Causa:** Ningún testimonio tiene ese nombre.
   - **Solución aplicada:**
     ```js
     expect(screen.getByText("Sofía López")).toBeInTheDocument();
     expect(screen.getByText(/excelente servicio/i)).toBeInTheDocument();
     ```

---

### Página: `Header.test.jsx`

#### ⚠️ Problemas Detectados

1. **Error por múltiples elementos con texto 'Iniciar Sesión'**
   - **Mensaje:** `Found multiple elements with the text: Iniciar Sesión`
   - **Causa:** El texto aparece dos veces (versión móvil y escritorio).
   - **Solución aplicada:**
     ```js
     const loginLinks = screen.getAllByText("Iniciar Sesión");
     expect(loginLinks.length).toBeGreaterThan(0);
     ```
     o bien buscar por `href` o `data-testid`.

---

### Página: `EditServicePage.test.jsx`

#### ❌ Error de rol "form" no encontrado

- **Mensaje:** `Unable to find an accessible element with the role "form"`
- **Causa:** HTML `<form>` no tiene automáticamente el rol "form" para ARIA, por lo tanto `getByRole("form")` no lo encuentra.
- **Solución aplicada:**
  - Se agregó `aria-label` al `<form>` en `EditServicePage.jsx`:
    ```jsx
    <form aria-label="Formulario de edición de servicio" className="p-6 space-y-6">
    ```
  - Y el test fue actualizado a:
    ```js
    fireEvent.submit(screen.getByLabelText("Formulario de edición de servicio"));
    ```

---

### Página: `ServiceCard.test.jsx`

#### ⚠️ Problemas Detectados

1. **Advertencia por uso de `act` obsoleto**  
   - **Mensaje:** `ReactDOMTestUtils.act is deprecated...`
   - **Solución aplicada:** ignorada por ahora ya que no bloquea ejecución.

2. **Error: `act is not defined`**
   - **Causa:** Se intentó usar `act(...)` sin importarlo desde `react`.
   - **Solución aplicada:**
     ```js
     import { act } from 'react';
     ```
     o envolver correctamente las llamadas asincrónicas en `await act(async () => { ... })` si es necesario.


