# 7.4. Continuous Monitoring

El monitoreo continuo permite saber, mientras el sistema está en ejecución, si la API responde, qué tan rápido lo hace y cuántos recursos consume, y avisar al equipo cuando algo se sale de lo esperado. En SafeStep se implementa con el conjunto de herramientas del material del curso (semana 13): **Spring Boot Actuator** y **Micrometer** dentro del backend publican las métricas, **Prometheus** las recolecta, **Grafana** las muestra en dashboards, **Alertmanager** decide a quién y cómo se avisa, y un canal de **Discord** recibe las notificaciones. Todo el conjunto se levanta con Docker Compose desde la carpeta `monitoring/` del repositorio `safestept-backend`, junto a la pila de la aplicación (7.2.1) y a la de integración continua (7.1).

El monitoreo y la observabilidad necesitan una aplicación en ejecución a la cual observar: Prometheus y Grafana no producen datos por sí solos, solo leen y muestran los que la API emite. Por eso el primer paso fue instrumentar el backend y los siguientes, construir las etapas que reciben esos datos. Las pruebas de este apartado se ejecutaron el 24 de noviembre de 2026 sobre la rama `feature/continuous-monitoring` del backend.

## 7.4.1. Tools and Practices

**Herramientas**

| Herramienta | Versión | Rol en el monitoreo |
|-------------|---------|---------------------|
| Spring Boot Actuator | Spring Boot 4.0.6 | Publica el estado de salud (`health`), la información (`info`) y las métricas del backend |
| Micrometer + registro Prometheus | `micrometer-registry-prometheus` (gestionada por Spring Boot) | Convierte las métricas al formato de texto que Prometheus sabe leer y las etiqueta con el nombre de la aplicación |
| Prometheus | 3.5.0 | Recolecta (*scrape*) las métricas cada 15 s, las almacena como series de tiempo (retención de 15 días) y evalúa las reglas de alerta |
| Alertmanager | 0.28.1 | Agrupa las alertas, evita duplicados y las envía al canal de notificación |
| Grafana | 12.1.0 | Muestra las métricas en dashboards cargados desde archivos |
| Discord (webhook) | — | Canal donde el equipo recibe las alertas y los avisos de resolución |
| `promtool` | incluida en la imagen de Prometheus | Valida las reglas y ejecuta sus pruebas unitarias |
| Docker y Docker Compose | 29 | Ejecutan Prometheus, Alertmanager y Grafana como contenedores (`monitoring/docker-compose.yml`) |

**Prácticas**

1. **Modelo de extracción (*pull*).** La API no envía datos a nadie: expone un endpoint y Prometheus lo consulta cada 15 s. Si la API deja de responder, Prometheus lo detecta porque la consulta falla (métrica `up = 0`), sin que la aplicación tenga que avisar de su propia caída.
2. **Superficie mínima.** Solo se exponen `health`, `info` y `prometheus`. Ningún otro endpoint de Actuator (`env`, `beans`, `heapdump`) está disponible.
3. **Puerto de gestión separado.** Las métricas salen por el puerto `8093`, distinto del puerto público de la API (`8092`). En Docker solo se publica en `127.0.0.1` y Prometheus lo alcanza por la red interna; en Render solo se publica `PORT`, de modo que las métricas no quedan expuestas en internet.
4. **Configuración como código.** La fuente de datos y los dashboards de Grafana, las reglas de alerta y la configuración de Alertmanager son archivos versionados: levantar el entorno en otra máquina no requiere configurar nada a mano.
5. **Versiones fijadas.** Las imágenes de Prometheus, Alertmanager y Grafana usan una versión explícita, no `latest`, para que el entorno sea reproducible.
6. **Secretos fuera del repositorio.** La contraseña de Grafana y la URL del webhook de Discord viven en `monitoring/.env`, que Git ignora. Alertmanager recibe el webhook como un secreto de Docker (un archivo en `/run/secrets`), no dentro de la imagen ni del YAML.
7. **Alertas con duración y con tráfico mínimo.** Una regla solo dispara si la condición se mantiene durante un tiempo (`for`), y las de errores y latencia exigen un mínimo de 20 peticiones en 5 minutos para no alertar por un solo fallo en una aplicación con poco tráfico.
8. **Las reglas de alerta se prueban como cualquier otro código.** Cada regla tiene pruebas unitarias con `promtool` (7.4.3) y se comprobó con una caída real de la API.
9. **Avisar también la resolución.** Alertmanager envía un mensaje cuando el problema termina, para que el equipo no tenga que verificarlo a mano.

