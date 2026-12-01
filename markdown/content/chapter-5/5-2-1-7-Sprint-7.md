<br>
<br>

<div align="center">
    <img src="../../assets/images/chapter-5/capitulo-5.png" alt="Capitulo 5" />
</div>

<br>
<br>

# 5.2. Landing Page, Services & Applications Implementation.

### 5.2.1.7. Sprint 7

Este documento cuenta, igual que el del Sprint 6 y sin seguir la plantilla de los primeros Sprints, **todo lo que el equipo hizo entre el 11 y el 30 de noviembre de 2026**, es decir, desde el cierre del Sprint 6 hasta la fecha de esta versión del informe. No se usó un tablero de Trello: el trabajo se reconstruye a partir de los commits, de las pruebas y de las evidencias, que son las fuentes que se pueden comprobar. El detalle de las tareas de los experimentos, con sus horas y responsables, está en 8.3.3.1.

#### 5.2.1.7.1. Resumen en cifras

| Frente | Al cierre del Sprint 6 (10 de nov.) | Al cierre del Sprint 7 (30 de nov.) |
| --- | --- | --- |
| Monitoreo del servicio | No existía | Métricas con Actuator y Micrometer, Prometheus, Grafana y Alertmanager con aviso a Discord; **5 reglas de alerta** con 10 pruebas unitarias de `promtool` |
| Experimentos | 10 planificados y diseñados; **ninguno construido** | **3 construidos** (Q5, Q7 y Q1) en la aplicación web; resultados con datos **simulados** |
| Eventos del plan de seguimiento | 17 definidos, 0 emitidos | 17 definidos y **12 emitidos** por la web (los 5 restantes alimentan preguntas que no se construyeron) |
| Aviso de uso de datos | No existía | **Aviso en la aplicación** con opción de no participar, términos 1.1 con el registro de uso e **interruptor general** de los experimentos |
| Pruebas del backend | 260 | **296** (todas aprobadas) |
| Cobertura del backend | 93.9 % (JaCoCo) | 93.9 % (JaCoCo), con la regla de mínimo 80 % |
| Observaciones de estilo (Checkstyle) | 0 | **0** (se corrigieron 2 líneas de 7.4 que habrían roto el pipeline) |
| Pruebas unitarias del frontend | 6 | **43** |
| Escenarios de sistema de la aplicación web | 15 | **31** |
| Operaciones de la API documentadas | 73 | **76** (eventos, variantes del usuario y avance de los experimentos) |
| Informe | Capítulos 6 y 7 casi completos; 7.4 y 8.3.3 a 8.6 sin escribir | 7.4 y 8.3.3 a 8.6 escritos; la sección 6.4 se retira por decisión del equipo |

#### 5.2.1.7.2. Línea de tiempo

| Fecha | Qué pasó |
| --- | --- |
| 11 de noviembre | Se numera el Sprint 6 como 5.2.1.6.x y se deja una sola versión del documento; se agrega el reporte HTML de Karate de la ejecución del 11 de noviembre; se completan el Student Outcome y el registro de versiones del AV2 y se agrega el informe de desempeño del AV2. |
| 12 al 23 de noviembre | Sin commits en los repositorios del producto ni del informe. |
| 24 de noviembre | Se construye el monitoreo continuo en la rama `feature/continuous-monitoring`: métricas por un puerto interno, Prometheus y Grafana con dashboards, reglas de alerta con pruebas y Alertmanager con aviso a Discord. Se prueba una caída real de la API: la alerta llega en unos 90 segundos y el aviso de resuelta, 58 segundos después de reiniciarla. |
| 26 de noviembre | Se integra el monitoreo en `develop` y `main` y se redacta 7.4 con sus siete figuras. Se construyen los experimentos Q5, Q7 y Q1 (backend, frontend y pruebas de sistema), los scripts de datos simulados y el análisis, y se redactan 8.3.3 a 8.6. Se corrigen dos líneas de 7.4 que superaban el límite de Checkstyle. |
| 27 de noviembre | Por decisión del equipo se retiran la sección 6.4 (auditoría de experiencias de usuario) y la mención de un video de exposición del TB1 que nadie había pedido; se actualiza la fecha de caducidad de la base de datos de Render (ahora el 7 de diciembre de 2026); se redacta este documento, se completan el Student Outcome y el registro de versiones con el reparto de tareas del Sprint 7 y se suben los cambios a GitHub. |
| 30 de noviembre | Al revisar lo publicado en Render se ve que el frontend ya envía eventos de uso de todas las personas con sesión, sin aviso y sin un interruptor general. Se agrega ese interruptor en el backend, un aviso en el dashboard con «Entendido» y «No quiero participar» y la versión 1.1 de los términos y condiciones, con 12 pruebas nuevas (10 unitarias y 2 de sistema). Se actualiza la matriz ética y se pasan a hechos dos compromisos. |

