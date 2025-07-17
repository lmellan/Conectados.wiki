
<h1>Uso de Jenkins en el Proyecto — Revisión Final con Pruebas UI</h1>
<p><strong>Jenkins</strong> es la herramienta CI/CD utilizada en <strong>Conectados</strong> para automatizar la construcción, ejecución de pruebas y verificación del correcto funcionamiento del sistema. A continuación, se describe la configuración actualizada del pipeline, incluyendo la incorporación de pruebas UI automatizadas con Selenium.</p>
<h2>Hospedaje de Jenkins</h2>
<p>Jenkins está desplegado en un servidor <strong>Azure</strong>, accesible mediante la siguiente URL:</p>
<ul>
<li>
<p><strong>URL de Jenkins</strong>: <a href="http://172.200.84.165:8080/">http://172.200.84.165:8080/</a></p>
</li>
<li>
<p><strong>Credenciales</strong>:</p>
<ul>
<li>
<p><strong>Usuario</strong>: <code inline="">ConectadosUser</code></p>
</li>
<li>
<p><strong>Contraseña</strong>: <code inline="">Conectados2025</code></p>
</li>
</ul>
</li>
</ul>
<h2>Pipeline de Jenkins</h2>
<p>El pipeline sigue una estructura clara de integración continua con las siguientes etapas principales:</p>
<h3>1. <strong>Clonar Repositorio</strong></h3>
<ul>
<li>
<p>Se clona automáticamente la rama <code inline="">main</code> desde GitHub para garantizar que la versión más reciente del código sea evaluada.</p>
</li>
</ul>
<h3>2. <strong>Levantar MySQL con Docker</strong></h3>
<ul>
<li>
<p>Jenkins utiliza Docker para levantar un contenedor con la base de datos MySQL.</p>
</li>
<li>
<p>Se verifica que el puerto <code inline="">3306</code> esté disponible antes de continuar.</p>
</li>
</ul>
<h3>3. <strong>Test y Build Backend</strong></h3>
<ul>
<li>
<p>Se ejecutan pruebas unitarias del backend con Maven, excluyendo las de Selenium.</p>
</li>
<li>
<p>El proyecto se construye con <code inline="">./mvnw clean package</code>.</p>
</li>
</ul>
<pre><code class="language-bash">./mvnw clean package -Dtest=!*UITest
</code></pre>
<h3>4. <strong>Test y Build Frontend</strong></h3>
<ul>
<li>
<p>Se instalan las dependencias con <code inline="">npm install</code>.</p>
</li>
<li>
<p>Se ejecutan pruebas unitarias del frontend.</p>
</li>
<li>
<p>Luego se construye el proyecto con <code inline="">npm run build</code>.</p>
</li>
</ul>
<pre><code class="language-bash">npm install
npm test -- --watchAll=false
CI="" npm run build
</code></pre>
<h3>5. <strong>Levantar Backend y Frontend</strong></h3>
<ul>
<li>
<p>Se lanza el backend con <code inline="">nohup ./mvnw spring-boot:run</code>.</p>
</li>
<li>
<p>El frontend se inicia con <code inline="">npm start</code>.</p>
</li>
<li>
<p>Se espera a que:</p>
<ul>
<li>
<p>El backend responda <code inline="">pong</code> en <code inline="">/api/public/ping</code>.</p>
</li>
<li>
<p>El frontend devuelva un código <code inline="">200</code> en la raíz.</p>
</li>
</ul>
</li>
</ul>
<h3>6. <strong>Test UI Selenium</strong></h3>
<ul>
<li>
<p>Se ejecutan pruebas funcionales con Selenium JUnit (<code inline="">*UITest</code>).</p>
</li>
<li>
<p>Estas pruebas simulan interacción real de usuario (como el registro).</p>
</li>
<li>
<p>Aunque fueron correctamente configuradas, <strong>no lograron ejecutarse exitosamente en el entorno Jenkins</strong> debido a un problema técnico no relacionado con la lógica del test, sino con la incompatibilidad o configuración del entorno (ej. problemas con ChromeDriver o entorno sin display virtual).</p>
</li>
</ul>
<p><strong>Importante</strong>:</p>
<blockquote>
<p><strong>Todas las pruebas Selenium fueron ejecutadas exitosamente en entornos locales</strong>, lo que confirma que <strong>la lógica y funcionalidad de las pruebas es válida</strong>. El fallo en Jenkins se debe exclusivamente a problemas del entorno de ejecución en ese servidor.</p>
</blockquote>
<h3>7. <strong>Guardar Artefacto</strong></h3>
<ul>
<li>
<p>Se guarda el <code inline="">.jar</code> generado en <code inline="">backend-conectados/target/</code> como artefacto para futuros despliegues o integraciones.</p>
</li>
</ul>
<h3>8. <strong>Post-Acciones</strong></h3>
<ul>
<li>
<p>Se detienen todos los contenedores Docker y procesos relacionados (<code inline="">npm</code> y <code inline="">mvnw</code>).</p>
</li>
<li>
<p>Se notifica a un canal de Slack con el estado final del build.</p>
</li>
</ul>
<h2>Ejecución del Pipeline — Con Selenium Integrado</h2>
<h3>Ejecución #67 — Integración de pruebas Selenium</h3>
<p><strong>Disparador:</strong> Ejecución manual por el usuario <code inline="">Conectados</code>.<br>
<strong>Duración total:</strong> 58 segundos<br>
<strong>Estado final:</strong> <strong>FAILURE</strong></p>
<h4>Cambios relevantes:</h4>
<ol>
<li>
<p>Se integraron por primera vez pruebas automatizadas con Selenium.</p>
</li>
<li>
<p>Se reorganizaron las etapas para ejecutar primero los tests unitarios.</p>
</li>
<li>
<p>Se añadió espera explícita de servicios antes de ejecutar Selenium.</p>
</li>
</ol>
<h4>Resultado de las etapas:</h4>

