Para ejecutar las pruebas unitarias en el backend ejecute:
```bash
cd backend-conectados
mvn test
```
Los tests unitarios para el backend se separaron por entidad en el backend. Actualmente se cuenta con un usuario (de tipo BUSCADOR o PRESTADOR) que puede contratar u ofrecer sus servicios (actividad que ofrece) mediante un acuerdo de horarios en una cita (que relaciona al BUSCADOR con el PRESTADOR y una instancia de tiempo) y luego del servicio puede emplear una reseña (es una reseña por cita agendada, si el BUSCADOR posteriormente tiene otra cita con un mismo PRESTADOR, este puede dejar otra reseña asociada a esa cita)
Con esto, se testean los métodos de:
* CitaServicesImpl
* ResenaServicesImpl
* ServicioServicesImpl
* UsuarioServicesImpl

**Frameworks usados**
* JUnit 5 para testing.
* Mockito para crear mocks en testing.

**Cobertura esperada**
Asegurar que los servicios manejen correctamente la lógica de negocio, validaciones, actualizaciones y excepciones.

Asignando una prueba de éxito en cada caso y de fallo (donde el sistema controladamente debiese enviar una excepción).

**Para CitaServicesImpl:**
| Nombre de test | Qué valida |
|----------|----------|
| crearCita_atributosOK_deberiaCrearCita()  | Se crea la cita con idPrestador y idBuscador y fecha válidas.  | 
| crearCita_atributosConflicto_deberiaLanzarExcepcion() | Crear una cita con categoría errónea debiese pasar a excepción y mensaje.| 
| obtenerCitaPorId_llamado_deberiaRetornarCitaExistente()   | Buscar una cita por id exitosa. |
| obtenerCitaPorId_noExiste_deberiaRetornarNull() | Buscar una cita por id inexistente. |
| actualizarCita_atributosValidos_deberiaActualizarCampos()   | Actualizar una cita con id existente la actualiza correctamente. |
| obtenerCitas_porBuscador_deberiaListarCitas() | Buscar las citas por id de usuario buscador. |
|obtenerCitas_porPrestador_deberiaListarCitas() | Buscar las citas por id de usuario prestador.|
| actualizarEstadosDeCitas_pasoFecha_deberiaActualizarPendientesACompletadas()| Citas pasadas deben ser marcadas como completadas.|


**Para ResenaServicesImpl**
| Nombre del Test | Qué valida |
|--------|----------------|
|crearResena_validInputs_deberiaCrearResena | Crea una reseña correctamente con datos válidos. |
| crearResena_entidadRelacionadaNoEncontrada_deberiaLanzarExcepcion | Lanza excepción si falta una entidad relacionada (servicio o usuario). |
| crearResena_repetidaParaCita_deberiaLanzarExcepcion | Lanza excepción si ya existe una reseña para la misma cita. |
| obtenerResenaPorId_existente_deberiaRetornarResena | Obtiene una reseña existente por su ID. |
| obtenerResenaPorId_inexistente_deberiaRetornarNull | Retorna `null` si la reseña no existe. |
| obtenerTodasLasResenas_peticion_deberiaListarResenas | Lista todas las reseñas. |
| obtenerResenasPorServicio_peticion_deberiaListarResenas | Lista reseñas asociadas a un servicio específico. |
| actualizarResena_existente_deberiaActualizarCampos | Actualiza los campos de una reseña existente. |
| eliminarResena_peticion_deberiaEliminarResena | Elimina una reseña existente por ID.|

**Para ResenaServicesImpl**
| Nombre de test | Qué valida |
|----------|----------|
| crearServicio_validAtributos_deberiaGuardarServicio() | Crear un servicio exitosamente con atributos válidos y prestador asociado. |
| crearServicio_categoriaNoValida_deberiaLanzarExcepcion() | Lanza excepción si la categoría ingresada no es válida. |
| obtenerServicioPorId_validAtributos_deberiaRetornarServicioExistente() | Obtiene un servicio existente por su ID correctamente. |
| obtenerServicioPorId_invalidId_deberiaRetornarNull() | Retorna null si el servicio buscado por ID no existe. |
| obtenerTodosLosServicios_peticion_deberiaListarServicios() | Lista todos los servicios registrados en el sistema. |
| obtenerServiciosPorCategoria_categoriaValida_deberiaListarServicios() | Lista los servicios filtrados por una categoría válida. |
| actualizarServicio_peticion_deberiaActualizarCampos() | Actualiza correctamente los campos de un servicio existente. |
| obtenerServiciosPorPrestadorId_valido_deberiaListarServicios() | Lista los servicios ofrecidos por un prestador dado su ID. |
| eliminarServicio_valido_deberiaEliminarServicio() | Elimina correctamente un servicio dado su ID. |


