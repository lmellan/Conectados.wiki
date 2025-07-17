# Requerimientos No Funcionales 

## ID: RNF-01  
**Nombre:** Stack tecnológico obligatorio  
**Prioridad:** Alta  
**Justificación:** Este stack fue seleccionado por el equipo de desarrollo en base a su experiencia previa, disponibilidad de recursos, compatibilidad con las herramientas existentes y adecuación a los requisitos del sistema.  
**Descripción:**  
El sistema deberá ser desarrollado utilizando los siguientes componentes tecnológicos:

- **Frontend:** React.js  
- **Backend:** Spring Boot  
- **Base de datos:** MySQL  

Este stack será obligatorio para todos los módulos del sistema y deberá mantenerse uniforme durante todo el desarrollo.


## ID: RNF-02  
**Nombre:** Interfaz gráfica de usuario (GUI)  
**Prioridad:** Alta  
**Justificación:** Garantiza que los usuarios interactúen de forma visual e intuitiva con la plataforma, como se espera en aplicaciones web modernas.  
**Descripción:**  
La plataforma deberá proveer una interfaz gráfica de usuario (GUI) que permita a los usuarios buscadores, prestadores y administradores interactuar con las funcionalidades del sistema de forma visual e intuitiva, mediante botones, formularios y vistas navegables.


## ID: RNF-03  
**Nombre:** Despliegue en infraestructura en la nube  
**Prioridad:** Alta  
**Justificación:** Facilita el despliegue y gestión del sistema. Aporta flexibilidad, escalabilidad y estabilidad técnica.  
**Descripción:**  
El sistema deberá ser desplegado y gestionado mediante infraestructura en la nube, específicamente en AWS (Amazon Web Services), utilizando servicios como EC2, RDS y Elastic Beanstalk.



## ID: RNF-04  
**Nombre:** Pruebas unitarias automatizadas  
**Prioridad:** Alta  
**Justificación:** Garantiza la calidad del software desde etapas tempranas del desarrollo, reduciendo errores en producción y facilitando el mantenimiento.  
**Descripción:**  
El sistema deberá contar con cobertura básica de pruebas unitarias automatizadas para los componentes críticos del frontend y backend.

- En el frontend se utilizará el framework **Jest** para testear componentes, funciones y flujos clave.
- En el backend se utilizará **JUnit 5** como framework de base, complementado con **Mockito** para la simulación de dependencias.

Estas pruebas deberán ejecutarse automáticamente durante el proceso de validación o integración del sistema.


## ID: RNF-05  
**Nombre:** Cifrado de contraseñas  
**Prioridad:** Alta  
**Justificación:** Protege información crítica del usuario. Es esencial para garantizar la seguridad del sistema ante posibles filtraciones.  
**Descripción:**  
El sistema deberá almacenar todas las contraseñas de los usuarios utilizando un algoritmo de cifrado robusto como **bcrypt**, **scrypt** o **Argon2**, asegurando que ningún dato sensible se mantenga en texto plano.




## ID: RNF-06  
**Nombre:** Diseño responsive  
**Prioridad:** Alta-Media  
**Justificación:** Permite que usuarios desde cualquier dispositivo accedan cómodamente. Mejora el alcance y usabilidad.  
**Descripción:**  
La plataforma deberá estar completamente optimizada para dispositivos móviles y escritorio mediante un **diseño responsive**.



## ID: RNF-07  
**Nombre:** Validación inmediata en formularios  
**Prioridad:** Media  
**Justificación:** Ayuda a prevenir errores al momento de ingresar información, pero no bloquea el funcionamiento principal del sistema.  
**Descripción:**  
Los formularios del sistema deberán contar con **validación inmediata** y retroalimentación visual al momento de ingresar datos.


## ID: RNF-08
**Nombre:** Acceso rápido a funcionalidades clave  
**Prioridad:** Media  
**Justificación:** Mejora la navegación y reduce fricciones, pero el sistema puede operar sin esta optimización inicial.  
**Descripción:**  
Las acciones principales (buscar un servicio, publicar un servicio, agendar una cita) deberán requerir como máximo **tres clics** desde la pantalla de inicio.


## ID: RNF-09 
**Nombre:** Registro de acciones administrativas  
**Prioridad:** Media-Baja  
**Justificación:** Relevante para trazabilidad, pero no imprescindible en una primera versión operativa.  
**Descripción:**  
Toda acción administrativa crítica (suspensiones, advertencias, eliminaciones de contenido o usuarios) deberá quedar registrada en un **log seguro** con:

- Marca de tiempo  
- Identificador del administrador  
- Acción realizada


##  Requerimientos No Funcionales implementados

Los siguientes requerimientos no funcionales fueron implementados total o parcialmente como parte de los flujos funcionales ya operativos:

- **RNF-01** – Stack tecnológico obligatorio (React.js + Spring Boot + MySQL)  
- **RNF-02** – Interfaz gráfica de usuario (GUI)  
- **RNF-04** – Pruebas unitarias automatizadas en frontend y backend  
- **RNF-10** – Pruebas funcionales automatizadas sobre flujos principales de frontend y backend  
- **RNF-08** – Acceso rápido a funcionalidades clave (máximo tres clics desde inicio)



## Requerimientos No Funcionales pendientes

- **RNF-03** – Despliegue en infraestructura en la nube (AWS)  
- **RNF-05** – Cifrado de contraseñas  
- **RNF-06** – Diseño responsive  
- **RNF-07** – Validación inmediata en formularios  
- **RNF-09** – Registro de acciones administrativas