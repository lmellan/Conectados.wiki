# Pruebas Funcionales


Se realizaron pruebas sobre los principales escenarios de los endpoints desarrollados en el backend de **Conectados**. No se ejecutó el CRUD completo de cada entidad. Solo se validaron los **endpoints utilizados directamente en los flujos funcionales** implementados durante la Entrega 1 (por ejemplo: registro de usuarios, creación de servicios y agendamiento de citas).

Las pruebas fueron realizadas utilizando **Postman**, permitiendo enviar solicitudes HTTP y verificar las respuestas esperadas del sistema frente a distintos casos de entrada.

A continuación se detallan los casos evaluados, junto con sus resultados y observaciones:


## 1. Pruebas sobre la entidad **Usuario**

###  Caso 1: Registrar **usuario BUSCADOR** (Exitoso)

<img src="https://github.com/user-attachments/assets/ce35bb9f-37d9-4750-819f-786736663821" alt="Registro Buscador" width="500"/>

* **Entrada:** nombre, correo, contraseña
* **Rol seleccionado:** BUSCADOR
* **Resultado esperado:** 200 OK y el usuario registrado correctamente.
* **Resultado obtenido:**  200 OK
* **Observación:** El usuario fue registrado correctamente con el rol BUSCADOR y sin errores.


###  Caso 2: Registrar **usuario PRESTADOR** (Exitoso)

<img src="https://github.com/user-attachments/assets/95f609e2-bf77-41e6-a410-56e89d083a64" alt="Registro Prestador" width="500"/>

* **Entrada:** nombre, correo, contraseña, zona, categoría, disponibilidad, descripción
* **Rol seleccionado:** PRESTADOR
* **Resultado esperado:** 200 OK
* **Resultado obtenido:**  200 OK
* **Observación:** El usuario fue registrado correctamente con los campos adicionales asociados a su rol.


###  Caso 3: Intento de registro con **correo duplicado** (Falla Corregida)

<img src="https://github.com/user-attachments/assets/37302f66-b34c-4a3a-9130-baf4203da0f0" alt="Error correo duplicado" width="500"/>


* **Entrada:** correo ya registrado previamente
* **Resultado esperado:** `409 Conflict`
* **Resultado obtenido (inicialmente):** `200 OK`
* **Observación inicial:**
  El sistema permitía crear múltiples usuarios con el mismo correo electrónico, lo cual representa una **violación del principio de unicidad** en la identificación de usuarios. Esto generaba inconsistencias y ambigüedad en el login, asignación de servicios, y trazabilidad de acciones del usuario.


### **Corrección aplicada**

Se modificó la lógica dentro del método `registrarUsuario` del servicio correspondiente, agregando una validación explícita al inicio del proceso:

```java
Optional<Usuario> existente = usuarioRepository.findByCorreo(dto.getCorreo());
if (existente.isPresent()) {
    throw new RuntimeException("Ya existe una cuenta con este correo");
}
```

Esta verificación consulta al repositorio (`usuarioRepository`) si ya existe un usuario con el mismo correo. En caso afirmativo, **lanza una excepción de forma inmediata**, impidiendo que continúe el registro y devolviendo un mensaje claro al cliente.

> Esta solución asegura que **cada correo electrónico sea único** dentro del sistema, fortaleciendo la seguridad, consistencia de la base de datos y la integridad del modelo de usuarios.


### Resultado final

* **Resultado actual:** `409 Conflict`
* **Mensaje devuelto:**

  ```json
  {
    "message": "Ya existe una cuenta con este correo"
  }
  ```
* **Estado:** Corregido exitosamente. La verificación de unicidad quedó integrada dentro del flujo de negocio.



###  Caso 4: Obtener Usuario por su **ID**

<img src="https://github.com/user-attachments/assets/3eae9b69-dc23-4b75-a900-4d8a7e9c4099" alt="Obtener Usuario" width="500"/>

* **Entrada:** ID válido de un usuario existente (`/api/usuarios/id/{id}`)
* **Resultado esperado:** 200 OK y detalle completo del usuario
* **Resultado obtenido:**  200 OK
* **Observación:** Se obtuvo correctamente el detalle del usuario según el ID consultado.



## 2. Pruebas sobre la entidad **Servicio**

