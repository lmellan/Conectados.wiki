 
<h1>Pruebas UI Automatizadas con Selenium</h1>
<p>A continuación se describirán las pruebas automatizadas implementadas con Selenium WebDriver para validar los flujos principales del sistema web. Cada prueba está ligada a uno o más requerimientos funcionales del sistema.</p>
 
<h2>Tabla Resumen</h2>

| ID Test | Nombre del Test                         | Requerimientos Verificados | ¿Pasó a la Primera Ejecución? | ¿Resultado Exitoso? |
| ------- | --------------------------------------- | -------------------------- | ----------------------------- | ------------------- |
| T1      | Registro de Usuario                     | RFN-01                     | ❌                            | ✅                  |
| T2      | Login de Usuario                        | RFN-01                     | ✅                            | ✅                  |
| T3      | Redirección desde Dashboard a BecomePro | RFN-01, RFN-07             | ✅                            | ✅                  |
| T4      | Flujo para Convertirse en Profesional   | RFN-01, RFN-07             | ✅                            | ✅                  |
| T5      | Crear Servicio                          | RFN-02, RFN-07             | ✅                            | ✅                  |
| T6      | Cambio de Rol desde el Dashboard        | RFN-06, RFN-07             | ✅                            | ✅                  |
| T7      | Búsqueda de Servicio por Nombre         | RFN-03, RFN-04             | ✅                            | ✅                  |
| T8      | Agendamiento de un Servicio             | RFN-05, RFN-04             | ❌                            | ✅                  |


 
<h2>T1 - Registro de Usuario</h2>
<p><strong>Archivo:</strong> <code inline="">T1_RegisterUITest.java</code><br>
<strong>Requerimientos verificados:</strong> RFN-01</p>
<p><strong>Propósito:</strong><br>
Verificar que el sistema permite registrar un nuevo usuario con correo único y que redirige correctamente al login o muestra un mensaje de error si el correo ya existe.</p>
<p><strong>Pasos automatizados:</strong></p>
<ol>
<li>
<p>Abre la vista <code inline="">/register</code>.</p>
</li>
<li>
<p>Completa los campos: nombre, correo, teléfono, contraseña y confirmación.</p>
</li>
<li>
<p>Envía el formulario.</p>
</li>
<li>
<p>Verifica si redirige a <code inline="">/login</code> (registro exitoso) o muestra un mensaje de error (<code inline="">text-red-600</code>).</p>
</li>
</ol>
<p><strong>Resultado esperado:</strong></p>
<ul>
<li>
<p>Redirección al login si el correo es nuevo.</p>
</li>
<li>
<p>Mensaje de error si el correo ya está registrado.</p>
</li>
</ul>
 
<h2>T2 - Login de Usuario</h2>
<p><strong>Archivo:</strong> <code inline="">T2_LoginUITest.java</code><br>
<strong>Requerimientos verificados:</strong> RFN-01</p>
<p><strong>Propósito:</strong><br>
Verificar que un usuario registrado puede iniciar sesión correctamente y acceder al dashboard.</p>
<p><strong>Pasos automatizados:</strong></p>
<ol>
<li>
<p>Abre la vista <code inline="">/login</code>.</p>
</li>
<li>
<p>Ingresa email y contraseña válidos.</p>
</li>
<li>
<p>Presiona "Iniciar sesión".</p>
</li>
<li>
<p>Verifica redirección a <code inline="">/dashboard</code>.</p>
</li>
</ol>
<p><strong>Resultado esperado:</strong></p>
<ul>
<li>
<p>Redirección a <code inline="">/dashboard</code> si las credenciales son válidas.</p>
</li>
<li>
<p>Mensaje de error si son incorrectas.</p>
</li>
</ul>
 
