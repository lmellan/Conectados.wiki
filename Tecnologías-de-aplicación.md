
El proyecto **Conectados** fue desarrollado utilizando un stack tecnológico moderno que no solo facilita la construcción de la plataforma, sino que también permite implementar una estrategia de pruebas integral y escalable. A continuación, se detallan las tecnologías empleadas y cómo se relacionan con las distintas etapas del aseguramiento de calidad:


### **Frontend: React.js**

* **Uso**: Construcción de la interfaz de usuario, flujos interactivos, validaciones en formularios y navegación dinámica.
* **Pruebas aplicadas**:

  * **Pruebas unitarias**: Con **Jest** y **React Testing Library**, se validaron componentes visuales, funciones lógicas y flujos específicos.
  * **Pruebas manuales**: Navegación exploratoria mediante navegador, validando estados, mensajes de error y comportamiento visual.


### **Backend: Spring Boot (Java)**

* **Uso**: Gestión de la lógica de negocio, APIs RESTful, seguridad y conexión con la base de datos.
* **Pruebas aplicadas**:

  * **Pruebas unitarias**: Con **JUnit 5** y **Mockito**, se simularon comportamientos de dependencias y se validaron métodos de servicios, controladores y validaciones.
  * **Pruebas funcionales**: Se utilizaron herramientas como **Postman** para testear endpoints directamente, incluyendo casos válidos y casos límite.


### **Base de Datos: MySQL**

* **Uso**: Almacenamiento persistente de usuarios, servicios, reseñas, citas, etc.
* **Pruebas aplicadas**:

  * Validación de integridad referencial, unicidad (por ejemplo, correos únicos) y consistencia de los datos al crear o eliminar entidades asociadas.
  * Simulación de consultas típicas y edge cases desde pruebas de integración.



### **Herramientas de Prueba**

* **Postman**:
  Utilizado para realizar **pruebas manuales del backend**, enviando peticiones HTTP con diferentes cargas útiles (`JSON`) y validando respuestas, códigos de estado, errores y headers.

* **Jest + React Testing Library**:
  Implementadas en el frontend para verificar el funcionamiento correcto de componentes, hooks, formularios y comportamiento del DOM.

* **JUnit 5 + Mockito**:
  Usados en el backend para pruebas unitarias robustas con **clases de equivalencia**, **aserciones** y **mocks**, simulando repositorios y servicios dependientes.




Estas tecnologías y herramientas fueron claves para garantizar que los flujos implementados en **Conectados** se comportaran correctamente, tanto en condiciones normales como ante errores previsibles. La estrategia de pruebas combinó automatización, validación visual, uso de datos simulados y pruebas exploratorias para lograr un producto robusto.