#### 5.2.1.7.3. Reparto de responsabilidades

El equipo acordó repartir las 23 tareas del Sprint 7 (63 horas, listadas en 8.3.3.1) entre los cinco integrantes, con una carga parecida, y repartir los tres frentes del monitoreo.

| Integrante | Tareas de los experimentos | Horas | Frente del monitoreo |
| --- | --- | :-: | --- |
| Palacios Jáuregui, Kalid Jesus | T-701, T-702, T-703 y T-716: registro de eventos y texto libre aparte | 12 | Reglas de alerta con sus pruebas y envío a Discord |
| Sanchez Arenas, Manuel Angel | T-704, T-707, T-710, T-721 y T-722: pruebas del registro, de la asignación, del rastreador y de sistema | 13 | Redacción de 7.4 y verificación de las capturas |
| Tello Palacios, Fabrizio Rafael | T-705, T-706, T-713, T-715, T-717 y T-719: asignación de variantes, precio del cupón, eventos de simulación y avance | 13 | Métricas con Actuator y Micrometer y seguridad del puerto de gestión |
| Aylas De La Cruz, Paulo Smit | T-708, T-709, T-718 y T-720: rastreador de eventos, variantes y panel de experimentos en el frontend | 12 | Prometheus, Grafana y sus dashboards |
| Melgarejo Quiroz, Josep Eliu | T-711, T-712, T-714 y T-723: guía de bienvenida, pregunta de salida y análisis con datos simulados | 13 | Integración, prueba de la caída real y revisión final |

Este reparto es el **acuerdo de responsabilidades** del equipo. El historial de Git no lo refleja: los commits de este Sprint figuran todos con la cuenta de Melgarejo Quiroz, Josep Eliu (véase 8.3.3.6), de modo que quien quiera comprobar la autoría por commit no la encontrará repartida.

#### 5.2.1.7.4. Frentes de trabajo

##### 5.2.1.7.4.1. Monitoreo continuo (7.4)

**Para qué.** Que el equipo se entere de que la API falla o se degrada sin tener que probarla a mano, y que pueda mostrar el comportamiento del servicio con datos.

**Qué se hizo.**

- **Métricas.** Spring Boot Actuator y Micrometer publican `health`, `info` y `prometheus` por un puerto de gestión propio (8093), distinto del público (8092). Solo se exponen esos tres puntos y el puerto de gestión no se publica fuera de la red de monitoreo. Se agregaron 5 pruebas y la suite del backend pasó a 265.
- **Recolección y dashboards.** Prometheus 3.5.0 lee las métricas cada 15 segundos y Grafana 12.1.0 las muestra con dos dashboards: uno propio (`SafeStep API`, 10 paneles) y el 4701 de la comunidad para la JVM. Se descartó el 10280 de la guía del curso porque mostraba menos paneles con datos.
- **Alertas.** Cinco reglas (API caída, errores 5xx, latencia p95, memoria y conexiones a la base de datos), validadas con 10 pruebas unitarias de `promtool`, y Alertmanager 0.28.1 que envía el aviso a un canal de Discord, con mensaje de «resuelta».
- **Prueba real.** Se detuvo la API: la regla pasó a *pending* a los 30 segundos y a *firing* a los 93; el mensaje llegó a Discord a los 89 segundos y el aviso de resuelta, 58 segundos después de reiniciarla. Se repitió el 26 de noviembre con resultado similar (94 segundos).
- **Alcance.** Se monitorea el entorno local en Docker, donde se probó de punta a punta. **El profesor confirmó que basta con monitorear el entorno local.** El backend de Render no se monitorea porque su plan gratuito se suspende tras unos 15 minutos sin tráfico y generaría falsas alertas de caída.
- **Secretos.** La URL del webhook de Discord y la contraseña de Grafana están en un archivo `.env` que Git ignora; se verificó que ningún commit contiene la URL.

