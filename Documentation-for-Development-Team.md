<html><head></head><body><h1>Manual de Desarrollo — Supply Chain MVP</h1>
<blockquote>
<p>Repositorio: <code>git@github.com:Dalev10/ZARA-code-factory.git</code>
Última actualización: ver historial de esta página en la wiki.</p>
</blockquote>
<hr>
<h2>1. Propósito de este documento</h2>
<p>Este manual es la referencia única para cualquier persona que se una al desarrollo del proyecto. Cubre <strong>por qué</strong> se tomó cada decisión de arquitectura e infraestructura (no solo el "cómo"), para que el equipo pueda extender el sistema de forma consistente en vez de improvisar sobre la marcha. Si una decisión documentada aquí ya no tiene sentido para un cambio que vas a hacer, primero discútelo con el equipo y actualiza este manual — no lo ignores en silencio.</p>
<hr>
<h2>2. Visión general del proyecto</h2>
<p>Sistema de planificación de cadena de suministro retail (MVP): gestiona catálogo de producto, inventario multi-ubicación, ventas y demanda perdida en punto físico, reposición (recomendación + aprobación), órdenes de reabastecimiento, despacho y envío entre Centros de Distribución (CD) y tiendas.</p>
<p><strong>Topología del dominio:</strong></p>
<pre><code>CD (múltiples)  &lt;--&gt;  Bodega_Tienda  &lt;--&gt;  Almacén
</code></pre>
<p><code>Bodega_Tienda</code> se comunica directamente con CD, desacoplada de la lógica interna del Almacén. El inventario se modela con cinco estados por ubicación (nodo): <em>a la mano</em>, <em>disponible para uso</em>, <em>entrante</em>, <em>saliente</em> y <em>pronosticado</em>.</p>
<hr>
<h2>3. Arquitectura del sistema</h2>
<h3>3.1 Estilo arquitectónico</h3>
<p><strong>Monolito modular con arquitectura hexagonal (Puertos y Adaptadores) por módulo</strong>, expuesto vía API REST.</p>
<ul>
<li>Un único desplegable (un <code>pom.xml</code>, un <code>Dockerfile</code>).</li>
<li>Internamente dividido en módulos con fronteras estrictas: <code>identity</code>, <code>catalogo</code>, <code>inventario</code>, <code>ventas</code>, <code>reposicion</code>, <code>logistica</code>, más un módulo transversal <code>shared</code>.</li>
<li>Cada módulo sigue el patrón Puertos y Adaptadores: dominio en el centro, casos de uso alrededor, adaptadores (REST, persistencia) en el borde.</li>
</ul>
<h3>3.2 Por qué este estilo y no otro</h3>
<p><strong>Por qué no microservicios:</strong> el baseline de rendimiento del proyecto (200 solicitudes/minuto) es una carga trivial para una sola instancia. Adoptar microservicios pagaría el costo de un sistema distribuido (latencia entre servicios, consistencia eventual, orquestación) sin evidencia de que ese problema exista. Contradice el principio rector de este proyecto: <strong>decidir con evidencia, no por anticipación</strong>.</p>
<p><strong>Por qué no un monolito sin fronteras internas:</strong> violaría el requisito de mantenibilidad (responsabilidades claras, modularidad) y desaprovecharía la delimitación de silos ya hecha en el modelo de datos.</p>
<p><strong>Regla no negociable:</strong> ningún módulo accede directamente a las tablas o entidades JPA de otro módulo. La comunicación entre módulos ocurre siempre a través de interfaces de aplicación (<code>application/port/*</code>), aunque compartan el mismo proceso y la misma base de datos física. Esto es lo que permite, si la evidencia lo justifica en el futuro, extraer un módulo a un servicio independiente sin reescribir su lógica de negocio.</p>
<blockquote>
<p><strong>Riesgo conocido:</strong> esta regla depende de que el equipo la respete en cada Pull Request — no hay una herramienta automática que la fuerce todavía (ver sección 7).</p>
</blockquote>
<h3>3.3 Estructura de cada módulo</h3>
<pre><code>&lt;modulo&gt;/
├── domain/
│   ├── model/          # Entidades y objetos de valor puros, sin dependencias de framework
│   └── exception/       # Excepciones de negocio propias del módulo
├── application/
│   ├── port/in/         # Casos de uso que el módulo expone
│   ├── port/out/        # Lo que el módulo necesita de la infraestructura
│   └── service/         # Implementación de los casos de uso
└── infrastructure/
    └── adapter/
        ├── in/web/              # Controladores REST + DTOs
        └── out/persistence/     # Entidades JPA, repositorios, mappers, adaptadores
</code></pre>
<h3>3.4 Requisitos no funcionales — resumen de cómo se resuelven</h3>

NFR | Cómo se resuelve
-- | --
Escalabilidad | Capa API sin estado (tokens, no sesiones); bloqueo optimista en Inventario (columna version); escalamiento horizontal de la app primero, vertical de la BD después; sin Kubernetes hasta que haya evidencia de que se necesita
Rendimiento | Baseline de 200 rpm / ≤30s es un piso, no un objetivo; SLOs por operación definidos aparte (ver informe de arquitectura); pruebas de carga con percentiles p95/p99, no promedios
Disponibilidad | Objetivo 99,5 % para el MVP (99,9 % exige redundancia no justificada todavía); acompañado de monitoreo básico y runbook de incidentes
Mantenibilidad | Hexagonal por módulo; reglas de negocio parametrizables como datos (Umbral_Reposicion_Interna, Tienda_CD_Prioridad), no como código; pirámide de pruebas (ver 3.9)
Interoperabilidad | Contrato REST versionado por URI (/api/v1/...), solo cuando hay cambio incompatible; bajo acoplamiento garantizado por el diseño hexagonal
Usabilidad/Accesibilidad | Responsabilidad mayoritaria del frontend; el backend aporta mensajes de error comprensibles y contratos consistentes
Trazabilidad | Identificador de correlación por solicitud; logging estructurado; cada HU referenciada en commits/PRs; auditoría de transiciones de estado en Orden_Reabastecimiento y Recomendacion


<p><strong>Nota importante sobre nombres de dependencias:</strong> en Spring Boot 4.x, el starter web se renombró de <code>spring-boot-starter-web</code> a <code>spring-boot-starter-webmvc</code>, y cada starter principal trae un starter <code>-test</code> compañero (<code>spring-boot-starter-webmvc-test</code>, <code>spring-boot-starter-data-jpa-test</code>). No uses de memoria los nombres de Spring Boot 2.x/3.x al agregar dependencias nuevas — verifica contra la documentación de migración a 4.x.</p>
<h3>4.2 Coordenadas del proyecto</h3>
<ul>
<li><code>groupId</code>: <code>com.codefactory.supplychain</code></li>
<li><code>artifactId</code>: <code>supply-chain-mvp</code></li>
<li>Paquete raíz: <code>com.codefactory.supplychain</code></li>
</ul>
<h3>4.3 Base de datos y migraciones (Flyway)</h3>
<p>El esquema se gestiona <strong>exclusivamente con Flyway</strong>. <code>spring.jpa.hibernate.ddl-auto</code> está fijado en <code>validate</code>: Hibernate verifica que las entidades coincidan con lo que Flyway ya aplicó, pero <strong>nunca modifica el esquema por su cuenta</strong>.</p>
<p>Reglas no negociables:</p>
<ol>
<li>Las migraciones viven en <code>src/main/resources/db/migration/</code>, nombradas <code>V&lt;numero&gt;__descripcion.sql</code>.</li>
<li><strong>Una migración ya aplicada nunca se edita.</strong> Flyway calcula un checksum de cada script; si alguien modifica un archivo ya ejecutado, la aplicación falla al arrancar en vez de aplicar el cambio en silencio. Cualquier corrección se hace con una migración <strong>nueva</strong>.</li>
<li>El esquema del módulo <code>identity</code> (usuarios/autenticación) todavía no existe — se agregará en una migración futura cuando ese módulo se diseñe en detalle. No mezclar tablas de negocio con tablas de identidad en la misma migración.</li>
</ol>
<h3>4.4 Variables de entorno</h3>
<p>Las credenciales <strong>no viven en <code>docker-compose.yml</code></strong>. El flujo es:</p>
<ol>
<li><code>.env.example</code> (versionado, sin valores reales) documenta qué variables existen.</li>
<li>Cada desarrollador copia <code>.env.example</code> a <code>.env</code> (<code>cp .env.example .env</code>) y completa sus propios valores locales.</li>
<li><code>.env</code> está en <code>.gitignore</code> — <strong>nunca se commitea</strong>.</li>
<li><code>docker-compose.yml</code> referencia las variables con <code>${NOMBRE_VARIABLE}</code>, que Docker Compose sustituye automáticamente desde <code>.env</code> al momento de leer el archivo.</li>
</ol>
<blockquote>
<p><strong>Límite honesto de este enfoque:</strong> un <code>.env</code> local saca las credenciales del código fuente versionado, pero <strong>no es gestión de secretos real</strong> (no hay cifrado, rotación ni auditoría). Es el estándar correcto para desarrollo local de un MVP — no para un ambiente productivo. Si el proyecto avanza más allá de esta fase, esto debe migrar a un gestor de secretos real.</p>
</blockquote>
<h3>4.5 Docker Compose</h3>
<p>Dos servicios: <code>db</code> (PostgreSQL) y <code>api</code> (el monolito). El servicio <code>db</code> tiene un <strong>healthcheck</strong> (<code>pg_isready</code>) y <code>api</code> depende de él con <code>condition: service_healthy</code> — <strong>no basta con que el contenedor de Postgres arranque, hay que esperar a que acepte conexiones realmente</strong>, o la API falla de forma intermitente en máquinas más lentas o en CI.</p>
<h3>4.6 Integración continua (GitHub Actions)</h3>
<p>Workflow en <code>.github/workflows/ci.yml</code>, disparado en cada Pull Request y push hacia <code>main</code> o <code>develop</code>. Corre <code>./mvnw -B clean verify</code> sobre JDK 21. <strong>No levanta una base de datos Postgres en el pipeline todavía</strong> — mientras no existan pruebas que arranquen el contexto completo de Spring (lo cual dispararía Flyway y necesitaría una base real), esto es suficiente. El día que se agregue la primera prueba de integración real, este workflow debe extenderse con un servicio <code>postgres</code> antes de que esa prueba pueda pasar en CI.</p>
<hr>
<h2>5. Cómo clonar y levantar el proyecto</h2>
<ol>
<li>Verifica que tienes instalado Git y JDK 21 activo (<code>java -version</code>).</li>
<li>Clona el repositorio: <code>git clone git@github.com:Dalev10/ZARA-code-factory.git</code></li>
<li>Entra a la carpeta clonada.</li>
<li>Genera el Maven Wrapper (una sola vez, requiere Maven instalado localmente): <code>mvn -N io.takari:maven:wrapper -Dmaven=3.9.9</code></li>
<li>Crea tu archivo de variables de entorno: <code>cp .env.example .env</code>, y completa los valores reales dentro de <code>.env</code>.</li>
<li>Levanta el stack completo: <code>docker compose up --build</code></li>
<li>Verifica en otra terminal: <code>docker compose ps</code> (ambos servicios corriendo; <code>db</code> debe mostrar "healthy"), y en los logs de <code>api</code> busca la línea <code>Started SupplyChainMvpApplication</code>.</li>
<li>(Opcional) Conéctate a la base con tu cliente preferido (pgAdmin4, DBeaver, <code>psql</code>) usando <code>localhost:5432</code> y las credenciales de tu <code>.env</code>, y confirma que ves las tablas creadas por la migración <code>V1</code>.</li>
</ol>
<blockquote>
<p><strong>Problema conocido a evitar:</strong> si descomprimes un <code>.zip</code> del proyecto con una herramienta que crea una carpeta contenedora extra, vas a terminar con <code>pom.xml</code> un nivel más abajo de donde debería estar, y todo funcionará en tu máquina pero fallará en CI ("no POM in this directory"). Verifica siempre con <code>git ls-files | grep pom.xml</code> que la ruta impresa sea exactamente <code>pom.xml</code>, sin ninguna carpeta antes.</p>
</blockquote>
<hr>
<h2>6. Flujo de trabajo con Git y GitHub</h2>
<h3>6.1 Estrategia de ramas</h3>
<ul>
<li><strong><code>main</code></strong>: rama estable. Solo recibe merges desde <code>develop</code> (releases).</li>
<li><strong><code>develop</code></strong>: rama de integración. Rama por defecto del repositorio — todo Pull Request nuevo apunta aquí salvo que sea explícitamente un release hacia <code>main</code>.</li>
<li><strong><code>feature/*</code></strong>: una rama por historia de usuario o unidad de trabajo de negocio, creada desde <code>develop</code>, fusionada de vuelta a <code>develop</code>.</li>
<li><strong><code>chore/*</code></strong>: para trabajo que no corresponde a una HU de negocio (infraestructura, configuración, tooling) — mismo flujo que <code>feature/*</code>, distinto prefijo para que el historial sea honesto sobre qué tipo de cambio fue.</li>
</ul>
<h3>6.2 Convención de nombres de rama</h3>
<p><code>feature/HU-XX-descripcion-corta</code> (ej. <code>feature/HU-15-registrar-producto</code>) para trabajo de negocio referenciado a una historia de usuario del backlog, o <code>chore/descripcion-corta</code> (ej. <code>chore/gestion-variables-entorno</code>) para todo lo demás. Nombres en minúsculas, separados por guiones, sin espacios ni tildes.</p>
<h3>6.3 Convención de mensajes de commit</h3>
<p>Prefijo por tipo de cambio, seguido de una descripción breve en español:</p>
<ul>
<li><code>feat(modulo): ...</code> — funcionalidad nueva de negocio</li>
<li><code>fix(modulo): ...</code> — corrección de un defecto</li>
<li><code>chore(area): ...</code> — infraestructura, configuración, tooling</li>
<li><code>docs: ...</code> — cambios de documentación</li>
</ul>
<h3>6.4 Protección de ramas — qué está bloqueado y por qué</h3>
<p><code>main</code> y <code>develop</code> tienen configurado:</p>
<ul>
<li><strong>Pull Request obligatorio</strong> — nadie (ni siquiera el administrador del repositorio) puede pushear directo a estas ramas.</li>
<li><strong>Check de CI obligatorio</strong> ("Build y verificación (JDK 21)") — el PR no se puede fusionar si el build falla.</li>
<li><strong>Sin aprobación humana obligatoria</strong> — GitHub no permite que el autor de un PR apruebe su propio PR, así que para un equipo pequeño exigir aprobación formal generaría un bloqueo sin salida. El gate real de calidad es el CI, no una aprobación.</li>
<li><strong>Rama actualizada obligatoria antes de fusionar</strong> — evita fusionar un PR basado en una versión vieja de la rama destino.</li>
</ul>
<h3>6.5 Flujo completo, de una tarea a <code>develop</code></h3>
<ol>
<li><code>git checkout develop &amp;&amp; git pull origin develop</code></li>
<li><code>git checkout -b feature/HU-XX-descripcion</code> (o <code>chore/descripcion</code>)</li>
<li>Trabajar, commitear con la convención de la sección 6.3.</li>
<li><code>git push -u origin feature/HU-XX-descripcion</code></li>
<li>Abrir Pull Request hacia <code>develop</code> en GitHub.</li>
<li>Esperar a que el check de CI quede en verde.</li>
<li>Fusionar el PR (no requiere aprobación de nadie más, pero el CI en verde es obligatorio).</li>
<li>Borrar la rama <code>feature/*</code>/<code>chore/*</code> una vez fusionada (mantiene el repositorio limpio).</li>
</ol>
<h3>6.6 Si el CI falla en tu PR</h3>
<ol>
<li>Entra a la pestaña "Actions" del PR y lee el log completo del job que falló — no asumas la causa antes de leerlo.</li>
<li>Corrige en tu rama local, valida con <code>./mvnw clean verify</code> <strong>desde la raíz del repositorio</strong> antes de volver a pushear.</li>
<li>Push nuevamente a la misma rama (<code>git push</code>) — el mismo PR se actualiza automáticamente, no hace falta abrir uno nuevo.</li>
</ol>
<hr>
<h2>7. Deuda técnica y pendientes conocidos</h2>
<p>Transparencia deliberada — esto no es lo que "falta documentar", es lo que <strong>falta construir</strong>:</p>
<ul>
<li><strong>Seguridad</strong>: sin JWT ni RBAC implementados todavía (diseño en 3.6, código pendiente).</li>
<li><strong>Manejo de errores</strong>: sin <code>GlobalExceptionHandler</code> ni formato RFC 7807 implementados todavía (diseño en 3.7, código pendiente).</li>
<li><strong>Pruebas automatizadas</strong>: no existen todavía más allá del scaffold — la pirámide de la sección 3.9 es el objetivo, no el estado actual.</li>
<li><strong>Monitoreo/Actuator</strong>: no hay endpoint de salud (<code>/actuator/health</code>) todavía, relevante para el NFR de Disponibilidad.</li>
<li><strong>Linter de arquitectura</strong>: la regla de "ningún módulo accede a la persistencia de otro módulo" (sección 3.2) depende hoy de la disciplina en revisión de PRs, no de una herramienta automática.</li>
<li><strong>CI sin base de datos real</strong>: ver 4.6 — se debe extender cuando existan pruebas de integración.</li>
<li><strong>Esquema de <code>identity</code></strong>: no existe todavía en las migraciones de Flyway.</li>
</ul>
<hr>
<h2>8. Preguntas frecuentes</h2>
<p><strong>¿Por qué Spring Boot 4.x y no 3.x, si en muchos tutoriales todavía aparece <code>spring-boot-starter-web</code>?</strong>
Porque toda la línea 3.x ya está fuera de soporte activo (EOL junio 2026). En Boot 4.x ese starter se renombró a <code>spring-boot-starter-webmvc</code> — no es un error si lo ves distinto a lo que enseña un tutorial viejo.</p>
<p><strong>¿Puedo pushear un cambio pequeño directo a <code>develop</code> "porque es solo una línea"?</strong>
No. La protección de rama lo va a rechazar de todas formas — siempre rama + PR, sin excepción, sin importar el tamaño del cambio.</p>
<p><strong>¿Por qué el esquema de la base de datos no se actualiza solo cuando cambio una entidad?</strong>
Porque <code>ddl-auto</code> está en <code>validate</code>, no en <code>update</code> (ver 4.3). Cualquier cambio de esquema requiere una migración de Flyway nueva, escrita a mano.</p>
<p><strong>Clono el proyecto, corro <code>docker compose up --build</code> y falla apenas arranca.</strong>
Verifica primero que creaste tu <code>.env</code> (<code>cp .env.example .env</code>) y completaste los valores — sin eso, las variables quedan vacías. Si eso no es el problema, revisa que <code>pom.xml</code> esté exactamente en la raíz del repositorio (ver advertencia en la sección 5).</p></body></html>