<h2>T3 - Redirección desde Dashboard a Become Professional</h2>
<p><strong>Archivo:</strong> <code inline="">T3_DashboardRedirectionUITest.java</code><br>
<strong>Requerimientos verificados:</strong> RFN-01, RFN-07</p>
<p><strong>Propósito:</strong><br>
Verificar que un usuario que aún no es prestador visualiza el botón para completar su perfil profesional y puede redirigirse correctamente a <code inline="">/become-professional</code>.</p>
<p><strong>Pasos automatizados:</strong></p>
<ol>
<li>
<p>Login del usuario.</p>
</li>
<li>
<p>Acceso al dashboard.</p>
</li>
<li>
<p>Busca el botón "Conviértete en Profesional".</p>
</li>
<li>
<p>Verifica redirección a <code inline="">/become-professional</code> al hacer clic.</p>
</li>
</ol>
<p><strong>Resultado esperado:</strong></p>
<ul>
<li>
<p>Redirección exitosa a la vista para completar el perfil profesional.</p>
</li>
</ul>
 
<h2>T4 - Flujo Completo para Convertirse en Profesional</h2>
<p><strong>Archivo:</strong> <code inline="">T4_BecomeProUITest.java</code><br>
<strong>Requerimientos verificados:</strong> RFN-01, RFN-07</p>
<p><strong>Propósito:</strong><br>
Verificar que un usuario pueda completar el formulario para convertirse en profesional (prestador), incluyendo disponibilidad, zona y horarios.</p>
<p><strong>Pasos automatizados:</strong></p>
<ol>
<li>
<p>Login del usuario.</p>
</li>
<li>
<p>Acceso directo a <code inline="">/become-professional</code>.</p>
</li>
<li>
<p>Completa categoría, zona de atención, descripción, días y horarios.</p>
</li>
<li>
<p>Envía el formulario.</p>
</li>
<li>
<p>Verifica redirección al dashboard.</p>
</li>
</ol>
<p><strong>Resultado esperado:</strong></p>
<ul>
<li>
<p>El sistema registra exitosamente al usuario como prestador.</p>
</li>
</ul>
 
<h2>T5 - Crear Servicio</h2>
<p><strong>Archivo:</strong> <code inline="">T5_CreateServiceUITest.java</code><br>
<strong>Requerimientos verificados:</strong> RFN-02, RFN-07</p>
<p><strong>Propósito:</strong><br>
Verificar que un usuario con rol prestador puede crear un servicio correctamente completando todos los campos obligatorios.</p>
<p><strong>Pasos automatizados:</strong></p>
<ol>
<li>
<p>Login y validación de que el usuario es prestador (completa perfil si no lo es).</p>
</li>
<li>
<p>Navega a <code inline="">/create-service</code>.</p>
</li>
<li>
<p>Completa título, categoría, descripción, precio y zona.</p>
</li>
<li>
<p>Envía el formulario.</p>
</li>
<li>
<p>Verifica redirección a <code inline="">/dashboard</code>.</p>
</li>
</ol>
<p><strong>Resultado esperado:</strong></p>
<ul>
<li>
<p>Servicio creado correctamente y disponible para búsqueda (verificado en T7).</p>
</li>
<li>
<p>Redirección al dashboard tras creación exitosa.</p>
</li>
</ul>
 
<h2>T6 - Cambio de Rol desde el Dashboard</h2>
<p><strong>Archivo:</strong> <code inline="">T6_SwitchRoleUITest.java</code><br>
<strong>Requerimientos verificados:</strong> RFN-06, RFN-07</p>
<p><strong>Propósito:</strong><br>
Verificar que el usuario puede cambiar de rol entre "Buscador" y "Profesional" desde el dashboard usando un dropdown.</p>
<p><strong>Pasos automatizados:</strong></p>
<ol>
<li>
<p>Login del usuario.</p>
</li>
<li>
<p>Acceso al dashboard.</p>
</li>
<li>
<p>Detecta el valor actual del selector de rol.</p>
</li>
<li>
<p>Cambia al otro rol disponible.</p>
</li>
<li>
<p>Verifica que el cambio se refleje visualmente.</p>
</li>
</ol>
<p><strong>Resultado esperado:</strong></p>
<ul>
<li>
<p>Cambio de rol exitoso, validado mediante texto del dropdown.</p>
</li>
</ul>
 
