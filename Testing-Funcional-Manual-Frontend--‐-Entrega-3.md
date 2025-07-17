# Set de Pruebas Funcional Manual
**Aplicación:** Conectados App
**Módulo:** Frontend - Componentes UI
**Versión:** 1.0
**Fecha:** 10/05/2025
**Objetivo:** Verificar que los componentes de la interfaz de usuario de la aplicación **Conectados App** funcionen correctamente según lo esperado desde la perspectiva del usuario final, validando su comportamiento, interacción y contenido visual básico en distintos contextos (desktop y móvil).
**Componentes cubiertos:**
- Header
- Footer
- SearchBar
- Login
- Formulario general
- Botones
- ServiceCard
- CategoryList
- AvailabilityCalendar
- ConfirmationModal
- TestimonialCard
- **Citas Programadas (Buscador/Prestador)**
- **Cambiar Rol**


## Matriz de Casos de Prueba

| ID | Componente | Caso de prueba | Pasos | Resultado Esperado | Estado |
|----|------------|----------------|-------|---------------------|--------|
| TC-001 | Header | Mostrar menú móvil | 1. Cargar página<br>2. Reducir a vista móvil<br>3. Click en botón de menú | Se muestran enlaces “Servicios”, “Iniciar Sesión”, etc. | ✅ |
| TC-002 | Header | Enlace "Servicios" visible y sin duplicados en desktop | 1. Cargar página en modo desktop<br>2. Verificar existencia de enlace "Servicios" | Solo un enlace "Servicios" visible en modo desktop | ✅ |
| TC-003 | Footer | Footer visible con contenido legal o enlaces | 1. Ir al final de la página<br>2. Verificar texto o enlaces del footer | Footer renderizado correctamente | ✅ |
| TC-004 | SearchBar | Input visible y permite escribir | 1. Buscar “electricista”<br>2. Click en buscar | Input acepta texto, inicia búsqueda o imprime query | ✅ |
| TC-005 | Login | Renderizar campos de usuario y contraseña | 1. Ir a /login<br>2. Verificar inputs y botón | Inputs visibles, botón visible | ✅ |
| TC-006 | Login | Autenticación con campos vacíos | 1. Click en Login sin rellenar | Muestra error de validación | ✅ |
| TC-007 | Login | Autenticación válida | 1. Ingresar datos válidos<br>2. Click en Login | Redirige al dashboard | ✅ |
| TC-008 | Formulario | Validación de campos requeridos | 1. Enviar formulario vacío | No envía y muestra errores | ✅ |
| TC-009 | Botón | Ejecuta onClick correctamente | 1. Renderizar botón<br>2. Click en él | Se ejecuta la función | ✅ |
| TC-010 | ServiceCard | Muestra datos del servicio | 1. Renderizar tarjeta<br>2. Verificar datos | Información visible | ✅ |
| TC-011 | CategoryList | Renderiza categorías dinámicas | 1. Renderizar<br>2. Verificar ítems | Categorías visibles | ✅ |
| TC-012 | AvailabilityCalendar | Muestra fechas disponibles | 1. Abrir calendario<br>2. Navegar entre fechas | Fechas bien renderizadas | ✅ |
| TC-013 | ConfirmationModal | Se abre y ejecuta acción | 1. Abrir modal<br>2. Click en Aceptar | Ejecuta confirmación y se cierra | ✅ |
| TC-014 | TestimonialCard | Renderiza contenido del testimonial | 1. Renderizar tarjeta | Nombre y texto visibles | ✅ |
| TC-015 | Citas Programadas (Buscador) | Contactar Prestador vía WhatsApp (RFN-10) | 1. Iniciar sesión como Buscador.<br>2. Ir a "Citas Programadas".<br>3. Hacer clic en el botón de contacto de una cita agendada con un prestador que tiene número de teléfono registrado. | Se abre una nueva ventana o pestaña con el enlace a WhatsApp con el número del prestador precargado. | ✅ |
| TC-016 | Citas Programadas (Buscador) | Mensaje si Prestador no tiene número (RFN-10) | 1. Iniciar sesión como Buscador.<br>2. Ir a "Citas Programadas".<br>3. Hacer clic en el botón de contacto de una cita agendada con un prestador que NO tiene número de teléfono registrado. | El sistema muestra un mensaje indicando que el prestador no tiene su número registrado. | ✅ |
| TC-017 | Citas Programadas (Prestador) | Contactar Buscador vía WhatsApp (RFN-10) | 1. Iniciar sesión como Prestador.<br>2. Ir a "Citas Programadas".<br>3. Hacer clic en el botón de contacto de una cita agendada con un buscador que tiene número de teléfono registrado. | Se abre una nueva ventana o pestaña con el enlace a WhatsApp con el número del buscador precargado. | ✅ |
| TC-018 | Citas Programadas (Prestador) | Mensaje si Buscador no tiene número (RFN-10) | 1. Iniciar sesión como Prestador.<br>2. Ir a "Citas Programadas".<br>3. Hacer clic en el botón de contacto de una cita agendada con un buscador que NO tiene número de teléfono registrado. | El sistema muestra un mensaje indicando que el buscador no tiene su número registrado. | ✅ |
| TC-019 | Cambiar Rol (Buscador) | Cambiar a rol Prestador (RFN-14) | 1. Iniciar sesión como Buscador.<br>2. Acceder a la opción "Cambiar rol".<br>3. Seleccionar "Prestador". | El sistema redirige al formulario para completar el perfil profesional del prestador, manteniendo la información y el historial del usuario. | ✅ |
| TC-020 | Cambiar Rol (Prestador) | Cambiar a rol Buscador (RFN-14) | 1. Iniciar sesión como Prestador.<br>2. Acceder a la opción "Cambiar rol".<br>3. Seleccionar "Buscador". | El sistema activa el rol de Buscador y redirige al flujo de búsqueda y agendamiento, manteniendo la información y el historial del usuario. | ✅ |