**Diferencias con la guía del curso**

La guía de monitoreo de la clase sirvió de base; estos son los cambios que se hicieron al aplicarla a SafeStep y la razón de cada uno.

| Guía del curso | En SafeStep | Razón |
|----------------|-------------|-------|
| Agregar `management.metrics.web.server.request.autotime.enabled=true` | No se usa | La propiedad no existe en Spring Boot 3 ni 4 (en clase aparecía como obsoleta y se eliminó); las métricas HTTP ya vienen activas |
| Permitir sin autenticación todo `/actuator/**` | Solo `health`, `info` y `prometheus`, y solo por el puerto de gestión | Permitir todo el actuator en Render expondría información sensible en internet |
| Prometheus y Grafana en `latest`, configurados con clics | Versiones fijas y configuración por archivos | Reproducibilidad: no depende de pasos manuales |
| Contraseña inicial `admin/admin` de Grafana | Contraseña propia en `monitoring/.env` | Evitar una credencial conocida |
| Importar el dashboard 10280 (Spring Boot 2.1 Statistics) | Dashboard 4701 (JVM / Micrometer) y un dashboard propio | De los 35 paneles del 10280 solo 22 encontraron datos con las métricas actuales, por estar hecho para Spring Boot 2.1; en el 4701 lo hicieron 24 de 27 |
| `prometheus.yml` apuntando a `app-learning:8091` | Apunta a `safestep-api:8093` | Nombre y puerto de gestión del contenedor de SafeStep |
| Una sola etapa: Prometheus y Grafana | Se añaden las etapas de alerta y notificación (Alertmanager y Discord) | El enunciado pide los componentes de alerta y notificación (7.4.3 y 7.4.4), que la guía no cubre |

**Puesta en marcha**

Con Docker Desktop en ejecución. En PowerShell, dentro de `safestept-backend`, se levanta la aplicación (crea la red `safestep_default` y el contenedor `safestep-api`):

```powershell
docker compose up -d --build
```

Después, en la carpeta `safestept-backend\monitoring`, tras copiar `.env.example` a `.env` y completar `GRAFANA_ADMIN_PASSWORD` y `DISCORD_WEBHOOK_URL`:

```powershell
docker compose up -d
```

Prometheus queda en <http://localhost:9090>, Alertmanager en <http://localhost:9093> y Grafana en <http://localhost:3000>.

## 7.4.2. Monitoring Pipeline Components

El flujo de monitoreo tiene cinco etapas, desde la aplicación hasta el dashboard:

```
safestep-api (Actuator + Micrometer)
   │  endpoint /actuator/prometheus, puerto de gestión 8093 (red interna de Docker)
   ▼
Prometheus :9090  ── recolecta cada 15 s, almacena 15 días, evalúa reglas
   │                                   │
   ▼                                   ▼
Grafana :3000                     Alertmanager :9093 ──► Discord  (7.4.3 y 7.4.4)
(dashboards)
```

| # | Etapa | Componente | Qué hace | Configuración |
|---|-------|------------|----------|---------------|
| 1 | Instrumentación | Actuator + Micrometer, dentro del backend | Mide la JVM (memoria, CPU, hilos), las peticiones HTTP (cantidad, estado y latencia por ruta) y el pool de conexiones a la base de datos (HikariCP) | `pom.xml` y `application.properties` |
| 2 | Exposición | Endpoint `/actuator/prometheus` | Publica las métricas en formato de texto por el puerto de gestión `8093` | `management.server.port`, `management.endpoints.web.exposure.include` |
| 3 | Recolección | Prometheus, job `safestep-api` | Consulta el endpoint cada 15 s | `monitoring/prometheus/prometheus.yml` |
| 4 | Almacenamiento | Base de series de tiempo de Prometheus | Guarda las métricas 15 días en un volumen de Docker | `--storage.tsdb.retention.time=15d` |
| 5 | Visualización | Grafana | Consulta a Prometheus y dibuja los dashboards | `monitoring/grafana/provisioning/` y `monitoring/grafana/dashboards/` |