**Evidencia.** 7.4 y sus figuras 7.4.1 a 7.4.7.

##### 5.2.1.7.4.2. Experimentos en el backend

Se creó un contexto delimitado nuevo, `experimentation`, con la misma arquitectura (dominio, aplicación, infraestructura e interfaces) del resto del backend:

- **Eventos.** `POST /api/v1/analytics/events` recibe lotes de hasta 50 eventos, valida cada uno contra un catálogo cerrado, ignora duplicados y no rechaza el lote entero por un evento inválido. Los eventos se guardan en `usage_events` y se eliminan a los 90 días.
- **Variantes.** `GET /api/v1/experiments/me` devuelve la variante de la persona. La asignación es determinista (SHA-256 del experimento y de una clave seudónima), de modo que la misma persona recibe siempre la misma variante sin guardar nada para decidirla, y los administradores quedan fuera.
- **Privacidad.** La clave seudónima se calcula con una sal y nunca incluye el nombre ni el correo; el backend rechaza eventos cuya clave no corresponda a la persona autenticada; el texto libre de la pregunta de salida se guarda aparte, en `exit_feedbacks`.
- **Precio del primer cupón.** `CouponPricing` cobra 100, 150 o 200 SafeCoins según la variante, y el canje usa ese precio.
- **Interruptores.** `SAFESTEP_EXPERIMENT_WELCOME_GUIDE` (activo por defecto) y `SAFESTEP_EXPERIMENT_COUPON_PRICE` (apagado por defecto) permiten encender cada experimento sin cambiar el código.
- **Interruptor general.** `SAFESTEP_EXPERIMENTS_ENABLED` (por defecto activo) detiene el registro de eventos y la asignación de variantes; se añadió el 30 de noviembre.
- **Resultado.** 296 pruebas aprobadas (36 más), cobertura de 93.9 % y 0 observaciones de Checkstyle. Detalle en 8.3.3.5.

##### 5.2.1.7.4.3. Experimentos en el frontend

Se creó el módulo `experimentation` de la aplicación web: un servicio de eventos con cola, envío en lotes y un reintento, un almacén de las variantes de la persona, la **guía de bienvenida de tres pasos** (Q1), el **diálogo de salida** con cinco motivos (Q5), la **página de cupones con el precio de la variante** (Q7) y un **panel de administración** que cuenta personas por variante sin mostrar resultados. Se pasó de 6 a 43 pruebas unitarias y de 15 a 31 escenarios de Selenium y Cucumber, todos aprobados. Detalle en 8.3.3.3.

**Aviso de uso de datos (30 de noviembre).** Al revisar la aplicación publicada se vio que los eventos se enviaban a todas las personas con sesión sin aviso. Se agregó una tarjeta en el dashboard que explica qué se registra, para qué y cómo pedir el borrado, con los botones «Entendido» y «No quiero participar» (al rechazar, la aplicación deja de registrar y de mostrar la guía), y se publicó la versión 1.1 de los términos y condiciones con el registro de uso, la participación voluntaria y el plazo de eliminación. La decisión se guarda en el navegador.

##### 5.2.1.7.4.4. Datos simulados y análisis

Como el profesor permitió simular los datos, se escribieron scripts (`safestept-backend/scripts/experiments/`) que generan un registro de eventos con una semilla fija (20261126) y calculan las métricas, las pruebas de hipótesis y la decisión de cada experimento con las reglas de 8.2.5. Resultados (todos **simulados**): Q1 y Q7 terminan en «Iterar» y Q5, con 16 de 30 respuestas, queda como evidencia preliminar. Detalle en 8.4.

##### 5.2.1.7.4.5. Informe y decisiones del equipo

- **Capítulos 7 y 8.** Se redactaron 7.4 (monitoreo) y 8.3.3 a 8.6 (sprint To-Be, matriz de evaluación ética y de impacto, diseño de las entrevistas, análisis, aprendizaje continuo, guion del video y matriz GEES), y se actualizó 8.2.8 con el estado real de los eventos.
- **Se retira 6.4.** La auditoría de experiencias de usuario exige a otro grupo y el equipo decidió no incluirla.
- **Se retira el video del TB1.** El anexo A mencionaba un video de exposición del TB1 «pendiente de grabar»; no fue solicitado, así que se eliminó la mención.
- **Entrevistas del capítulo 8.** El diseño está en 8.3.4.1 y el registro de 8.3.4.2 usa las cuatro entrevistas de validación de 6.3.2 (1 de estudiantes, 2 de comunidades vecinales y 1 de brigadistas), por debajo de las tres mínimas por segmento; no se hicieron entrevistas nuevas ni se inventaron entrevistados.
- **Base de datos de Render.** La base gratuita se recreó a comienzos de noviembre y, según el panel de Render, caduca el **7 de diciembre de 2026**; el informe se actualizó en 5.1, 5.2.4, 7.3 y en las conclusiones.

