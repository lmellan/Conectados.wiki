# Uso de Jenkins en el Proyecto

**Jenkins** es una herramienta de integración continua (CI) y entrega continua (CD) que utilizamos para automatizar el proceso de construcción, prueba y gestión del entorno de **Conectados**. En esta sección, se describen las principales configuraciones y flujos de trabajo de Jenkins, excluyendo el despliegue en la nube por el momento.

## Hospedaje de Jenkins

Jenkins se encuentra hospedado en un servidor de **Azure**, permitiendo acceder a la interfaz web de Jenkins a través de la siguiente URL:

* **URL de Jenkins**: [http://172.200.84.165:8080/](http://172.200.84.165:8080/)
* **Credenciales de acceso**:

  * **Usuario**: `ConectadosUser`
  * **Contraseña**: `Conectados2025`

## Pipeline de Jenkins

El pipeline de Jenkins está configurado para realizar varias tareas clave dentro de la integración continua (CI), asegurando que el código del backend y frontend se construya y se pruebe automáticamente antes de ser entregado.

### 1. **Filtrar Ramas**

* **Descripción**: En esta etapa, Jenkins verifica que la rama que ejecuta el pipeline sea **`main`** o **`develop`**. Si la rama no es una de estas, el pipeline se aborta con el mensaje "Rama no autorizada".

### 2. **Clonar Repositorio**

* **Descripción**: Se clona el repositorio de GitHub utilizando la rama **`main`**, lo que asegura que el pipeline trabaje siempre con la versión más reciente y estable del código.

### 3. **Levantar MySQL con Docker**

* **Descripción**: Para realizar las pruebas automatizadas, se utiliza **Docker** para levantar un contenedor con la base de datos MySQL. Esto permite tener un entorno controlado para las pruebas sin interferir con otros entornos.
* **Proceso**:

  * Docker levanta el contenedor de MySQL en segundo plano.
  * Se realiza una comprobación periódica para asegurar que MySQL esté disponible antes de continuar con las pruebas.

### 4. **Test y Build Backend**

* **Descripción**: Esta etapa ejecuta las pruebas automatizadas del **backend** del proyecto y compila el artefacto `.jar` para la aplicación backend usando Maven.
* **Comando**:

  ```bash
  ./mvnw clean verify
  ```

### 5. **Test y Build Frontend**

* **Descripción**: Esta etapa ejecuta las pruebas automatizadas del **frontend** y construye la aplicación usando **npm**.
* **Comandos**:

  ```bash
  npm install
  npm test -- --watchAll=false
  CI="" npm run build
  ```

### 6. **Guardar Artefacto**

* **Descripción**: En esta etapa, el artefacto `.jar` generado para el backend se guarda para su posterior uso o despliegue.

### 7. **Post-Acciones**

* **Descripción**: Al finalizar el pipeline, se detienen los contenedores Docker utilizados para la base de datos, y se envía una notificación sobre el estado del build a través de Slack.
* **Comando Slack**:

  ```bash
  curl -X POST -H 'Content-type: application/json' \
  --data '{"text":"*Conectados*: Resultado del build: ''' + "${currentBuild.currentResult}" + '''"}' \
  "$SLACK_URL"
  ```

## Levantar la Base de Datos con Docker

Una parte crucial del pipeline es la **gestión de la base de datos con Docker**. Al usar Docker, se asegura que las pruebas de integración se realicen en un entorno limpio y consistente, lo que facilita la detección de errores y problemas de configuración. Docker se encarga de levantar un contenedor con MySQL, y una vez que las pruebas se completan, se destruye el contenedor para no dejar residuos en el sistema.

## Ejecuciones del Pipeline

A continuación, se documentan ejecuciones específicas del pipeline Jenkins que permiten hacer trazabilidad de fallos, mejoras y validaciones en el flujo de CI/CD del proyecto **Conectados**.

### Ejecución #1 — Primera integración de los cambios al main

**Disparador:** Push automático a la rama `main` por el usuario `lmellan`.  
**Duración total:** 1 min 18 seg  
**Estado final:** **FAILURE**

#### Cambios relevantes en esta ejecución:
1. Ajustes en la validación de citas y reseñas.
2. Agregado de contacto por WhatsApp en frontend (RFN-10).
3. Implementación inicial de cambio de rol (RFN-14).
4. Ajustes de control de acceso y validaciones de rol activo.
5. Nuevas pruebas unitarias y restructuración lógica.

#### Resultado de las etapas:

| Etapa                  | Estado       | Detalles clave                                        |
|------------------------|--------------|--------------------------------------------------------|
| Clonar repositorio     | Completado | Rama: `main`                                          |
| Levantar MySQL         | Completado | Docker, puerto 3306 verificado                        |
| Test &amp; Build Backend   | Completado | `./mvnw clean verify` pasó correctamente              |
| Test &amp; Build Frontend  | Falló      | Error en `CreateReviewPage.jsx` por uso condicional de `useEffect` |
| Guardar artefacto      | Completado | Backend `.jar` almacenado                             |
| Notificación Slack     | Enviado    | Resultado: **FAILURE**                                |


#### Detalle del error

Durante el build del frontend, se presentó el siguiente error:

```txt
[eslint]
src/pages/CreateReviewPage.jsx
Line 104:5:  React Hook "useEffect" is called conditionally.
React Hooks must be called in the exact same order in every component render.
````

Este error se debe a que el `useEffect` está siendo ejecutado dentro de un bloque condicional. Para solucionarlo, asegúrate de que todos los hooks estén fuera de cualquier `if`, `return`, o bloque condicional.

#### Capturas del Pipeline


![Captura de pantalla 2025-06-11 004038](https://github.com/user-attachments/assets/732f576e-e8fd-4429-baec-e36bac6e5ad6)
![Captura de pantalla 2025-06-11 003915](https://github.com/user-attachments/assets/5c314e24-f615-4586-9a52-88af6f00d14c)
![image](https://github.com/user-attachments/assets/b3f4ba5b-311d-47d2-a025-18c0154202bf)

### Ejecución #2 — Corrección de error en `CreateReviewPage`

**Disparador:** Push automático a la rama `main` por el usuario `lmellan`.  
**Duración total:** 38 segundos  
**Estado final:** **SUCCESS**

#### Cambios relevantes:
- Reversión del cambio en `CreateReviewPage` que contenía el `useEffect` mal ubicado.
- Se corrigió el error de hooks condicionales y se validó el build exitoso del frontend.

#### Resultado de las etapas:

| Etapa                  | Estado     | Detalles                            |
|------------------------|------------|-------------------------------------|
| Clonar repositorio     | Completado | Rama: `main`                        |
| Levantar MySQL         | Completado | Docker disponible y verificado      |
| Test & Build Backend   | Completado | Backend compilado correctamente     |
| Test & Build Frontend  | Completado | Error anterior corregido            |
| Guardar artefacto      | Completado | `.jar` generado: `conect-0.0.1-SNAPSHOT.jar` |
| Notificación Slack     | Enviado    | Resultado: **SUCCESS**              |

#### Capturas del Pipeline

![Captura de pantalla 2025-06-11 005817](https://github.com/user-attachments/assets/d7de323c-2124-42fe-80d8-bae89f87c8df)
![Captura de pantalla 2025-06-11 005843](https://github.com/user-attachments/assets/d44054f9-6cd9-4406-bdf2-fbdbf8e38ba0)
