# Pruebas Funcionales - Segunda Entrega

En esta segunda entrega, se realizaron pruebas sobre los principales escenarios de los endpoints desarrollados en el backend de **Conectados**, enfocados en los nuevos requerimientos implementados, principalmente **Chat interno entre usuarios** y **Cambio de rol posterior al registro**.

### Herramientas de prueba

Las pruebas fueron realizadas utilizando **Postman**, que permitió simular las solicitudes HTTP y verificar las respuestas esperadas, además de validar la correcta integración de ambos requerimientos en el sistema.

### Casos evaluados:

A continuación, se detallan los casos evaluados durante esta fase de pruebas, junto con los resultados obtenidos y las observaciones correspondientes. Estos casos incluyen la verificación de la creación de usuarios, el chat interno y la funcionalidad del cambio de rol. Todos los flujos de trabajo fueron probados para asegurar que cumplieran con los requisitos establecidos en los requerimientos **RFN-10** y **RFN-14**.


## 1. Pruebas sobre la entidad **Usuario**

### Caso 1: Registrar **usuario PRESTADOR** (Exitoso)
![image](https://github.com/user-attachments/assets/2e659344-cc5d-4cf3-a356-a9f57cf3a8b8)
![image](https://github.com/user-attachments/assets/cdbf10ad-9165-4222-8b4d-304e617fcd57)

**Objetivo:** Validar la correcta integración del campo `numero` y verificar los cambios implementados para el cambio de rol de usuario en la creación de un prestador.

* **Método de prueba:** POST a `http://localhost:8080/api/auth/register`
* **Cuerpo de la solicitud:**
  ```json
  {
    "nombre": "Juan Pérez",
    "correo": "juan.perez@gmail.com",
    "contrasena": "password123",
    "foto": "",
    "numero": "56986171519",
    "roles": ["PRESTADOR"],
    "rolActivo": "PRESTADOR",
    "zonaAtencion": "Santiago",
    "categoria": ["Electricista", "Carpintero"],
    "descripcion": "Profesional con experiencia en electricidad y carpintería.",
    "disponibilidad": ["Lunes", "Miércoles", "Viernes"],
    "horaInicio": "08:00:00",
    "horaFin": "18:00:00",
    "permisos": []
  }


* **Resultado esperado:** `201 Created` con la información del usuario creado, incluyendo el número de teléfono y el rol asignado correctamente.
* **Resultado obtenido:** `201 Created`
* **Observación:** La integración del campo `numero` fue exitosa, y el rol de usuario fue correctamente asignado a "PRESTADOR". El usuario se registró adecuadamente con los valores esperados.

**Conclusión:** La prueba fue exitosa, validando que tanto el número de teléfono como el rol de `PRESTADOR` fueron correctamente integrados y asignados durante el proceso de registro del usuario.

### Caso 2: Registrar **usuario BUSCADOR** (Exitoso)


![image](https://github.com/user-attachments/assets/639d9847-7e37-4dd4-97e5-62fa2d12fb3f)
![image](https://github.com/user-attachments/assets/7d412353-b033-40e4-9665-4bd8d7544179)

**Objetivo:** Validar la correcta integración del campo `numero` y verificar los cambios implementados para el registro de un usuario con el rol de `BUSCADOR`.

* **Método de prueba:** POST a `http://localhost:8080/api/auth/register`
* **Cuerpo de la solicitud:**
  ```json
  {
    "nombre": "Ana Gómez",
    "correo": "ana.gomez@gmail.com",
    "contrasena": "password123",
    "foto": "",
    "numero": "56987654321",
    "roles": ["BUSCADOR"],
    "rolActivo": "BUSCADOR",
    "zonaAtencion": null,
    "categoria": [],
    "descripcion": null,
    "disponibilidad": null,
    "horaInicio": null,
    "horaFin": null,
    "permisos": null
  }
  ```

* **Resultado esperado:** `201 Created` con la información del usuario creado, incluyendo el número de teléfono y el rol asignado correctamente.
* **Resultado obtenido:** `201 Created`
* **Observación:** El campo `numero` fue integrado correctamente, y el rol de usuario se asignó como `BUSCADOR`. Los campos opcionales se enviaron como `null` como se esperaba, sin que causara problemas en el registro.

**Conclusión:** La prueba fue exitosa, validando que el número de teléfono y el rol `BUSCADOR` fueron correctamente integrados y asignados durante el proceso de registro del usuario.



### Caso 3: Actualizar **usuario PRESTADOR** con rol "BUSCADOR" activado (Exitoso)

![image](https://github.com/user-attachments/assets/c7405914-778c-43e5-9dd3-2f006b3dd119)
![image](https://github.com/user-attachments/assets/b05a1777-cf1f-49f5-8116-c9b4696b01cc)

**Objetivo:** Validar la correcta integración del campo `numero` y verificar los cambios implementados para la actualización de un usuario con los roles "BUSCADOR" y "PRESTADOR", activando el rol "PRESTADOR" y actualizando los datos de acuerdo a ese rol.

* **Método de prueba:** PUT a `http://localhost:8080/api/auth/update/37`
* **Cuerpo de la solicitud previa:**
  ```json
  {
    "id": 37,
    "nombre": "Ana Gómez",
    "correo": "ana.gomez@gmail.com",
    "contrasena": "password123",
    "foto": "",
    "numero": "56987654321",
    "roles": ["BUSCADOR"],
    "rolActivo": "BUSCADOR",
    "zonaAtencion": null,
    "categoria": [],
    "descripcion": null,
    "disponibilidad": [],
    "horaInicio": null,
    "horaFin": null,
    "permisos": []
  }
  ```
* **Cuerpo de la solicitud actualizado:**
  ```json
  {
    "id": 37,
    "nombre": "Ana Gómez",
    "correo": "ana.gomez@gmail.com",
    "contrasena": "password123",
    "foto": "",
    "numero": "56987654321",
    "roles": ["BUSCADOR", "PRESTADOR"],
    "rolActivo": "PRESTADOR",
    "zonaAtencion": "Santiago",
    "categoria": ["Electricista", "Fontanero"],
    "descripcion": "Profesional con experiencia en electricidad y fontanería.",
    "disponibilidad": ["Lunes", "Miércoles", "Viernes"],
    "horaInicio": "08:00:00",
    "horaFin": "18:00:00",
    "permisos": []
  }
  ```

* **Resultado esperado:** `200 OK` con la información del usuario actualizado, incluyendo el número de teléfono, los roles asignados correctamente y la activación del rol "PRESTADOR".
* **Resultado obtenido:** `200 OK`
* **Observación:** El campo `numero` fue integrado correctamente, y los roles `BUSCADOR` y `PRESTADOR` fueron asignados correctamente. La información del perfil fue actualizada sin inconvenientes.

**Conclusión:** La prueba fue exitosa, validando que el número de teléfono y los roles fueron correctamente actualizados y el rol "PRESTADOR" fue activado correctamente durante el proceso de actualización del usuario.