<h2>T7 - Búsqueda de Servicio por Nombre</h2>
<p><strong>Archivo:</strong> <code inline="">T7_BuscarServicioPorNombreUITest.java</code><br>
<strong>Requerimientos verificados:</strong> RFN-03, RFN-04</p>
<p><strong>Propósito:</strong><br>
Verificar que el usuario puede buscar un servicio específico por su nombre y acceder a su vista detallada.</p>
<p><strong>Pasos automatizados:</strong></p>
<ol>
<li>
<p>Login del usuario.</p>
</li>
<li>
<p>Navega a <code inline="">/search</code>.</p>
</li>
<li>
<p>Escribe el nombre del servicio creado (<code inline="">Servicio Selenium Automatizado</code>).</p>
</li>
<li>
<p>Hace clic en "Buscar".</p>
</li>
<li>
<p>Verifica presencia del resultado y clic en “Ver detalles”.</p>
</li>
<li>
<p>Verifica redirección a <code inline="">/service/{id}</code>.</p>
</li>
</ol>
<p><strong>Resultado esperado:</strong></p>
<ul>
<li>
<p>El sistema encuentra el servicio por nombre.</p>
</li>
<li>
<p>La vista de detalle carga correctamente con URL válida.</p>
</li>
</ul>

## T8 - Agendamiento de un Servicio

**Archivo:** `T8_AgendarServicioUITest.java`
**Requerimientos verificados:** RFN-05, RFN-04

**Propósito:**
Verificar que un usuario con rol "Buscador" pueda agendar un servicio disponible seleccionando fecha y hora válidas.

**Pasos automatizados:**

1. Login.
2. Accede a `/search` y busca el servicio.
3. Entra a la vista de detalle con "Ver detalles".
4. Ingresa una fecha  y selecciona hora.
5. Presiona "Solicitar Servicio".
6. Verifica aparición de un mensaje de éxito o error permitido.

**Resultado esperado:**

* Mensaje de éxito
* O bien, mensajes esperados de error como: “El prestador no trabaja ese día”.

<h2>Problemas Detectados Durante las Pruebas</h2>
<p>
Durante la ejecución de las pruebas UI automatizadas se identificaron algunos problemas importantes en el diseño y validación de los flujos. En primer lugar, se observaron <strong>inconsistencias en los mensajes de error</strong>, tanto en su formato como en su visibilidad, lo cual dificulta validar correctamente los resultados esperados. Por ejemplo, en algunos casos el mensaje de error no se renderiza con una clase identificable o no aparece en un tiempo razonable tras el fallo.
</p>

<p>
Además, se detectó que varios test fueron diseñados con la suposición de que existía un único curso de acción exitoso, sin considerar que pueden existir múltiples resultados válidos. Un caso representativo es el del registro de usuario (T1): tanto el registro exitoso de un nuevo correo como el intento fallido de registrar un correo ya existente deben ser considerados resultados válidos y esperados, dependiendo del contexto de prueba. Sin embargo, inicialmente solo se reconocía como éxito la redirección al login, lo que llevó a fallos innecesarios en ejecuciones posteriores.
</p>

<p>
Estos hallazgos resaltan la importancia de definir de forma más amplia y clara los criterios de éxito de cada flujo, así como de incorporar validaciones más robustas y flexibles que permitan detectar diversos comportamientos correctos según el escenario.
</p>


## Requisitos previos para ejecutar las pruebas

Antes de ejecutar los tests, es fundamental que tanto el **frontend como el backend** estén levantados correctamente de forma local. Para garantizar la compatibilidad y estabilidad de las pruebas, se recomienda realizar todo el procedimiento en un **entorno Linux** (Ubuntu, Debian, WSL, etc).

### 1. Levantar el Frontend

Ubicarse en la carpeta del proyecto frontend y ejecutar:

```bash
npm install
npm run dev
````

  

### 2. Levantar el Backend

Desde la carpeta del backend del proyecto, ejecutar los siguientes comandos:

```bash
./mvnw clean install -DskipTests
./mvnw spring-boot:run -DskipTests
```

 

### 3. Ejecutar los Tests UI

Una vez que tanto el frontend como el backend estén funcionando correctamente en paralelo, ejecutar los tests con Maven  :

```bash
mvn test
```

Esto ejecutará todos los archivos bajo `src/test/java/com/conectados/conect/test/`, es decir, donde se encuentran los test con Selenium.

 

## Notas adicionales

 

* Se recomienda eliminar cualquier servicio duplicado si se ejecutan múltiples veces los tests ingresando a este usuario de prueba:
  * Email: `alo@alo.com`
  * Contraseña: `1234`