**Instrumentación del backend**

Se agregaron al `pom.xml` las dependencias `spring-boot-starter-actuator` y `micrometer-registry-prometheus`. En `application.properties`:

```properties
management.server.port=${MANAGEMENT_PORT:8093}
management.endpoints.web.exposure.include=health,info,prometheus
management.endpoint.health.show-details=never
management.metrics.tags.application=safestep-api
management.metrics.distribution.percentiles-histogram.http.server.requests=true
```

La etiqueta `application` identifica a la API en todas las métricas, y el histograma de latencia permite calcular percentiles (como el p95) en Prometheus. La cadena de seguridad de Spring (`WebSecurityConfiguration`) permite sin autenticación únicamente esos tres endpoints, mediante `EndpointRequest.to("health", "info", "prometheus")`, que solo los reconoce en el puerto de gestión. Los demás endpoints de la API siguen exigiendo el token. Si Prometheus pidiera las métricas por el puerto público, la respuesta sería 401 o 404.

**Métricas utilizadas**

| Métrica | Qué indica | Uso |
|---------|------------|-----|
| `up{job="safestep-api"}` | 1 si Prometheus pudo leer la API, 0 si no | Disponibilidad; alerta `SafeStepApiDown` |
| `http_server_requests_seconds_count` y `_bucket` | Peticiones atendidas y su latencia por ruta, método y estado HTTP | Tráfico, errores 5xx y 4xx, latencia p95 |
| `jvm_memory_used_bytes` y `jvm_memory_max_bytes` | Memoria de la JVM en uso y su máximo | Porcentaje de heap usado |
| `hikaricp_connections_active`, `_idle`, `_pending` y `_max` | Conexiones a PostgreSQL activas, libres, en espera y máximas | Saturación del pool de conexiones |
| `process_cpu_usage` y `system_cpu_usage` | CPU del proceso y del sistema | Consumo de procesador |

**Dashboards**

Grafana carga al arrancar la fuente de datos `Prometheus` y los dashboards desde archivos, de modo que aparecen sin configurar nada. Hay dos:

- **SafeStep API** (propio, 10 paneles), que se abre al entrar a Grafana:

  | Panel | Qué muestra |
  |-------|-------------|
  | API disponible | `UP` o `DOWN` |
  | Peticiones por segundo | Tráfico total de la API (sin `/actuator`) |
  | Errores 5xx (%) | Proporción de respuestas con error del servidor |
  | Latencia p95 | Tiempo dentro del cual responde el 95 % de las peticiones |
  | Peticiones por segundo por endpoint | Tráfico separado por método y ruta |
  | Respuestas con error por segundo | Errores 5xx y 4xx |
  | Latencia p95 por endpoint | Latencia de cada ruta |
  | Memoria heap usada | Porcentaje del heap de la JVM |
  | Conexiones a la base de datos (HikariCP) | Activas, libres, en espera y máximo |
  | Uso de CPU del proceso | CPU del proceso y del sistema |

- **JVM (Micrometer)** (dashboard 4701 de la comunidad de Grafana): detalle de memoria, hilos, recolector de basura y descriptores de archivo. Se adaptó para la versión actual de Grafana: los cuatro indicadores iniciales (tiempo en ejecución, hora de inicio y memoria heap y no heap usada) usaban un formato antiguo que no mostraba valor y se reemplazaron por paneles actuales.

Tres paneles del 4701 no muestran datos por razones propias de la aplicación: *Errors* queda vacío mientras la API no devuelva errores 5xx, *Utilisation* necesita métricas de los hilos de Tomcat que Spring Boot no publica por defecto y *JVM Process Memory* usa métricas que Micrometer no emite.

<div align="center">
  <img src="../../assets/images/chapter-7/prometheus-targets.png" alt="Targets de Prometheus en estado UP" width="760"/>
  <p><i><b>Figura 7.4.1.</b> Estado de los targets en Prometheus (<i>Status → Target health</i>): el job <code>safestep-api</code> y el propio Prometheus en estado UP. <b>Fuente</b>: Elaboración propia</i></p>
</div>

