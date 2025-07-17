Para ejecutar las pruebas unitarias en el backend ejecute:
```bash
cd backend-conectados
mvn test
```
Los tests unitarios para el backend se separaron por entidad en el backend. Actualmente se cuenta con un usuario (de tipo BUSCADOR o PRESTADOR) que puede cambiar su rol dinámicamente (todos los usuarios parten siendo BUSCADOR) y que puede contratar u ofrecer sus servicios (actividad que ofrece) dependiendo del rolActivo que tengan, mediante un acuerdo de horarios en una cita (que relaciona al BUSCADOR con el PRESTADOR y una instancia de tiempo, llámese CITA) y luego del servicio puede emplear una reseña (es una reseña por cita agendada, si el BUSCADOR posteriormente tiene otra cita con un mismo PRESTADOR, este puede dejar otra reseña asociada a esa cita)
Con esto, se testean y actualizan los tests de los métodos de:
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
| Nombre del test | Qué valida |
|------------------|------------|
| crearCita_atributosOK_deberiaCrearCita | Crea una cita con prestador, buscador y fecha válidos |
| crearCita_atributosConflicto_deberiaLanzarExcepcion | Lanza excepción si hay conflicto de horario |
| obtenerCitaPorId_llamado_deberiaRetornarCitaExistente | Obtiene una cita existente por ID |
| obtenerCitaPorId_noExiste_deberiaRetornarNull | Retorna `null` si no existe una cita con ese ID |
| actualizarCita_atributosValidos_deberiaActualizarCampos | Actualiza los campos de una cita existente |
| obtenerCitas_porBuscador_deberiaListarCitas | Lista las citas agendadas por un usuario buscador |
| obtenerCitas_porPrestador_deberiaListarCitas | Lista las citas agendadas para un usuario prestador |
| actualizarEstadosDeCitas_pasoFecha_deberiaActualizarPendientesACompletadas | Marca como completadas las citas cuya fecha ya pasó |


**Para ResenaServicesImpl**
| Nombre del test | Qué valida |
|------------------|------------|
| crearResena_validInputs_deberiaCrearResena | Crea una reseña correctamente con datos válidos |
| crearResena_entidadRelacionadaNoEncontrada_deberiaLanzarExcepcion | Lanza excepción si falta una entidad relacionada (cita o usuario) |
| crearResena_repetidaParaCita_deberiaLanzarExcepcion | Lanza excepción si ya existe una reseña para la misma cita |
| obtenerResenaPorId_existente_deberiaRetornarResena | Obtiene una reseña existente por su ID |
| obtenerResenaPorId_inexistente_deberiaRetornarNull | Retorna `null` si la reseña no existe |
| obtenerTodasLasResenas_peticion_deberiaListarResenas | Lista todas las reseñas del sistema |
| obtenerResenasPorServicio_peticion_deberiaListarResenas | Lista las reseñas asociadas a un servicio |
| actualizarResena_existente_deberiaActualizarCampos | Actualiza los campos de una reseña existente |
| eliminarResena_peticion_deberiaEliminarResena | Elimina una reseña por su ID |


**Para ServicioServicesImpl**
| Nombre de test | Qué valida |
|------------------|------------|
| crearServicio_validAtributos_deberiaGuardarServicio | Crea un servicio exitosamente con prestador válido |
| obtenerServicioPorId_validAtributos_deberiaRetornarServicioExistente | Retorna un servicio por ID existente |
| obtenerServicioPorId_invalidId_deberiaRetornarNull | Retorna null si no existe el ID |
| obtenerTodosLosServicios_peticion_deberiaListarServicios | Lista todos los servicios existentes |
| obtenerServiciosPorCategoria_categoriaValida_deberiaListarServicios | Lista los servicios filtrados por categoría válida |
| actualizarServicio_peticion_deberiaActualizarCampos | Actualiza los campos de un servicio existente |
| obtenerServiciosPorPrestadorId_valido_deberiaListarServicios | Lista los servicios publicados por un prestador dado |
| eliminarServicio_valido_deberiaEliminarServicio | Elimina correctamente un servicio por ID |