## Reglas generales y Consideraciones
- Navegadores: Chrome, Firefox.
- Resoluciones: Desktop (≥1024px), Mobile (≤768px).
- Datos de prueba generados manualmente.
- No incluye pruebas de seguridad, accesibilidad ni rendimiento.
- Se asume autenticación funcional en backend.
- Tests ejecutados manualmente, no automatizados.


## 1. Estrategia de Automatización

La estrategia consiste en traducir cada caso de prueba manual en un script automatizado utilizando un framework de pruebas End-to-End (E2E). Este enfoque nos permite simular las acciones de un usuario real en un navegador, validando los resultados de forma programática. Dado el tiempo, se va a plantear esta estrategia de automatización como futuro trabajo a realizar.

1.  **Elegir un Framework de Pruebas:** Seleccionar una herramienta moderna que controle el navegador y permita escribir aserciones sobre el estado de la UI.
2.  **Configurar el Entorno:** Instalar y configurar el framework dentro del proyecto.
3.  **Escribir los Scripts de Prueba:** Convertir cada caso de la matriz de pruebas en un script ejecutable.
4.  **Integrar en el Flujo de Trabajo (CI/CD):** Ejecutar las pruebas automáticamente con cada cambio en el código para detectar regresiones de forma temprana.

## 2. Herramientas Recomendadas

Para una aplicación web moderna, se va a elegir Cypress, dado que es conocido por su facilidad de uso y velocidad, por lo que es ideal para empezar; Su sintaxis es muy intuitiva y se lee casi como las pruebas manuales. Es perfecto para probar componentes de UI y flujos de usuario como el login o la búsqueda.

A continuación, se muestra cómo se traducen los casos de prueba manuales a scripts de Cypress. Estos archivos se alojarían en la carpeta `cypress/e2e/` del proyecto.