<div align="center">
  <img src="../../assets/images/chapter-7/grafana-safestep-api.png" alt="Dashboard SafeStep API en Grafana" width="900"/>
  <p><i><b>Figura 7.4.2.</b> Dashboard <i>SafeStep API</i> en Grafana durante oleadas de tráfico de carga generado con un script contra la API local (últimos 15 minutos): disponibilidad, peticiones por segundo y por endpoint, errores 5xx (0), respuestas 4xx provocadas por el propio script, latencia p95 (más alta en el registro y el inicio de sesión, por el cifrado BCrypt), memoria heap, conexiones a la base de datos y CPU. <b>Fuente</b>: Elaboración propia</i></p>
</div>

<div align="center">
  <img src="../../assets/images/chapter-7/grafana-jvm-micrometer.png" alt="Dashboard JVM Micrometer en Grafana" width="900"/>
  <p><i><b>Figura 7.4.3.</b> Dashboard <i>JVM (Micrometer)</i> filtrado por la aplicación <code>safestep-api</code> y la instancia <code>safestep-api:8093</code>, durante las mismas condiciones de carga (últimos 15 minutos): tasa de peticiones, errores 5xx (0), duración, memoria, CPU, hilos, descriptores de archivo y eventos de registro. <b>Fuente</b>: Elaboración propia</i></p>
</div>

**Verificación**

- Se agregaron cinco pruebas de integración (`MonitoringEndpointsIntegrationTest`): el endpoint de Prometheus publica métricas de la JVM con la etiqueta `application`, cuenta las peticiones HTTP, `health` responde `UP` sin mostrar detalles, `env`, `beans` y `heapdump` no son accesibles y el puerto público no sirve métricas. La batería pasó de 260 a **265 pruebas sin fallos** y la cobertura de JaCoCo se mantuvo en 93.9 % (umbral de 80 %).
- Ejecutando la aplicación en Docker, `/actuator/prometheus` responde 200 en el puerto de gestión y 401 en el puerto público (`8092`), y Prometheus marca el target `safestep-api` en estado UP.

## 7.4.3. Alerting Pipeline Components

Prometheus evalúa cada 15 s las reglas de `monitoring/prometheus/alerts.yml`. Una alerta pasa por tres estados: **inactive** (la condición no se cumple), **pending** (se cumple, pero todavía no durante el tiempo exigido por `for`) y **firing** (se cumple de forma sostenida y se envía a Alertmanager, 7.4.4). Exigir una duración evita alertar por picos momentáneos.

**Reglas de alerta**

| Alerta | Condición | `for` | Severidad | Por qué ese umbral |
|--------|-----------|-------|-----------|--------------------|
| `SafeStepApiDown` | `up{job="safestep-api"} == 0` | 1 min | critical | Un minuto cubre un reinicio normal sin ocultar una caída real |
| `SafeStepHighErrorRate` | Más del 5 % de las peticiones de los últimos 5 min terminan en 5xx, con al menos 20 peticiones | 5 min | critical | Un 5 % sostenido ya afecta a los usuarios; el mínimo de 20 peticiones evita alertar por un solo error en una aplicación con poco tráfico |
| `SafeStepHighLatencyP95` | El p95 de la latencia supera 1 s en los últimos 5 min, con al menos 20 peticiones | 5 min | warning | Superar un segundo hace que la aplicación se perciba lenta |
| `SafeStepHeapUsageHigh` | El heap usado supera el 85 % de su máximo | 10 min | warning | Cerca del límite hay riesgo de `OutOfMemoryError` y de pausas largas del recolector de basura; 10 min descartan picos |
| `SafeStepDbPoolSaturated` | Las conexiones activas son el 80 % o más del máximo del pool | 2 min | warning | Con el pool casi lleno, las nuevas peticiones empiezan a esperar una conexión |

Las alertas críticas indican un problema ya visible para el usuario; las `warning` anticipan un riesgo. Todas llevan las etiquetas `severity` y `service` y un resumen y una descripción en español con el valor medido. Por ejemplo, la regla de errores combina la proporción y el mínimo de tráfico:

