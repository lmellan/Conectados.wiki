# Tareas asignadas en jira

![image](https://github.com/user-attachments/assets/82a53990-9a97-4782-a36c-82613fbc3203)


## Estimación por Story Points – Nuevas Tareas (KAN-35 a KAN-57)

### Criterios de asignación
- **1–2 puntos**: Visuales o de bajo esfuerzo técnico.
- **3–4 puntos**: Lógica moderada, validaciones, formularios, integración básica.
- **5–6 puntos**: Lógica más compleja, validaciones cruzadas, conexión frontend-backend.
- **7 puntos**: Alta complejidad técnica, múltiples dependencias, testing avanzado o automatización CI/CD.



## Backend

- **KAN-35**: Crear entidad Rol — **2**  
  Estructura simple de enumeración o tabla asociada; bajo esfuerzo.

- **KAN-36**: Actualizar entidad Usuario para múltiples roles — **6**  
  Requiere refactor del modelo y relaciones con validaciones simples.

- **KAN-37**: Autenticación y autorización múltiple según rol — **6**  
  Implica cambios en seguridad, controladores, y lógica condicional.

- **KAN-38**: Endpoint para elegir rol activo — **4**  
  Requiere nueva lógica en el backend para validar roles activos.

- **KAN-39**: Crear entidad Zona o Localización — **2**  
  Tabla de referencia simple, con pocos atributos.

- **KAN-40**: Asociar zona a servicios — **3**  
  Relaciones entre tablas y ajustes en lógica de creación/edición.

- **KAN-41**: Implementar sistema de reservas (citas) — **7**  
  Lógica cruzada entre usuarios, servicios, horarios y validaciones.

- **KAN-42**: Validación de disponibilidad horaria — **5**  
  Implica lógica de comparación de fechas, estructuras anidadas.

- **KAN-43**: Notificaciones de nueva reserva — **3**  
  Envío de mensajes por evento, bajo acoplamiento.

- **KAN-44**: Endpoints para filtrar servicios por zona y categoría — **4**  
  Búsqueda dinámica con múltiples parámetros.


## Frontend

- **KAN-45**: Crear página de selección de rol activo — **3**  
  Página simple, pero debe integrarse con contexto y navegación.

- **KAN-46**: Redirigir según rol activo tras login — **4**  
  Lógica condicional de enrutamiento, validación de sesión.

- **KAN-47**: Mostrar servicios según rol y zona — **4**  
  Filtros dinámicos y renderizado condicional por tipo de usuario.

- **KAN-48**: Crear Servicio (formulario con zona, categoría, disponibilidad) — **5**  
  Lógica moderada con validaciones y manejo de múltiples campos.

- **KAN-49**: Eliminar Servicio — **2**  
  Acción simple con confirmación y feedback visual.

- **KAN-50**: Agendar servicio como buscador — **6**  
  Lógica cruzada, selector de fechas, validaciones y llamadas API.

- **KAN-51**: Vista UserDashboard con citas por estado — **5**  
  Agrupamiento por estado, tabs, renderizado condicional.

- **KAN-52**: Vista ProDashboard con servicios propios — **4**  
  Menor complejidad que UserDashboard, pero requiere estado y filtrado.

- **KAN-53**: Agregar más profesiones al registro — **2**  
  Expansión de listas y validaciones simples.

- **KAN-54**: Diseño de vista pública de servicio — **3**  
  Muestra de datos preexistentes; esfuerzo moderado.

- **KAN-55**: Agregar campo teléfono en registro y editar perfil — **3**  
  Validación y persistencia básica, bajo impacto en lógica general.

- **KAN-56**: Mostrar historial de reservas como buscador — **4**  
  Renderizado dinámico, paginación opcional y formato legible.

- **KAN-57**: Mostrar historial de servicios como prestador — **4**  
  Similar al anterior, adaptado al otro tipo de usuario.