### TC-001 y TC-002: Pruebas de Header y Viewport

Este script valida el comportamiento responsivo del Header.

`cypress/e2e/header.cy.js`
```javascript
describe('Pruebas del Header', () => {

  beforeEach(() => {
    // 1. Cargar página (se ejecuta antes de cada prueba)
    cy.visit('/'); // Visita la página principal de la app
  });

  context('Vista Móvil', () => {
    // TC-001: Mostrar menú móvil
    it('TC-001: debe mostrar el menú de navegación al hacer clic en el botón de hamburguesa', () => {
      // 2. Reducir a vista móvil
      cy.viewport('iphone-6');

      // 3. Click en botón de menú
      cy.get('.menu-hamburguesa-btn').click();

      // Resultado Esperado: Se muestran enlaces
      cy.get('.nav-mobile a').contains('Servicios').should('be.visible');
      cy.get('.nav-mobile a').contains('Iniciar Sesión').should('be.visible');
    });
  });

  context('Vista Desktop', () => {
    // TC-002: Enlace "Servicios" visible y sin duplicados
    it('TC-002: debe mostrar un único enlace "Servicios" en el header', () => {
      cy.viewport(1280, 720); // Forzar resolución de desktop

      // Resultado Esperado: Verificar existencia y unicidad del enlace
      cy.get('.header-nav a:contains("Servicios")').should('have.length', 1).and('be.visible');
    });
  });
});

Claro, aquí tienes todo el contenido en un único bloque de texto, completamente formateado en Markdown. Puedes copiar y pegar todo el bloque directamente en un archivo `.md`.

````markdown
# Automatización del Set de Pruebas Funcional para Conectados App

Este documento describe la estrategia y el proceso para automatizar el set de pruebas funcional del frontend de la aplicación **Conectados App**.


## 1. Estrategia de Automatización

La estrategia consiste en traducir cada caso de prueba manual en un script automatizado utilizando un framework de pruebas End-to-End (E2E). Este enfoque nos permite simular las acciones de un usuario real en un navegador, validando los resultados de forma programática.

1.  **Elegir un Framework de Pruebas:** Seleccionar una herramienta moderna que controle el navegador y permita escribir aserciones sobre el estado de la UI.
2.  **Configurar el Entorno:** Instalar y configurar el framework dentro del proyecto.
3.  **Escribir los Scripts de Prueba:** Convertir cada caso de la matriz de pruebas en un script ejecutable.
4.  **Integrar en el Flujo de Trabajo (CI/CD):** Ejecutar las pruebas automáticamente con cada cambio en el código para detectar regresiones de forma temprana.


## 2. Herramientas Recomendadas

Para una aplicación web moderna, las siguientes herramientas son las más adecuadas:

| Herramienta | Descripción | ¿Por qué elegirla? |
| :--- | :--- | :--- |
| **Cypress** | Un framework de pruebas E2E todo en uno, basado en JavaScript/TypeScript. Es conocido por su facilidad de uso y velocidad. | **Ideal para empezar.** Su sintaxis es muy intuitiva y se lee casi como las pruebas manuales. Es perfecto para probar componentes de UI y flujos de usuario como el login o la búsqueda. |
| **Playwright** | Una alternativa muy potente de Microsoft que permite controlar Chrome, Firefox y WebKit con una sola API. | Ofrece un rendimiento excepcional, gran capacidad para pruebas en paralelo y herramientas avanzadas como la generación de código. Excelente si se necesita máxima cobertura de navegadores. |

## 3. Traducción de Casos de Prueba a Código (Ejemplos con Cypress)

> **Recomendación:** Se utilizará **Cypress** para los ejemplos por su excelente experiencia de desarrollo y su curva de aprendizaje suave.

A continuación, se muestra cómo se traducen los casos de prueba manuales a scripts de Cypress. Estos archivos se alojarían en la carpeta `cypress/e2e/` del proyecto.

### TC-001 y TC-002: Pruebas de Header y Viewport

Este script valida el comportamiento responsivo del Header.

`cypress/e2e/header.cy.js`
```javascript
describe('Pruebas del Header', () => {

  beforeEach(() => {
    // 1. Cargar página (se ejecuta antes de cada prueba)
    cy.visit('/'); // Visita la página principal de la app
  });

  context('Vista Móvil', () => {
    // TC-001: Mostrar menú móvil
    it('TC-001: debe mostrar el menú de navegación al hacer clic en el botón de hamburguesa', () => {
      // 2. Reducir a vista móvil
      cy.viewport('iphone-6');

      // 3. Click en botón de menú
      cy.get('.menu-hamburguesa-btn').click();

      // Resultado Esperado: Se muestran enlaces
      cy.get('.nav-mobile a').contains('Servicios').should('be.visible');
      cy.get('.nav-mobile a').contains('Iniciar Sesión').should('be.visible');
    });
  });

  context('Vista Desktop', () => {
    // TC-002: Enlace "Servicios" visible y sin duplicados
    it('TC-002: debe mostrar un único enlace "Servicios" en el header', () => {
      cy.viewport(1280, 720); // Forzar resolución de desktop

      // Resultado Esperado: Verificar existencia y unicidad del enlace
      cy.get('.header-nav a:contains("Servicios")').should('have.length', 1).and('be.visible');
    });
  });
});
````