```yaml
- alert: SafeStepHighErrorRate
  expr: |
    (
      sum(rate(http_server_requests_seconds_count{application="safestep-api",uri!~"/actuator.*",status=~"5.."}[5m]))
      / sum(rate(http_server_requests_seconds_count{application="safestep-api",uri!~"/actuator.*"}[5m]))
    ) > 0.05
    and
    sum(increase(http_server_requests_seconds_count{application="safestep-api",uri!~"/actuator.*"}[5m])) >= 20
  for: 5m
  labels: { severity: critical, service: safestep-api }
```

**Validación de las reglas**

1. **Sintaxis.** `promtool check rules` reconoce las 5 reglas.
2. **Pruebas unitarias** (`monitoring/prometheus/tests/alerts_test.yml`, `promtool test rules`). Son 10 casos que alimentan series sintéticas y comprueban que cada alerta se dispara, o no, en el momento esperado: la caída de la API solo alerta pasado el minuto; un 16.7 % de errores sostenido alerta, pero un 50 % de errores entre muy pocas peticiones o un 1 % entre muchas no; respuestas lentas alertan y rápidas no; un heap al 90 % alerta tras 10 min (ignorando los pools sin máximo, que Micrometer informa como −1); y un pool al 90 % alerta, pero al 10 % no. Los 10 casos pasan.
3. **Comprobación de que las pruebas detectan errores.** Se debilitaron a propósito los umbrales de dos reglas (5 % → 50 % y 80 % → 95 %) y las pruebas correspondientes fallaron, lo que confirma que no aprueban cualquier cosa.
4. **Prueba real.** Se detuvo el contenedor de la API para observar el ciclo completo de `SafeStepApiDown`:

   | Tiempo desde la detención | Estado en Prometheus |
   |---------------------------|----------------------|
   | 0 a 20 s | Sin alerta (aún no falla la primera lectura) |
   | ~30 s | `pending` |
   | ~93 s | `firing` (cumplió el minuto exigido) |
   | Entre 40 y 50 s después de reiniciar la API | La alerta desaparece (resuelta) |

<div align="center">
  <img src="../../assets/images/chapter-7/promtool-test-reglas.png" alt="Pruebas unitarias de las reglas con promtool" width="760"/>
  <p><i><b>Figura 7.4.4.</b> Resultado de <code>promtool test rules</code>: las pruebas unitarias de las reglas de alerta pasan (<code>SUCCESS</code>). <b>Fuente</b>: Elaboración propia</i></p>
</div>

<div align="center">
  <img src="../../assets/images/chapter-7/prometheus-alertas-firing.png" alt="Alerta SafeStepApiDown en estado firing en Prometheus" width="760"/>
  <p><i><b>Figura 7.4.5.</b> Pantalla <i>Alerts</i> de Prometheus con <code>SafeStepApiDown</code> en estado <i>Firing</i> tras detener la API. <b>Fuente</b>: Elaboración propia</i></p>
</div>

## 7.4.4. Notification Pipeline Components

Prometheus decide **cuándo** hay una alerta; Alertmanager decide **a quién** se avisa, **cómo** y **cada cuánto**. Cuando una regla pasa a `firing`, Prometheus la envía a Alertmanager (`alertmanager:9093`), que la agrupa, aplica las reglas de enrutamiento e inhibición y la entrega al canal de Discord mediante un webhook. La configuración está en `monitoring/alertmanager/alertmanager.yml`.

**Enrutamiento**

| Parámetro | Valor | Efecto |
|-----------|-------|--------|
| `group_by` | `alertname`, `service` | Las alertas del mismo nombre y servicio viajan en un solo mensaje |
| `group_wait` | 30 s (10 s para las críticas) | Espera antes del primer mensaje para que lleguen juntas las alertas relacionadas |
| `group_interval` | 5 min (1 min para las críticas) | Tiempo mínimo entre mensajes sobre cambios de un mismo grupo; determina la rapidez del aviso de resolución |
| `repeat_interval` | 4 h (1 h para las críticas) | Recordatorio mientras la alerta sigue activa |
| `send_resolved` | `true` | También se avisa cuando el problema termina |

Las alertas con `severity="critical"` siguen una ruta propia, más rápida y con recordatorios más frecuentes, porque exigen atención inmediata.

**Inhibición.** Si `SafeStepApiDown` está activa, se suprimen el resto de las alertas del mismo servicio (errores, latencia, heap y pool): con la API caída no aportan nada y solo ocultarían la causa raíz.