#### 5.2.1.7.5. Hallazgos y lecciones

1. **`mvn verify` no basta.** No ejecuta Checkstyle: dos líneas de comentario de más de 100 caracteres, escritas en el monitoreo, estaban en `main` y habrían puesto en rojo la etapa de estilo de Jenkins. Se corrigieron en `5e3eb06`. Desde entonces se ejecuta `mvn verify checkstyle:check`.
2. **Dos herramientas querían el mismo puerto.** El backend de las pruebas de sistema usaba el 8093, ahora reservado a las métricas; pasó a 8095 y 8096.
3. **Una carrera en las pruebas de sistema.** El escenario que responde una simulación buscaba el botón correcto antes de que se pintara; se resolvió con esperas explícitas.
4. **Los eventos de cierre se perdían.** Al salir de una simulación el navegador cancelaba el envío en cola; los eventos de cierre se envían ahora de inmediato y con *keep-alive*.
5. **Un jar en ejecución rompe el empaquetado.** `mvn verify` falló porque el backend de las pruebas de sistema seguía corriendo; hay que detenerlo antes.
6. **Los datos simulados prueban el proceso, no el producto.** Sirven para demostrar que el análisis funciona y que las reglas de decisión se aplican; no demuestran que la guía o el precio mejoren nada en la realidad.
7. **Las tasas base son supuestos.** Todas las tasas de 8.2.5 se tomaron como supuestos y deben medirse con datos reales antes de decidir.
8. **El registro no dependía de ningún experimento activo.** El frontend enviaba eventos de uso siempre que había una sesión, y el backend los guardaba aunque los dos experimentos estuvieran apagados. Se vio al revisar la aplicación publicada, no en las pruebas. La corrección fue un interruptor general y un aviso con opción de no participar; la lección es revisar lo publicado, no solo lo que pasan las pruebas.

#### 5.2.1.7.6. Qué no se hizo

- **Entrevistas nuevas del capítulo 8 y video de 8.6.1:** las entrevistas de 8.3.4 reutilizan las de 6.3.2 y no cubren la pregunta de salida ni el precio del cupón; el video requiere grabación y queda como guion.
- **Eliminación automática de los registros de uso a los 90 días:** hoy se haría a pedido de la persona.
- **Pipeline de Jenkins del frontend:** las pruebas del frontend se ejecutaron en la máquina del desarrollador.
- **Cinco eventos del plan de seguimiento** (los de las preguntas Q2, Q6 y Q8) y toda emisión de eventos desde la aplicación Android.
- **Monitoreo del backend de Render** (no se pidió) y una etapa de `promtool` en Jenkins.
- **Evidencia del equipo:** los analíticos de colaboración de GitHub (C-803).
- **Experimentos con datos reales:** la fase 2 (precio del cupón) está apagada por defecto en producción.

#### 5.2.1.7.7. Trazabilidad con las historias de usuario

| Frente | Historias del Product Backlog | Historias propias del Sprint |
| --- | --- | --- |
| Eventos y variantes | TS32 y TS33 | T-701 a T-707 |
| Guía de bienvenida (Q1) | US64 | T-711 a T-713 |
| Pregunta de salida (Q5) | US62 | T-714 a T-716 |
| Precio del primer cupón (Q7) | US63 | T-717 y T-718 |
| Panel de avance | US65 | T-719 y T-720 |
| Pruebas de cada variante | TS35 | T-721 y T-722 |
| Rastreador en el frontend | TS34 | T-708 a T-710 |
| Análisis con datos simulados | (todas) | T-723 |
| Monitoreo continuo | — | Sin historia propia: se documenta en 7.4 |

#### 5.2.1.7.8. Dónde está la evidencia