### TC-006 y TC-007: Pruebas de Login

Este script cubre el flujo de autenticación, incluyendo casos de error y de éxito.

`cypress/e2e/login.cy.js`

```javascript
describe('Pruebas del Módulo de Login', () => {

  beforeEach(() => {
    // 1. Ir a /login
    cy.visit('/login');
  });

  // TC-006: Autenticación con campos vacíos
  it('TC-006: debe mostrar un mensaje de error si los campos están vacíos', () => {
    // 1. Click en Login sin rellenar
    cy.get('button[type="submit"]').click();

    // Resultado Esperado: Muestra error de validación
    cy.get('.error-message').should('be.visible').and('contain', 'Los campos son obligatorios');
  });

  // TC-007: Autenticación válida
  it('TC-007: debe redirigir al dashboard con credenciales válidas', () => {
    // 1. Ingresar datos válidos (usar variables de entorno para datos sensibles en un proyecto real)
    cy.get('input[name="email"]').type('usuario_valido@test.com');
    cy.get('input[name="password"]').type('contraseña_segura_123');

    // 2. Click en Login
    cy.get('button[type="submit"]').click();

    // Resultado Esperado: Redirige al dashboard
    cy.url().should('include', '/dashboard');
    cy.contains('Bienvenido').should('be.visible');
  });
});
```

### TC-010: Prueba de Componente (ServiceCard)

Este script verifica que un componente renderice correctamente la información que recibe.

`cypress/e2e/service-card.cy.js`

```javascript
describe('Pruebas del Componente ServiceCard', () => {

  it('TC-010: ServiceCard debe mostrar los datos del servicio correctamente', () => {
    // 1. Renderizar la tarjeta (asumiendo que está en la página principal)
    cy.visit('/');

    // 2. Verificar datos en la primera tarjeta de servicio
    cy.get('.service-card').first().within(() => {
      // 'within' limita la búsqueda de selectores a este componente
      cy.get('.service-title').should('not.be.empty');
      cy.get('.service-provider-name').should('be.visible');
      cy.get('.service-price').should('contain', '$');
    });
  });
});
```


## 4\. Integración Continua (CI/CD)

Integrar la ejecución de las pruebas en el pipeline de CI/CD (ej. GitHub Actions, Jenkins, GitLab CI).

**Beneficios:**

  - Ejecución automática en cada `push` o `pull request`.
  - Detección temprana de errores.
  - Generación de reportes y videos de las fallas para una depuración más rápida.