**Canal y plantilla.** El receptor `discord` publica en el canal `#safe-stept-alertas` un mensaje con el título `[ALERTA]` o `[RESUELTA]` seguido del nombre de la regla, el resumen, la descripción con el valor medido, la severidad y el servicio. Discord colorea el mensaje en rojo cuando la alerta se dispara y en verde cuando se resuelve.

**Manejo del secreto.** La URL del webhook permite publicar en el canal a cualquiera que la tenga, por lo que no se guarda en el repositorio. Se define como `DISCORD_WEBHOOK_URL` en `monitoring/.env` (ignorado por Git), Docker Compose la entrega a Alertmanager como secreto (`/run/secrets/discord_webhook`) y la configuración la lee con `webhook_url_file`. Se comprobó que ningún commit contiene esa URL.

**Prueba de extremo a extremo.** Se detuvo la API y luego se volvió a iniciar, midiendo cuándo salía cada mensaje con el contador de envíos de Alertmanager:

| Evento | Tiempo | Resultado |
|--------|--------|-----------|
| Se detiene la API | 0 s | — |
| Mensaje `[ALERTA] SafeStepApiDown` en Discord | 89 s | Recibido |
| Se vuelve a iniciar la API | 0 s | — |
| Mensaje `[RESUELTA] SafeStepApiDown` en Discord | 58 s (la API tarda unos 35 s en arrancar) | Recibido |
| Notificaciones fallidas (`alertmanager_notifications_failed_total`) | — | 0 |

<div align="center">
  <img src="../../assets/images/chapter-7/alertmanager-alerta.png" alt="Alerta SafeStepApiDown activa en Alertmanager" width="760"/>
  <p><i><b>Figura 7.4.6.</b> Alertmanager con la alerta <code>SafeStepApiDown</code> activa, agrupada por nombre y servicio. <b>Fuente</b>: Elaboración propia</i></p>
</div>

<div align="center">
  <img src="../../assets/images/chapter-7/discord-alerta-resuelta.png" alt="Mensajes de alerta y resolución en Discord" width="640"/>
  <p><i><b>Figura 7.4.7.</b> Mensajes recibidos en el canal <code>#safe-stept-alertas</code>: <code>[ALERTA] SafeStepApiDown</code> (rojo) y <code>[RESUELTA] SafeStepApiDown</code> (verde). <b>Fuente</b>: Elaboración propia</i></p>
</div>

**Limitaciones del entorno actual**

- **Solo se monitorea el entorno local.** Prometheus, Alertmanager y Grafana se ejecutan en el equipo del desarrollador, junto a la API, que también corre en Docker. El backend de producción en Render no se monitorea: su plan gratuito se suspende tras unos 15 minutos sin tráfico, lo que generaría falsas alertas de caída, y exponer sus métricas en internet exigiría protegerlas con autenticación.
- **Solo métricas.** No se recolectan registros (*logs*) ni trazas distribuidas, de modo que las alertas indican que algo falla, pero el diagnóstico se hace revisando el log de la aplicación.
- **Un solo canal, sin escalamiento.** Todas las alertas llegan al mismo canal de Discord; no hay guardias ni un segundo canal si nadie responde.
- **Sin métricas de negocio.** Los dashboards miden la salud técnica de la API, no el comportamiento de los usuarios. Los datos de los experimentos del capítulo 8 se guardan en la base de datos de PostgreSQL y no en Prometheus, porque Prometheus guarda agregados que se reinician con la aplicación.
- **El frontend y la aplicación móvil no se monitorean.**
- **Jenkins no valida las reglas.** `promtool` se ejecuta a mano; no es una etapa del pipeline de 7.1.

**Mejoras previstas:** agregar al `Jenkinsfile` una etapa que ejecute `promtool check rules` y `promtool test rules`; habilitar las métricas de los hilos de Tomcat (`server.tomcat.mbeanregistry.enabled=true`) para completar el panel *Utilisation*; incorporar contadores de negocio (simulaciones completadas, cupones canjeados) si el análisis de resultados del capítulo 8 los necesita; y, si el producto se mantiene en producción, monitorear Render con una comprobación externa de disponibilidad y proteger el endpoint de métricas.