###  Caso 1: Crear un servicio

<img src="https://github.com/user-attachments/assets/1f60599a-5981-490a-b417-1d226ef15611" alt="Crear servicio" width="500"/>

* **Entrada:** nombre, precio, zona de atención, descripción, imagen, categoría, ID del prestador
* **Resultado esperado:** 200 OK
* **Resultado obtenido:**  200 OK
* **Observación:** El servicio fue creado correctamente y quedó asociado al prestador correspondiente. Se validaron todos los campos obligatorios.


###  Caso 2: Editar un servicio

<img src="https://github.com/user-attachments/assets/453e3532-f9ca-4ea1-b290-831120fee7bd" alt="Crear servicio" width="500"/>

* **Entrada:** nombre, precio actualizado, zona de atención, categoría, descripción, foto  
* **Resultado esperado:**  Servicio actualizado correctamente con el nuevo precio.
* **Resultado obtenido:**  200 OK
* **Observación:**  
El backend actualiza solo campos específicos (`nombre`, `precio`, `zonaAtencion`, `categoria`, `foto`, `descripcion`). Otros datos como `id`, `prestador` o `resenas` no deben enviarse.


###  Caso 3: Eliminar un servicio

<img src="https://github.com/user-attachments/assets/1d24f03b-bd30-49a0-96e0-379ac918b8c3" alt="Crear servicio" width="500"/>

* **Entrada:** ID del servicio a eliminar (`/api/servicios/eliminar/{id}`)
* **Resultado esperado:**  204 sin contenido y el servicio con ID 4 es eliminado correctamente del sistema.
* **Resultado obtenido:**  204 No Content
* **Observación:** El servicio fue eliminado correctamente. La respuesta '204' confirma la eliminación sin necesidad de retornar contenido. 


###  Caso 4: Obtener Servicio por su **ID**

<img src="https://github.com/user-attachments/assets/a202d441-5c87-489f-baa9-7dd96dd9ee6b" alt="Crear servicio" width="500"/>

* **Entrada:** ID del servicio (`/api/servicios/{ID}`)
* **Resultado esperado:** 200 OK con el detalle completo del servicio solicitado
* **Resultado obtenido:**  200 OK
* **Observación:** Se obtuvo correctamente el servicio con todos sus atributos. La imagen se devuelve en formato `base64` como string en el campo `foto`.


###  Caso 4: Obtener Servicio por su **ID**

<img src="https://github.com/user-attachments/assets/a202d441-5c87-489f-baa9-7dd96dd9ee6b" alt="Crear servicio" width="500"/>

* **Entrada:** ID del servicio (`/api/servicios/{ID}`)
* **Resultado esperado:** 200 OK con el detalle completo del servicio solicitado
* **Resultado obtenido:**  200 OK
* **Observación:** Se obtuvo correctamente el servicio con todos sus atributos. La imagen se devuelve en formato `base64` como string en el campo `foto`.



###  Caso 4: Obtener Servicio por el **ID** del Usuario *PRESTADOR*

<img src="https://github.com/user-attachments/assets/dc1ab4aa-8c1e-449e-b40b-1f0aad434388" alt="Crear servicio" width="500"/>

* **Entrada:** ID del prestador (`/api/servicios/prestador/{ID}`)
* **Resultado esperado:** 200 OK con listado de servicios asociados al prestador
* **Resultado obtenido:**  200 OK
* **Observación:** Se recuperaron correctamente los servicios registrados por el prestador con ID 2. En este caso, el servicio listado incluye imagen en formato `base64`.



## 3. Pruebas sobre la entidad **Reseña**

###  Caso 1: Crear una reseña

<img src="https://github.com/user-attachments/assets/883ccdca-030e-4678-bd36-8c903622db8b" alt="Crear reseña" width="500"/>

* **Entrada:** comentario, fecha, valoración, ID del buscador, ID del prestador, ID del servicio
* **Resultado esperado:** 200 OK con los datos de la reseña recién creada
* **Resultado obtenido:**  200 OK
* **Observación:** La reseña fue registrada exitosamente y quedó asociada correctamente al buscador, prestador y servicio indicados. El nombre del buscador también fue devuelto en la respuesta para referencia.