**Para UsuarioServicesImpl**
| Nombre de test | Qué valida |
|------------------|------------|
| registrarUsuario_nuevoCorreo_deberiaCrearUsuario | Registro exitoso de usuario cuando el correo no está en uso |
| registrarUsuario_correoExistente_deberiaLanzarExcepcion | Lanza excepción si el correo ya está registrado |
| obtenerUsuarioPorId_existente_deberiaRetornarUsuario | Retorna correctamente un usuario existente por ID |
| obtenerUsuarioPorId_noExistente_deberiaRetornarVacio | Retorna vacío si el ID no existe |
| login_credencialesValidas_deberiaAutenticar | Login correcto con correo y contraseña válidos |
| login_contrasenaIncorrecta_deberiaFallarf | Fallo de login si la contraseña no coincide |
| eliminarUsuario_deberiaEliminarUsuario | Elimina correctamente un usuario existente |
| listarUsuarios_deberiaRetornarUsuarios | Retorna lista de usuarios existentes |


Pruebas Unitarias que fueron actualizadas tras el quinto ciclo de ejecución con las nuevas implementaciones del programa.

## Historial de Errores Detectados y Soluciones

| Prueba que fallaba | Error detectado | Causa raíz | Solución aplicada |
|--------------------|------------------|-------------|--------------------|
| ServicioServicesImplTest.crearServicio_validAtributos_deberiaGuardarServicio | `NullPointerException` | No se estaba mockeando `usuarioRepository`, que es requerido al validar el prestador | Se agregó `@Mock UsuarioRepository` y `when(usuarioRepository.findById(...))` |
| CitaServicesImplTest.actualizarEstadosDeCitas_pasoFecha_deberiaActualizarPendientesACompletadas | `The method actualizarEstadosDeCitas() is undefined for the type CitaServices` | El método no estaba declarado en la interfaz `CitaServices` | Se agregó el método en la interfaz `CitaServices.java` |
| CitaServicesImplTest.actualizarEstadosDeCitas_pasoFecha_deberiaActualizarPendientesACompletadas | `The method findByEstado(String) is undefined for the type CitaRepository` | El método `findByEstado` no existía en `CitaRepository` | Se creó el método `List<Cita> findByEstado(String estado)` en el repositorio |
| ServicioServicesImplTest.crearServicio_categoriaNoValida_deberiaLanzarExcepcion | Test inválido según nueva lógica | Ya no se permite ingresar categorías no válidas (se controla por dropdown) | Se eliminó el test y se actualizaron todos los tests para usar categorías válidas |


## Notas Importantes sobre Testing Backend

- **Alineación con cambios en la lógica de negocio**:   Cada vez que se modifique una validación, regla de negocio o comportamiento esperado (por ejemplo, requisitos de categoría, lógica de login o agendamiento de citas), se deben **actualizar los tests existentes** o **crear nuevos que reflejen el nuevo comportamiento**. Esto garantiza coherencia entre código y pruebas.
  
- **Mockeo obligatorio de dependencias**:   Toda clase de servicio (`ServiceImpl`) que interactúe con un repositorio (`Repository`) u otros servicios **debe tener esas dependencias mockeadas**. Esto aísla las pruebas y evita errores como `NullPointerException` o llamadas a base de datos reales.

- **Cobertura de escenarios negativos**: No basta con probar que el sistema funciona bien cuando todo va bien. Es esencial probar que también se comporta correctamente cuando:
- Las entidades no existen (Ids inexistentes, búsqueda fallida).
  - Se ingresan datos inválidos.
  - Se rompen reglas de negocio (por ejemplo, intentar agendar una cita duplicada o usar un rol incorrecto).
  - Se espera que se arroje una excepción controlada.


- **Nomenclatura de métodos de test**: Mantener siempre el esquema MDE;
Method_Do?_Expect.

- **Objetivo del testing**  
  Las pruebas no son solo para validar que algo funciona, sino para garantizar que el sistema:
  - Sea confiable.
  - Responda a errores de forma controlada.
  - Sea más fácil de mantener y escalar.

