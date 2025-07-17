
## Dependencias de Terceros

* **Plataformas en la nube (como AWS)**
  El uso de servicios en la nube (AWS EC2, RDS, S3, Elastic Beanstalk, etc.) para despliegue, hosting y almacenamiento. Esto introduce dependencia directa de su disponibilidad, escalabilidad, costos y políticas. Cambios en su modelo de precios, interrupciones globales o errores de configuración pueden impactar gravemente el tiempo de actividad y el presupuesto del sistema.

* **Sistemas gestores de base de datos (MySQL)**
  El sistema depende de un motor específico de base de datos relacional. Errores en la configuración (usuarios, permisos, conexiones simultáneas), diferencias de versión entre ambientes o la falta de backups automáticos pueden causar pérdida de información o caídas críticas.

* **Frameworks y librerías externas (Spring Boot, React, Jest, JUnit, etc.)**
  Se depende de múltiples bibliotecas de código abierto tanto en frontend como en backend. Cambios de versión, obsolescencia, bugs no resueltos o falta de mantenimiento podrían requerir refactorización urgente o generar errores en producción.



## Limitaciones Tecnológicas

* **Ausencia de pipelines de CI/CD formales**
  La compilación y despliegue dependen de pasos manuales. Esto eleva el riesgo de errores humanos y dificulta mantener consistencia entre entornos de desarrollo, staging y producción. Además, ralentiza la integración continua y pruebas automatizadas.

* **Limitaciones de almacenamiento de archivos**
  Actualmente, se maneja una sola imagen por servicio como string (nombre/URL), sin soporte de almacenamiento real (como S3, base64 o almacenamiento local persistente). Esto limita la capacidad del sistema de escalar en manejo de contenido multimedia.


## Riesgos y Condiciones Externas

* **Escalabilidad limitada en la arquitectura actual**
  El sistema no ha sido testeado bajo condiciones de alta carga concurrente. Si se llegara a popularizar, podría enfrentar cuellos de botella en el agendamiento de citas, búsqueda de servicios o renderizado de vistas.

* **Dependencia de ingreso manual por parte del usuario**
  Categorías, zonas, disponibilidad y precios son definidos completamente por los prestadores sin validación robusta o normalización. Esto puede causar inconsistencias, experiencias dispares entre usuarios y complejidad en el filtrado o búsqueda de servicios.

* **Falta de monitoreo y trazabilidad **
  No existen mecanismos de monitoreo, logging centralizado o alertas para detectar caídas, errores inesperados o patrones sospechosos de uso (como bots, spam o fallas masivas).






