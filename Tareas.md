# Tareas asignadas en jira

![Imagen 1](https://github.com/user-attachments/assets/f05b1fee-f4a8-4756-aee2-469eb53b5053)
![imagen 2](https://github.com/user-attachments/assets/695953c7-d672-4f71-ac84-73a6db32cb1b)



# Estimación por Story Points

Esta sección se presenta respectiva estimación de esfuerzo en **Story Points**, asignando valores del **1 al 7** según la complejidad, el tiempo requerido y los riesgos de cada tarea.

## Criterios de asignación

- **1–2 puntos**: Tareas muy simples, sin lógica compleja. Normalmente son visuales o correcciones pequeñas.
- **3–4 puntos**: Requieren integración básica, validaciones, formularios o lógica moderada.
- **5–6 puntos**: Implican coordinación entre frontend y backend, varios pasos de validación o alta interacción del usuario.
- **7 puntos**: Alto nivel de complejidad técnica, múltiples dependencias o trabajo intensivo en pruebas e integración.


## Backend

- **KAN-2: Crear entidad usuario** — `3`  
  Requiere definir estructura básica de datos y atributos esenciales. No implica relaciones complejas.

- **KAN-6: CRUD entidad usuario** — `4`  
  Añade controladores y lógica de negocio; más trabajo que solo modelar.

- **KAN-4: Crear entidad Servicio** — `3`  
  Entidad con atributos específicos; esfuerzo similar a la de usuario.

- **KAN-14: CRUD entidad Servicio** — `4`  
  Controladores con lógica condicional y validaciones específicas.

- **KAN-15: Crear entidad Reseña** — `2`  
  Entidad simple con pocos campos, sin relaciones críticas.

- **KAN-16: CRUD entidad Reseña** — `3`  
  Agrega lógica de validación, relaciones con usuario y servicio.

- **KAN-17: Crear entidad Cita** — `3`  
  Requiere modelar disponibilidad, horarios y estructura clara.

- **KAN-18: CRUD entidad Cita** — `4`  
  Validaciones cruzadas y coordinación con el backend del profesional.

- **KAN-31: Fix creación de usuarios con correos duplicados** — `2`  
  Ajuste puntual en el servicio de registro, bajo esfuerzo.

- **KAN-8: Pruebas manuales funcionales** — `3`  
  Requiere ejecutar múltiples flujos de prueba y documentar resultados.

- **KAN-9: Pruebas unitarias backend** — `4`  
  Cobertura de lógica y dependencias con simulaciones; esfuerzo técnico moderado.

- **KAN-19: Integración Backend con Frontend P1** — `5`  
  Coordinación de endpoints, estructuras y validaciones.

---

## Frontend

- **KAN-10: Pruebas unitarias frontend** — `4`  
  Esfuerzo moderado al configurar mocks y testear interacciones.

- **KAN-11: Actualizar bucket tras conexión backend** — `5`  
  Coordinación de estados, carga de datos y representación visual.

- **KAN-12: Pruebas funcionales manual frontend** — `3`  
  Evaluación de flujos, experiencia de usuario y correcciones.

- **KAN-20: Integración Backend con Frontend P2** — `6`  
  Integración más profunda, alto volumen de flujos y validaciones.

- **KAN-13: Aceptar términos / recordatorio cuenta** — `2`  
  Validación simple de un estado booleano y su efecto visual.

- **KAN-21: Login de usuario y profesional** — `4`  
  Lógica de autenticación, rutas diferenciadas y validaciones.

- **KAN-22: Landing Page** — `1`  
  Contenido visual estático sin lógica dinámica.

- **KAN-23: Registro de usuario y profesional** — `3`  
  Formularios con validaciones básicas según tipo de usuario.

- **KAN-24: Vista de búsqueda de servicios** — `4`  
  Filtros dinámicos, interacciones y actualización de vista.

- **KAN-25: Detalle de servicio** — `3`  
  Renderización de datos con estructura predecible.

- **KAN-26: Panel de usuario** — `4`  
  Varios elementos dinámicos y navegación contextual.

- **KAN-27: Panel de profesional** — `4`  
  Similar al anterior, pero adaptado a flujos distintos.

- **KAN-28: Vista crear servicio como profesional** — `3`  
  Formulario dinámico con validaciones; esfuerzo moderado.

- **KAN-29: Vista editar servicio como profesional** — `3`  
  Similar al crear, pero con lógica adicional de precarga.

- **KAN-30: Vista para “Dejar reseña”** — `2`  
  Formulario de entrada de texto simple; bajo esfuerzo.