| Tema | Sección del informe |
| --- | --- |
| Monitoreo continuo | 7.4 |
| Tareas, pruebas y evidencia de los experimentos | 8.3.3.1 a 8.3.3.5 |
| Matriz de evaluación ética y de impacto | 8.3.3 (tras 8.3.3.6) |
| Resultados con datos simulados | 8.4 |
| Sesión de *shareback* y decisiones | 8.5 |
| Resumen con el marco GEES | 8.6.2 |

#### 5.2.1.7.9. Anexo: todos los commits del periodo

Commits sin fusiones entre el 11 y el 30 de noviembre de 2026, tomados del historial de cada repositorio. No incluye los commits del informe del 27 y el 30 de noviembre (este documento, el Student Outcome y los demás ajustes de esas fechas).
Total: 25 commits.

##### 5.2.1.7.9.1. Backend (`safestept-backend`): 9 commits

| Fecha | Commit | Mensaje |
| --- | --- | --- |
| 24/11/2026 | `c046f59` | feat(monitoring): publish health and Prometheus metrics through Actuator on an internal port |
| 24/11/2026 | `a12bdf7` | feat(monitoring): add the Prometheus and Grafana stack with provisioned dashboards |
| 24/11/2026 | `a76ba05` | feat(monitoring): add Prometheus alert rules with unit tests |
| 24/11/2026 | `79e02a3` | feat(monitoring): notify alerts to Discord through Alertmanager |
| 26/11/2026 | `5e3eb06` | style(monitoring): wrap the comment lines that exceeded the Checkstyle limit of 100 characters |
| 26/11/2026 | `38b1a66` | feat(experiments): record usage events and assign stable experiment variants |
| 26/11/2026 | `b2bc957` | feat(experiments): charge the first coupon at the price of the user's experiment variant |
| 26/11/2026 | `b40323c` | feat(experiments): add scripts that simulate usage events and analyse the experiments |
| 30/11/2026 | `6b6e04f` | feat(experiments): add a general switch that stops the usage records and every experiment |

##### 5.2.1.7.9.2. Frontend (`safestept-frontend`): 7 commits

| Fecha | Commit | Mensaje |
| --- | --- | --- |
| 26/11/2026 | `865e2fa` | feat(experiments): send usage events in batches and load the experiment variants of the user |
| 26/11/2026 | `f5a1d8c` | feat(experiments): show a three-step welcome guide to new users of the guide variant |
| 26/11/2026 | `2db2368` | feat(experiments): ask why the user leaves a simulation that was started and not finished |
| 26/11/2026 | `8eddc96` | feat(experiments): list the coupons again when the page opens and report views and redemptions |
| 26/11/2026 | `e47580e` | feat(experiments): add an administrator panel with the users per variant of each experiment |
| 26/11/2026 | `5921fef` | test(e2e): cover the experiments with Selenium and Cucumber and send the closing events at once |
| 30/11/2026 | `a67b89d` | feat(experiments): tell players what the usage records are for and let them opt out |

##### 5.2.1.7.9.3. Landing Page (`safestept-landing-page`): 0 commits

Sin commits en el periodo.

##### 5.2.1.7.9.4. Aplicación Android (`safeStept-android`): 0 commits

Sin commits en el periodo.

##### 5.2.1.7.9.5. Informe (documentación) (`safeStept-report`): 9 commits

| Fecha | Commit | Mensaje |
| --- | --- | --- |
| 11/11/2026 | `068870c` | docs(sprint6): number the Sprint 6 sections as 5.2.1.6.x, fix their heading levels and add them to the indexes |
| 11/11/2026 | `0c1a857` | docs(testing): add the Karate HTML report of the 11 Nov run and drop the 'not re-run' caveats |
| 11/11/2026 | `2756cba` | docs(report): regenerate ReportePDF.md from the current chapters and fix two stale index entries |
| 11/11/2026 | `35c962f` | docs(report): keep the free-form version as Sprint 6 and remove the template version |
| 11/11/2026 | `617e9a8` | docs(report): add the AV2 entries of each member and the group conclusions to the Student Outcome |
| 11/11/2026 | `a396940` | docs(report): add the AV2 entries to the version log and remove the report collaboration section |
| 11/11/2026 | `e1221e9` | docs(report): add the AV2 participant performance report in Markdown and Word |
| 26/11/2026 | `691c492` | docs(monitoring): write section 7.4 Continuous Monitoring with its seven figures |
| 26/11/2026 | `6da08c4` | docs(experiments): write sections 8.3.3 to 8.6 with the evidence of the implemented experiments |