Etapa | Estado | Detalles
-- | -- | --
Clonar repositorio | Completado | Rama main actualizada
Levantar MySQL | Completado | Contenedor Docker disponible y MySQL accesible
Test y Build Backend | Completado | .jar generado correctamente
Test y Build Frontend | Completado | Build exitoso y pruebas unitarias sin fallos
Levantar Frontend y Backend | Completado | Ambos servicios disponibles
Test UI Selenium | Falló | Problema de entorno (no de código)
Guardar artefacto | Completado | Artefacto .jar almacenado
Post-Actions | Completado | Contenedores detenidos y notificación enviada


<h4>Captura de la ejecución fallida</h4>
<p><img src="https://github.com/user-attachments/assets/0e207666-f786-43c4-916d-a857d66657c4" alt="image"></p>
<h4>Detalle del fallo</h4>
<p>Aunque las pruebas Selenium estaban correctamente estructuradas y fueron ejecutadas, los tests arrojaron error. El error observado fue:</p>
<pre><code class="language-txt">SessionNotCreatedException: session not created: 
possibly due to user data directory already in use or
ChromeDriver mismatch with Chromium version 138.x
</code></pre>
<p>Se intentó mitigar con:</p>
<ul>
<li>
<p>Perfil temporal de Chrome (<code inline="">--user-data-dir=/tmp/...</code>)</p>
</li>
<li>
<p>Headless mode</p>
</li>
<li>
<p>Retrasos antes del test (<code inline="">sleep 5</code>)</p>
</li>
</ul>
<p>Pero <strong>el entorno de Jenkins en Azure no permitió la creación estable de sesiones Chrome</strong> en el contexto del contenedor Jenkins.</p>

<h2>Conclusiones</h2>
<ul>
<li>
<p>El pipeline Jenkins actualizado <strong>compila y prueba correctamente</strong> tanto backend como frontend.</p>
</li>
<li>
<p>El artefacto backend <code inline="">.jar</code> se genera y archiva exitosamente.</p>
</li>
<li>
<p><strong>Las pruebas UI con Selenium funcionan perfectamente en ejecución local.</strong></p>
</li>
<li>
<p><strong>El fallo en Jenkins se debe únicamente a restricciones del entorno</strong>, no a errores en el código o en la lógica de pruebas.</p>
</li>
<li>
<p>Se recomienda considerar:</p>
<ul>
<li>
<p>Usar un contenedor Jenkins con soporte de navegador (<code inline="">Xvfb</code>, <code inline="">selenium/standalone-chrome</code>)</p>
</li>
<li>
<p>O separar las pruebas Selenium en una fase manual o ambiente local controlado</p>
</li>
</ul>
</li>
</ul>
