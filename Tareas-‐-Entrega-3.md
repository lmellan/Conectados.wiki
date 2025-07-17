# Tareas asignadas en jira


![image](https://github.com/user-attachments/assets/4d5955a0-7b92-41a7-8534-7d08d9f5c7f7)
![image](https://github.com/user-attachments/assets/36959fb2-f490-40c8-8d43-4e8ed230e597)
![image](https://github.com/user-attachments/assets/df9297e3-7cef-464c-aa50-96cf0ef1b825)
![image](https://github.com/user-attachments/assets/345b38e5-1605-477b-bc0d-b8b98bfa5612)
![image](https://github.com/user-attachments/assets/aa7b2fcf-59de-4a96-96f0-cef0efdf0be9)
![image](https://github.com/user-attachments/assets/c0862b51-0f0c-4e91-a51d-3139dac8828a)
![image](https://github.com/user-attachments/assets/68185f77-ef08-40cb-a382-af841b0250f7)
![image](https://github.com/user-attachments/assets/06b883bd-58a7-40b8-9331-959a661cbca0)

## Estimación por Story Points – Nuevas Tareas

### Criterios de asignación
- **1–2 puntos**: Visuales o de bajo esfuerzo técnico.
- **3–4 puntos**: Lógica moderada, validaciones, formularios, integración básica.
- **5–6 puntos**: Lógica más compleja, validaciones cruzadas, conexión frontend-backend.
- **7 puntos**: Alta complejidad técnica, múltiples dependencias, testing avanzado o automatización CI/CD.

## frontend

### KAN-45: Mostrar estrellas en reseñas  
**Calificación:** 2 puntos  
**Justificación:** Creación de componente visual reutilizable y su integración.

### KAN-40: Arreglar vista de inicio para mostrar servicios y reseñas  
**Calificación:** 2 puntos  
**Justificación:** Uso y adaptación de datos *mock* en componentes visuales de la página de inicio.

### KAN-48: Manejar los mensajes de error desde el frontend para cuando se intente agendar una cita en un horario y fecha no disponible  
**Calificación:** 4 puntos  
**Justificación:** Manejo de errores específicos del backend en frontend; lógica moderada y conexión básica con la API.


### KAN-47: Hacer funcional el “Ordenar por” en búsqueda  
**Calificación:** 3 puntos  
**Justificación:** Implementación de lógica de ordenación en frontend; manejo de estado e interacción con UI.


### KAN-39: Hacer funcional el botón “Reprogramar” en citas  
**Calificación:** 5 puntos  
**Justificación:** Creación de modal interactivo, manejo de estado complejo, validaciones y conexión directa con el backend (PUT).

### KAN-35: Diseñar y desarrollar el acceso al perfil del prestador  
**Calificación:** 7 puntos  
**Justificación:** Creación de página compleja con agregación de múltiples fuentes de datos y funcionalidades de edición (RFN-12).

### KAN-58: Configurar Selenium  
**Calificación:** 4 puntos  
**Justificación:** Configuración inicial de Selenium para pruebas automáticas, requiere conocimiento técnico de herramientas de testing automatizado.


### KAN-59: Crear pruebas con Selenium  
**Calificación:** 5 puntos  
**Justificación:** Implementación de pruebas automáticas, requiere scripting de interacciones con UI, validaciones y cobertura.


## backend

### KAN-60: Implementar RFN-09 – Notificaciones automáticas por eventos  
**Calificación:** 6 puntos  
**Justificación:** Programación de lógica reactiva para eventos del sistema; requiere conexión con backend y middleware de notificaciones.


### KAN-61: Implementar RFN-08 – Acceso al perfil del prestador  
**Calificación:** 5 puntos  
**Justificación:** Desarrollo de endpoint seguro con lógica condicional de acceso por rol y carga de datos personalizada.

### KAN-62: Implementar RFN-12 – Edición de perfil personal del usuario  
**Calificación:** 5 puntos  
**Justificación:** Permite editar datos persistentes del usuario; requiere validaciones, control de permisos y actualizaciones en base de datos.


### KAN-63: Implementar RFN-13 – Panel de administración del sistema  
**Calificación:** 6 puntos  
**Justificación:** Desarrollo de vista restringida para administración, manejo de roles, carga de datos y permisos especiales.


### KAN-64: Implementar RFN-14 – Cambio de rol posterior al registro  
**Calificación:** 5 puntos  
**Justificación:** Cambio de estado del usuario con efecto en navegación y permisos; requiere actualización dinámica del contexto del usuario.

## tareas adicionales

### KAN-65: Crear presentación Entrega 3  
**Calificación:** 2 puntos  
**Justificación:** Requiere síntesis de avances técnicos y visuales para exposición final; involucra documentación y diseño de presentación.

### KAN-66: Registro de usuario   
**Calificación:** 3 puntos  
**Justificación:** Desarrollo de flujo inicial con validaciones y persistencia básica; lógica simple pero crítica.

### KAN-67: Iniciar sesión usuario   
**Calificación:** 3 puntos  
**Justificación:** Flujo de autenticación y manejo de sesión; requiere integración con backend y control de errores.


### KAN-68: Visualización de dashboard de usuario  
**Calificación:** 4 puntos  
**Justificación:** Renderización de vista dinámica con datos asociados al usuario; manejo de estado y condiciones visuales.


### KAN-69: Creación de perfil profesional  
**Calificación:** 4 puntos  
**Justificación:** Formulario con múltiples campos, validaciones específicas y almacenamiento; requiere conexión con API.


### KAN-70: Creación de servicio  
**Calificación:** 5 puntos  
**Justificación:** Componente complejo con dependencias de categoría, zona, disponibilidad y validaciones cruzadas.



### KAN-71: Cambio de rol  
**Calificación:** 4 puntos  
**Justificación:** Selección y modificación del contexto activo del usuario, con actualización de vista y navegación.


### KAN-72: Buscar un servicio  
**Calificación:** 3 puntos  
**Justificación:** Implementación de búsqueda con filtrado y renderizado dinámico de resultados.

### KAN-73: Agendar un servicio  
**Calificación:** 5 puntos  
**Justificación:** Formulario con validaciones de disponibilidad, horarios y conexión PUT con backend.


### KAN-74: Creación de video de avance entrega 3  
**Calificación:** 2 puntos  
**Justificación:** Elaboración de material audiovisual que resume el trabajo; requiere edición y narrativa clara.


### KAN-75: Documentación Wiki Avance Entrega 3  
**Calificación:** 2 puntos  
**Justificación:** Escritura técnica sobre el progreso y decisiones del proyecto; bajo esfuerzo técnico pero importante.

### KAN-76: Diseñar pruebas necesarias para los requerimientos no implementados  
**Calificación:** 4 puntos  
**Justificación:** Análisis de requisitos, redacción de casos de prueba y validaciones esperadas; lógica moderada.


### KAN-77: Modificación Jenkins para incorporar pruebas con Selenium  
**Calificación:** 6 puntos  
**Justificación:** Integración de pruebas automáticas en CI/CD; requiere dominio de Jenkins y scripts de ejecución automatizada.