**Para UsuarioServicesImpl**
| Nombre de test | Qué valida |
|----------|----------|
| registrarUsuario_nuevoCorreo_deberiaCrearUsuario() | Registrar exitosamente un usuario cuando el correo no está registrado. |
| registrarUsuario_correoExistente_deberiaLanzarExcepcion() | Lanza excepción al intentar registrar un usuario con correo ya existente. |
| obtenerUsuarioPorId_existente_deberiaRetornarUsuario() | Buscar un usuario existente por ID devuelve el usuario correctamente. |
| obtenerUsuarioPorId_noExistente_deberiaRetornarVacio() | Buscar un usuario no existente por ID devuelve vacío. |
| actualizarUsuario_conDTO_deberiaActualizarUsuario() | Actualizar un usuario existente usando un `RegistroUsuarioDto` correctamente. |
| actualizarUsuario_conEntidadUsuario_deberiaActualizarUsuario() | Actualizar un usuario existente usando la entidad `Usuario` correctamente. |
| login_credencialesValidas_deberiaAutenticar() | Login exitoso con credenciales válidas (correo y contraseña correctos). |
| login_contrasenaIncorrecta_deberiaFallarf() | Login fallido cuando la contraseña es incorrecta, aunque el correo exista. |
| eliminarUsuario_deberiaEliminarUsuario() | Eliminar correctamente un usuario dado su ID. |
| listarUsuarios_deberiaRetornarUsuarios() | Listar correctamente todos los usuarios registrados. |

Pruebas Unitarias que fueron actualizadas tras el primer ciclo de ejecución:

## Historial de Errores Detectados y Soluciones

| Prueba que fallaba | Error detectado | Causa raíz | Solución aplicada |
|:------------------|:---------------|:-----------|:------------------|
| `ServicioServicesImplTest.crearServicio_validAtributos_deberiaGuardarServicio` | `NullPointerException` | No se estaba mockeando `usuarioRepository`, que es necesario para validar si el prestador existe. | Se agregó `@Mock UsuarioRepository` y el mock `when(usuarioRepository.findById(...))`. |
| `CitaServicesImplTest.actualizarEstadosDeCitas_deberiaActualizarPendientesACompletadas` (inicialmente) | `The method actualizarEstadosDeCitas() is undefined for the type CitaServices` | Faltaba declarar el método `actualizarEstadosDeCitas()` en la interfaz `CitaServices`. | Se agregó el método en `CitaServices.java`. |
| `CitaServicesImplTest.actualizarEstadosDeCitas_deberiaActualizarPendientesACompletadas` (antes de corrección) | `The method findByEstado(String) is undefined for the type CitaRepository` | No existía el método `findByEstado` en `CitaRepository`. | Se creó correctamente `List<Cita> findByEstado(String estado)` en `CitaRepository`. |
| `ServicioServicesImplTest.crearServicio_categoriaNoValida_deberiaLanzarExcepcion` | Falla de validación | Categorías válidas fueron agregadas después de escribir los tests, por lo que había tests que no respetaban el set de categorías permitido. | Se actualizaron los tests para usar solo categorías válidas (`"Educación"`, `"Deporte"`, etc.). |

## Notas Importantes sobre Testing Backend

- **Alineación con cambios en el código**: Cada vez que se modifique la lógica de negocio (por ejemplo, validaciones de categorías, reglas de citas o de reseñas), se deben **actualizar o crear nuevos tests** que cubran los nuevos escenarios.
  
- **Mockeo obligatorio de dependencias**: Toda clase de servicio (`ServiceImpl`) que use repositorios (`Repository`) u otros servicios debe asegurarse de **mockear sus dependencias** en los tests. Esto evita errores de NullPointerException.

- **Cobertura de escenarios negativos**: Se recomienda agregar siempre pruebas no solo de casos exitosos, sino también de:
  - Casos donde no se encuentran entidades.
  - Casos donde se producen excepciones.

- **Nomenclatura de métodos de test**: Mantener siempre el esquema MDE;
Method_Do?_Expect.


