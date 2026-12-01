# 8.3. Experimentation

Esta fase lleva a la práctica las tarjetas de experimento de 8.1.5. Siguiendo la indicación del curso, no se implementan las diez preguntas: se toman las de mayor prioridad de la matriz (8.1.4), se redactan sus historias de usuario y se ordenan en un backlog «To-Be», es decir, el backlog del producto tal como queremos que sea después de aprender. Las tres tarjetas de mayor prioridad son Q5 (motivo del abandono), Q7 (costo del primer cupón) y Q1 (guía de bienvenida). Las otras siete quedan diseñadas y en espera.

## 8.3.1. To-Be User Stories

Las historias siguen el formato de 3.2: **Como [rol], quiero [necesidad], para [beneficio]**, con criterios de aceptación en Gherkin (**Dado que / Cuando / Entonces**). Continúan la numeración existente (la última historia de usuario es US61 y la última historia técnica es TS31). Cada historia se vincula con la tarjeta de experimento que la origina, para conservar la trazabilidad entre la pregunta, la hipótesis y el código.

**Trazabilidad entre experimentos e historias**

| Historia | Título | Tarjeta | Hipótesis o propósito | Épica |
| --- | --- | --- | --- | --- |
| US62 | Indicar por qué abandono una simulación | Q5 | Exploratoria: descubrir las causas del abandono | EP03 |
| US63 | Ver el precio del cupón de mi variante de experimento | Q7 | H1: un precio de 100 monedas sube el canje en 20 puntos | EP06 |
| US64 | Ver una guía de bienvenida | Q1 | H1: la guía sube en 20 puntos la primera simulación terminada | EP02 |
| US65 | Consultar el avance de recolección de un experimento | Todas | Verificar que se alcanzó la muestra sin mirar resultados | EP07 |
| TS32 | Registrar eventos de uso | Todas | Habilita las medidas de 8.2.8 | EP09 |
| TS33 | Asignar variantes de experimento de forma estable | Q7, Q1 | Garantiza la asignación aleatoria y estable de 8.2.4 | EP09 |
| TS34 | Enviar eventos desde el frontend | Todas | Captura en la aplicación web los eventos de 8.2.8 | EP09 |
| TS35 | Probar automáticamente cada variante | Q7, Q1, Q5 | Evita que una variante rompa el flujo central | EP09 |

<table border="1" cellpadding="6" cellspacing="0" width="100%">
  <tbody>
    <tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
    <tr><td>US62</td><td>usuario</td><td>#92</td><td>EP03</td></tr>
    <tr><th>Title</th><td colspan="3">Indicar por qué abandono una simulación</td></tr>
    <tr><th colspan="4">Description</th></tr>
    <tr><td colspan="4"><b>Como</b> usuario que sale de una simulación sin terminarla, <b>quiero</b> poder indicar en una pregunta breve por qué la dejo, <b>para</b> que el equipo mejore las simulaciones que me resultan largas, difíciles o confusas.</td></tr>
    <tr><th colspan="4">Acceptance Criteria</th></tr>
    <tr><td colspan="4">- <b>Dado que</b> el usuario respondió al menos un paso de una simulación y no la terminó, <b>Cuando</b> intenta salir de ella, <b>Entonces</b> el sistema muestra una pregunta no bloqueante con cinco opciones fijas (muy larga, muy difícil, no entendí cómo funcionan las monedas, me interrumpieron, otro) y un campo de texto opcional<br><br>- <b>Dado que</b> se muestra la pregunta, <b>Cuando</b> el usuario la cierra sin responder, <b>Entonces</b> sale de la simulación sin ninguna demora y la pregunta no vuelve a aparecer para esa simulación durante la misma sesión<br><br>- <b>Dado que</b> el usuario elige un motivo, <b>Cuando</b> confirma, <b>Entonces</b> el sistema registra el motivo y el paso en que abandonó, asociados solo a un identificador seudónimo<br><br>- <b>Dado que</b> el usuario terminó la simulación, <b>Cuando</b> sale de ella, <b>Entonces</b> la pregunta no se muestra<br><br>- <b>Dado que</b> el registro del motivo falla por un problema de red o del servidor, <b>Cuando</b> el usuario confirma, <b>Entonces</b> sale de la simulación sin ver ningún error y el motivo no se guarda</td></tr>
    <tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
    <tr><td>US63</td><td>usuario</td><td>#94</td><td>EP06</td></tr>
    <tr><th>Title</th><td colspan="3">Ver el precio del cupón de mi variante de experimento</td></tr>
    <tr><th colspan="4">Description</th></tr>
    <tr><td colspan="4"><b>Como</b> usuario nuevo, <b>quiero</b> ver y pagar el precio del cupón de 5 % en toda la tienda que me corresponde según la variante del experimento, <b>para</b> que el equipo averigüe qué precio hace que más personas lo canjeen.</td></tr>
    <tr><th colspan="4">Acceptance Criteria</th></tr>
    <tr><td colspan="4">- <b>Dado que</b> el experimento de precio está activo y el usuario es nuevo, <b>Cuando</b> abre la página de cupones, <b>Entonces</b> el cupón de 5 % en toda la tienda muestra el precio de su variante (100, 150 o 200 SafeCoins)<br><br>- <b>Dado que</b> el usuario canjea ese cupón, <b>Cuando</b> tiene saldo suficiente para el precio de su variante, <b>Entonces</b> se descuenta exactamente ese precio de su saldo y el cupón queda disponible en sus cupones<br><br>- <b>Dado que</b> el usuario ya fue asignado a una variante, <b>Cuando</b> vuelve a la página en otro momento o en otra sesión, <b>Entonces</b> ve siempre el mismo precio<br><br>- <b>Dado que</b> el experimento terminó o el usuario no forma parte de él, <b>Cuando</b> abre la página de cupones, <b>Entonces</b> ve el precio estándar de 150 SafeCoins<br><br>- <b>Dado que</b> el usuario no tiene saldo suficiente para el precio de su variante, <b>Cuando</b> mira el cupón, <b>Entonces</b> el botón de canje aparece deshabilitado con el texto de saldo insuficiente y no se descuenta nada<br><br>- <b>Dado que</b> el servicio de asignación no responde, <b>Cuando</b> el usuario abre la página de cupones, <b>Entonces</b> ve el precio estándar de 150 SafeCoins y su canje funciona con normalidad</td></tr>
    <tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
    <tr><td>US64</td><td>usuario nuevo</td><td>#93</td><td>EP02</td></tr>
    <tr><th>Title</th><td colspan="3">Ver una guía de bienvenida</td></tr>
    <tr><th colspan="4">Description</th></tr>
    <tr><td colspan="4"><b>Como</b> usuario nuevo, <b>quiero</b> ver una guía breve de tres pasos que me explique qué son la XP, las SafeCoins y las misiones, <b>para</b> entender cómo funciona SafeStep desde mi primera visita.</td></tr>
    <tr><th colspan="4">Acceptance Criteria</th></tr>
    <tr><td colspan="4">- <b>Dado que</b> el usuario es nuevo, no ha completado ninguna simulación y su variante incluye la guía, <b>Cuando</b> abre el dashboard, <b>Entonces</b> ve una tarjeta con tres pasos: cómo se ganan XP, cómo se ganan y se gastan las SafeCoins y cómo funcionan las misiones<br><br>- <b>Dado que</b> se muestra la guía, <b>Cuando</b> el usuario la omite o la cierra, <b>Entonces</b> desaparece y no se vuelve a mostrar<br><br>- <b>Dado que</b> el usuario ya completó una simulación o su variante no incluye la guía, <b>Cuando</b> abre el dashboard, <b>Entonces</b> el dashboard se muestra sin la guía<br><br>- <b>Dado que</b> el usuario avanza por los pasos, <b>Cuando</b> termina el tercero, <b>Entonces</b> la guía se cierra y se registra que fue completada<br><br>- <b>Dado que</b> la guía no puede cargarse, <b>Cuando</b> el usuario abre el dashboard, <b>Entonces</b> el dashboard se muestra normalmente, sin guía y sin mensaje de error</td></tr>
    <tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
    <tr><td>US65</td><td>administrador</td><td>#96</td><td>EP07</td></tr>
    <tr><th>Title</th><td colspan="3">Consultar el avance de recolección de un experimento</td></tr>
    <tr><th colspan="4">Description</th></tr>
    <tr><td colspan="4"><b>Como</b> administrador, <b>quiero</b> ver cuántos usuarios hay en cada variante de un experimento y qué fracción de la muestra planificada se alcanzó, <b>para</b> saber cuándo puede cerrarse el experimento sin mirar sus resultados antes de tiempo.</td></tr>
    <tr><th colspan="4">Acceptance Criteria</th></tr>
    <tr><td colspan="4">- <b>Dado que</b> existe un experimento activo, <b>Cuando</b> el administrador abre el panel de experimentos, <b>Entonces</b> ve por cada variante el número de usuarios y el porcentaje de la muestra planificada<br><br>- <b>Dado que</b> el experimento sigue activo, <b>Cuando</b> el administrador consulta el panel, <b>Entonces</b> no se muestra la medida principal ni ninguna comparación entre variantes<br><br>- <b>Dado que</b> el experimento se cerró, <b>Cuando</b> el administrador consulta el panel, <b>Entonces</b> se habilita la exportación de los datos agregados<br><br>- <b>Dado que</b> el usuario no es administrador, <b>Cuando</b> intenta abrir el panel, <b>Entonces</b> es redirigido al dashboard</td></tr>
    <tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
    <tr><td>TS32</td><td>developer</td><td>#89</td><td>EP09</td></tr>
    <tr><th>Title</th><td colspan="3">Registrar eventos de uso</td></tr>
    <tr><th colspan="4">Description</th></tr>
    <tr><td colspan="4"><b>Como</b> developer, <b>quiero</b> un punto de entrada del backend que reciba y guarde los eventos de uso definidos en 8.2.8, <b>para</b> poder calcular las medidas de los experimentos sin depender de los datos del producto.</td></tr>
    <tr><th colspan="4">Acceptance Criteria</th></tr>
    <tr><td colspan="4">- <b>Dado que</b> el cliente envía un lote de eventos válidos, <b>Cuando</b> el backend lo recibe, <b>Entonces</b> los guarda en una tabla propia y responde con éxito<br><br>- <b>Dado que</b> un evento tiene un nombre desconocido o propiedades inválidas, <b>Cuando</b> se recibe, <b>Entonces</b> se rechaza con un error de validación sin afectar a los demás eventos del lote<br><br>- <b>Dado que</b> se recibe dos veces el mismo <code>eventId</code>, <b>Cuando</b> se procesa el segundo, <b>Entonces</b> no se duplica el registro<br><br>- <b>Dado que</b> el evento no trae identificador de usuario, <b>Cuando</b> se recibe, <b>Entonces</b> se rechaza<br><br>- <b>Dado que</b> el evento incluye datos personales en sus propiedades, <b>Cuando</b> se valida, <b>Entonces</b> solo se aceptan las propiedades definidas en el esquema</td></tr>
    <tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
    <tr><td>TS33</td><td>developer</td><td>#90</td><td>EP09</td></tr>
    <tr><th>Title</th><td colspan="3">Asignar variantes de experimento de forma estable</td></tr>
    <tr><th colspan="4">Description</th></tr>
    <tr><td colspan="4"><b>Como</b> developer, <b>quiero</b> un servicio que asigne a cada usuario una variante de cada experimento a partir de su identificador y del nombre del experimento, <b>para</b> que la asignación sea aleatoria, estable y reproducible.</td></tr>
    <tr><th colspan="4">Acceptance Criteria</th></tr>
    <tr><td colspan="4">- <b>Dado que</b> un usuario y un experimento, <b>Cuando</b> se pide su variante varias veces, <b>Entonces</b> el resultado es siempre el mismo<br><br>- <b>Dado que</b> un gran número de usuarios, <b>Cuando</b> se asignan variantes, <b>Entonces</b> la proporción por variante se aproxima a la configurada (por ejemplo, un tercio cada una en un experimento de tres variantes)<br><br>- <b>Dado que</b> dos experimentos distintos, <b>Cuando</b> se asigna al mismo usuario, <b>Entonces</b> las asignaciones son independientes<br><br>- <b>Dado que</b> un experimento está cerrado o desactivado, <b>Cuando</b> se pide la variante, <b>Entonces</b> se devuelve la experiencia estándar</td></tr>
    <tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
    <tr><td>TS34</td><td>developer</td><td>#91</td><td>EP09</td></tr>
    <tr><th>Title</th><td colspan="3">Enviar eventos desde el frontend</td></tr>
    <tr><th colspan="4">Description</th></tr>
    <tr><td colspan="4"><b>Como</b> developer, <b>quiero</b> un servicio del frontend que reúna los eventos de uso y los envíe en lotes al backend, <b>para</b> capturar las medidas de los experimentos sin ralentizar ni interrumpir la aplicación.</td></tr>
    <tr><th colspan="4">Acceptance Criteria</th></tr>
    <tr><td colspan="4">- <b>Dado que</b> ocurre un evento definido en 8.2.8, <b>Cuando</b> el servicio lo recibe, <b>Entonces</b> lo completa con las propiedades comunes (<code>eventId</code>, hora, usuario seudónimo, sesión, plataforma y asignaciones) y lo encola<br><br>- <b>Dado que</b> hay eventos en la cola, <b>Cuando</b> se cumple el intervalo de envío o se cierra la página, <b>Entonces</b> se envían en un solo lote<br><br>- <b>Dado que</b> el envío falla, <b>Cuando</b> el servicio lo detecta, <b>Entonces</b> reintenta una vez y descarta el lote si vuelve a fallar, sin mostrar ningún error al usuario<br><br>- <b>Dado que</b> el usuario no ha iniciado sesión, <b>Cuando</b> ocurre un evento, <b>Entonces</b> no se registra</td></tr>
    <tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
    <tr><td>TS35</td><td>developer</td><td>#95</td><td>EP09</td></tr>
    <tr><th>Title</th><td colspan="3">Probar automáticamente cada variante</td></tr>
    <tr><th colspan="4">Description</th></tr>
    <tr><td colspan="4"><b>Como</b> developer, <b>quiero</b> pruebas automáticas que recorran el flujo central con cada variante de los experimentos, <b>para</b> evitar que una variante rompa el recorrido de simulación, monedas y cupones.</td></tr>
    <tr><th colspan="4">Acceptance Criteria</th></tr>
    <tr><td colspan="4">- <b>Dado que</b> existe una variante de un experimento, <b>Cuando</b> se ejecuta la suite de pruebas de sistema, <b>Entonces</b> hay al menos un escenario Selenium y Cucumber que recorre el flujo central con esa variante<br><br>- <b>Dado que</b> una prueba unitaria evalúa el servicio de asignación, <b>Cuando</b> se ejecuta, <b>Entonces</b> verifica la estabilidad, la proporción y la independencia entre experimentos<br><br>- <b>Dado que</b> se ejecuta el pipeline de integración continua, <b>Cuando</b> falla alguna de estas pruebas, <b>Entonces</b> el pipeline se detiene</td></tr>
  </tbody>
</table>

## 8.3.2. To-Be Product Backlog

El Product Backlog To-Be continúa el de 3.3. Los 88 elementos de 3.3 corresponden al producto ya construido (Sprints 1 a 5); aquí se agregan los elementos nuevos, que ocupan los lugares #89 a #96. La columna **# Orden** indica la prioridad relativa. El orden combina dos criterios: primero las historias técnicas que habilitan todos los experimentos (registro de eventos, asignación de variantes y envío desde el frontend), y después las historias de usuario en el orden de prioridad de la matriz de 8.1.4 (Q5, Q1 y Q7). La prueba automática de variantes se ubica antes del panel de avance, que es el elemento de menor urgencia. Cada elemento incluye su estimación en story points con la escala Fibonacci (1, 2, 3, 5 u 8).

<table align="center" border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%; font-family: Arial, sans-serif;">
    <thead>
        <tr>
            <th align="center"><b># Orden</b></th>
            <th align="center"><b>User Story Id</b></th>
            <th align="center"><b>Título</b></th>
            <th align="center"><b>Descripción</b></th>
            <th align="center"><b>Origen</b></th>
            <th align="center"><b>Story Points<br>(1 / 2 / 3 / 5 / 8)</b></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td align="center">89</td>
            <td align="center">TS32</td>
            <td>Registrar eventos de uso</td>
            <td>Como developer, quiero un punto de entrada del backend que reciba y guarde los eventos de uso para calcular las medidas de los experimentos.</td>
            <td align="center">Todas las tarjetas</td>
            <td align="center">5</td>
        </tr>
        <tr>
            <td align="center">90</td>
            <td align="center">TS33</td>
            <td>Asignar variantes de experimento de forma estable</td>
            <td>Como developer, quiero un servicio que asigne a cada usuario una variante de forma aleatoria, estable y reproducible.</td>
            <td align="center">Q7, Q1</td>
            <td align="center">3</td>
        </tr>
        <tr>
            <td align="center">91</td>
            <td align="center">TS34</td>
            <td>Enviar eventos desde el frontend</td>
            <td>Como developer, quiero un servicio del frontend que reúna los eventos y los envíe en lotes sin interrumpir la aplicación.</td>
            <td align="center">Todas las tarjetas</td>
            <td align="center">3</td>
        </tr>
        <tr>
            <td align="center">92</td>
            <td align="center">US62</td>
            <td>Indicar por qué abandono una simulación</td>
            <td>Como usuario que sale de una simulación sin terminarla, quiero indicar en una pregunta breve por qué la dejo para que se mejoren las simulaciones.</td>
            <td align="center">Q5 (prioridad 1)</td>
            <td align="center">3</td>
        </tr>
        <tr>
            <td align="center">93</td>
            <td align="center">US64</td>
            <td>Ver una guía de bienvenida</td>
            <td>Como usuario nuevo, quiero ver una guía breve que me explique XP, SafeCoins y misiones para entender cómo funciona SafeStep.</td>
            <td align="center">Q1 (prioridad 3)</td>
            <td align="center">3</td>
        </tr>
        <tr>
            <td align="center">94</td>
            <td align="center">US63</td>
            <td>Ver el precio del cupón de mi variante de experimento</td>
            <td>Como usuario nuevo, quiero ver y pagar el precio del cupón que me corresponde según mi variante para que el equipo averigüe qué precio logra más canjes.</td>
            <td align="center">Q7 (prioridad 2)</td>
            <td align="center">5</td>
        </tr>
        <tr>
            <td align="center">95</td>
            <td align="center">TS35</td>
            <td>Probar automáticamente cada variante</td>
            <td>Como developer, quiero pruebas automáticas que recorran el flujo central con cada variante para evitar que alguna lo rompa.</td>
            <td align="center">Q7, Q1, Q5</td>
            <td align="center">5</td>
        </tr>
        <tr>
            <td align="center">96</td>
            <td align="center">US65</td>
            <td>Consultar el avance de recolección de un experimento</td>
            <td>Como administrador, quiero ver cuántos usuarios hay en cada variante y qué fracción de la muestra se alcanzó, sin ver los resultados antes de tiempo.</td>
            <td align="center">Todas</td>
            <td align="center">5</td>
        </tr>
    </tbody>
</table>

**Por qué US63 va después de US64.** El experimento de la guía (Q1) cambia cuántas monedas ganan los usuarios al comienzo, y eso modifica quiénes son elegibles para el experimento del cupón (Q7). Por eso, siguiendo la regla de experimentos en paralelo de 8.2.6, la guía se implementa y se ejecuta primero, y el precio del cupón después, con usuarios que se registran una vez cerrado el de la guía.

**Total de la iteración To-Be:** 32 story points (3 historias de usuario de experimento con 11 puntos, 1 historia de administración con 5 puntos y 4 historias técnicas con 16 puntos).

### Preguntas diseñadas y en espera

Las otras siete tarjetas no tienen historia de usuario numerada porque no se implementarán en esta iteración. Se listan aquí con el trabajo que requerirían, para que el backlog conserve el camino no recorrido:

| Tarjeta | Qué habría que construir | Dependencias |
| --- | --- | --- |
| Q8 — Bonificación por racha | Contador de racha y regla de bonificación de +20 % en el cálculo de monedas | TS32, TS33, TS34 |
| Q3 — Experiencia previa | Pregunta de experiencia previa en el registro y evento `account_registered` con ese dato | TS32, TS34 |
| Q9 — Umbral de aprobación | Umbral configurable por variante en la regla de recompensa y revisión previa por tratarse de una regla educativa | TS32, TS33, TS34 |
| Q2 — Recompensa visible | Texto adicional en la tarjeta de simulación con la recompensa del próximo intento | TS32, TS33, TS34 |
| Q6 — Producto con frase contextual | Frase contextual en la sugerencia de producto tras una simulación aprobada | TS32, TS33, TS34 |
| Q4 — Primera simulación | Solo eventos (`simulation_started` con `entryPoint`) | TS32, TS34 |
| Q10 — Frecuencia de regreso | Solo eventos (`session_started`, `simulation_completed`) | TS32, TS34 |

Las historias técnicas TS32 a TS34 se construyen una sola vez y sirven a las diez tarjetas, por lo que dejan listo el camino para ejecutar cualquiera de las siete restantes cuando el equipo lo decida.

## 8.3.3. Pipeline-supported, Experiment-Driven To-Be Software Platform Lifecycle

Esta sección documenta cómo las historias To-Be de 8.3.1 y 8.3.2 se convirtieron en código, pruebas y evidencia. Se construyeron las tres preguntas de mayor prioridad: Q5 (motivo del abandono), Q7 (costo del primer cupón) y Q1 (guía de bienvenida). La construcción se hizo el **26 de noviembre de 2026**, dentro del Sprint 7 (del 11 al 30 de noviembre de 2026), que continúa el Sprint 6 de 5.2.1.6 y se narra completo, con sus cifras, su línea de tiempo y la lista de commits, en 5.2.1.7.

**Cómo se produce un cambio (ciclo de vida).** Cada historia siguió el mismo recorrido, apoyado en el proceso de integración ya existente (7.1 y 7.2):

1. Una rama corta por historia, creada a partir de `develop` y con nombre `feature/...` (GitFlow), y commits con el formato de Conventional Commits (`feat`, `test`, `style`).
2. Verificación local antes de integrar. En el backend: `mvn verify` (pruebas unitarias y BDD, regla de cobertura mínima de JaCoCo) y `mvn checkstyle:check` (0 observaciones). En el frontend: `ng test` (pruebas unitarias), `ng build` (compilación de producción) y la suite de pruebas de sistema con Selenium y Cucumber contra un backend y una base de datos desechables.
3. Integración con `git merge --no-ff` de cada rama en `develop` y de `develop` en `main`. El backend se despliega en Render desde `main` y el frontend se publica en GitHub Pages; el pipeline de Jenkins del backend (7.1) puede ejecutarse sobre `main` y repite Checkstyle, pruebas, SonarQube y la construcción de la imagen.
4. **Interruptores por configuración.** Cada experimento se activa con una variable de entorno del backend, de modo que las fases planificadas en 8.2.6 se controlan sin cambiar código: `SAFESTEP_EXPERIMENT_WELCOME_GUIDE` (por defecto `true`, fase 1) y `SAFESTEP_EXPERIMENT_COUPON_PRICE` (por defecto `false`, fase 2). Con un experimento apagado todos los usuarios reciben la experiencia estándar y no se registra ninguna asignación.

**Estado honesto del pipeline.** El frontend todavía no tiene un pipeline automatizado en Jenkins: sus pruebas se ejecutaron en la máquina del desarrollador. Es una de las mejoras pendientes de 8.3.3.3.

### 8.3.3.1. To-Be Sprint Backlogs

**Sprint 7 (To-Be) — del 11 al 30 de noviembre de 2026 (los experimentos se construyeron el 26 y el aviso de uso de datos, el 30).** *Objetivo:* construir lo mínimo que permite ejecutar los experimentos Q5, Q7 y Q1: registrar eventos de uso, asignar variantes de forma estable y presentar a los usuarios la guía de bienvenida, la pregunta de salida y el precio de cupón de su variante, sin romper el recorrido de simulaciones, SafeCoins y cupones. El Sprint toma los 8 elementos #89 a #96 del Product Backlog To-Be (32 puntos de historia).

Las estimaciones son las horas que el equipo calculó al planificar el Sprint; todas las tareas quedaron en *Done*. Las tareas se repartieron entre los cinco integrantes con una carga parecida (de 12 a 13 horas cada uno). El Sprint se documenta sin tablero de Trello: su narración, igual que la del Sprint 6, está en 5.2.1.7.

| Sprint | Historia | Título | Tarea | Título de la tarea | Descripción | Estimación (h) | Asignado a | Estado |
| --- | --- | --- | --- | --- | --- | :-: | --- | --- |
| 7 | TS32 | Registrar eventos de uso | T-701 | Plan de seguimiento en código | Catálogo de eventos y propiedades permitidas (`UsageEventCatalog`) y agregados `UsageEvent` y `ExitFeedback` | 3 | Palacios Jáuregui, Kalid Jesus | Done |
| 7 | TS32 | Registrar eventos de uso | T-702 | Persistencia de eventos | Tablas `usage_events`, `exit_feedbacks` y `experiment_assignments` con sus repositorios JPA | 3 | Palacios Jáuregui, Kalid Jesus | Done |
| 7 | TS32 | Registrar eventos de uso | T-703 | Punto de entrada de eventos | `POST /api/v1/analytics/events`: valida cada evento, ignora duplicados y no rechaza el lote por un evento inválido | 4 | Palacios Jáuregui, Kalid Jesus | Done |
| 7 | TS32 | Registrar eventos de uso | T-704 | Pruebas del registro | Pruebas unitarias del servicio de comandos y escenarios BDD | 3 | Sanchez Arenas, Manuel Angel | Done |
| 7 | TS33 | Asignar variantes de experimento de forma estable | T-705 | Asignación determinista y clave seudónima | `VariantAssigner` (SHA-256 del experimento y la clave) y `UserKeyService` (huella con sal del usuario) | 3 | Tello Palacios, Fabrizio Rafael | Done |
| 7 | TS33 | Asignar variantes de experimento de forma estable | T-706 | Variantes del usuario | `GET /api/v1/experiments/me`, registro de la asignación y exclusión de administradores | 2 | Tello Palacios, Fabrizio Rafael | Done |
| 7 | TS33 | Asignar variantes de experimento de forma estable | T-707 | Pruebas de asignación | Estabilidad, proporción (30,000 usuarios), independencia entre experimentos y experimento cerrado | 2 | Sanchez Arenas, Manuel Angel | Done |
| 7 | TS34 | Enviar eventos desde el frontend | T-708 | Servicio de eventos | `EventTracker`: cola, envío en lotes, un reintento, descarte silencioso y envío inmediato de los eventos de cierre | 4 | Aylas De La Cruz, Paulo Smit | Done |
| 7 | TS34 | Enviar eventos desde el frontend | T-709 | Variantes en el frontend | `ExperimentStore`, registro de la cuenta y de cada sesión | 2 | Aylas De La Cruz, Paulo Smit | Done |
| 7 | TS34 | Enviar eventos desde el frontend | T-710 | Pruebas del servicio | Pruebas unitarias del rastreador y del almacén de variantes | 2 | Sanchez Arenas, Manuel Angel | Done |
| 7 | US64 | Ver una guía de bienvenida | T-711 | Componente de la guía | Tarjeta de tres pasos (XP, SafeCoins y misiones) con omitir, atrás y siguiente | 3 | Melgarejo Quiroz, Josep Eliu | Done |
| 7 | US64 | Ver una guía de bienvenida | T-712 | Integración en el dashboard | Solo para el usuario nuevo de la variante con guía; no reaparece al cerrarla | 2 | Melgarejo Quiroz, Josep Eliu | Done |
| 7 | US64 | Ver una guía de bienvenida | T-713 | Textos y pruebas | Traducciones en español e inglés y pruebas del componente | 1 | Tello Palacios, Fabrizio Rafael | Done |
| 7 | US62 | Indicar por qué abandono una simulación | T-714 | Pregunta de salida | Diálogo con cinco motivos y texto opcional, y guardia de ruta que nunca bloquea la salida | 4 | Melgarejo Quiroz, Josep Eliu | Done |
| 7 | US62 | Indicar por qué abandono una simulación | T-715 | Eventos de la simulación | Inicio, paso respondido, fin, mensaje mostrado y motivo elegido | 2 | Tello Palacios, Fabrizio Rafael | Done |
| 7 | US62 | Indicar por qué abandono una simulación | T-716 | Texto libre aparte | El backend saca el texto libre del evento y lo guarda en una tabla propia, solo con la clave seudónima | 2 | Palacios Jáuregui, Kalid Jesus | Done |
| 7 | US63 | Ver el precio del cupón de mi variante de experimento | T-717 | Precio por variante | `CouponPricing`: 100, 150 o 200 SafeCoins para el primer cupón; el canje cobra ese precio | 3 | Tello Palacios, Fabrizio Rafael | Done |
| 7 | US63 | Ver el precio del cupón de mi variante de experimento | T-718 | Cupones por usuario | La lista se recarga al abrir la página y se registran la vista y el canje | 3 | Aylas De La Cruz, Paulo Smit | Done |
| 7 | US65 | Consultar el avance de recolección de un experimento | T-719 | Avance en el backend | `GET /api/v1/experiments/progress` (solo administrador): usuarios por variante, sin resultados | 2 | Tello Palacios, Fabrizio Rafael | Done |
| 7 | US65 | Consultar el avance de recolección de un experimento | T-720 | Panel de experimentos | Vista de administración con barras de avance y exportación CSV de los conteos al cerrar | 3 | Aylas De La Cruz, Paulo Smit | Done |
| 7 | TS35 | Probar automáticamente cada variante | T-721 | Escenarios Selenium y Cucumber | 14 escenarios que recorren el flujo central con cada variante | 5 | Sanchez Arenas, Manuel Angel | Done |
| 7 | TS35 | Probar automáticamente cada variante | T-722 | Entorno de pruebas de sistema | Puerto del backend de pruebas movido a 8095 y esperas explícitas en los pasos | 1 | Sanchez Arenas, Manuel Angel | Done |
| 7 | (todas) | Análisis de los experimentos | T-723 | Datos simulados y análisis | Scripts que generan un registro de eventos simulado y calculan métricas, pruebas y decisiones (8.4) | 4 | Melgarejo Quiroz, Josep Eliu | Done |
| | | | | **Total** | | **63** | | |

### 8.3.3.2. Implemented To-Be Landing Page Evidence

La Landing Page **no participa** en esta iteración de experimentos. Las tres preguntas implementadas (Q5, Q7 y Q1) actúan sobre el bucle de simulaciones, SafeCoins y cupones, que ocurre dentro de la aplicación web con la sesión iniciada; la Landing Page es anterior a ese recorrido y no tiene identificador de usuario, de modo que medirla exigiría rastrear a visitantes anónimos, algo que 8.2.6 descarta («datos mínimos y seudónimos»). No se modificó su repositorio (`safestept-landing-page`) y la evidencia de su implementación sigue en 5.2.2.

### 8.3.3.3. Implemented To-Be Frontend-Web Application Evidence

El frontend (`safestept-frontend`, Angular 21) incorpora un módulo nuevo, `experimentation`, y cuatro cambios en vistas existentes. Se hicieron en cinco ramas cortas integradas en `develop` y luego en `main`.

#### Commits del Sprint 7 en el frontend

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| --- | --- | --- | --- | --- | --- |
| safestept-frontend | feature/experiment-event-tracking | 865e2fa | feat(experiments): send usage events in batches and load the experiment variants of the user | Rastreador de eventos con cola, lotes y un reintento; almacén de variantes; registro de la cuenta y de cada sesión; excluye a los administradores (TS34) | 26/11/2026 |
| safestept-frontend | feature/welcome-guide-experiment | f5a1d8c | feat(experiments): show a three-step welcome guide to new users of the guide variant | Tarjeta de tres pasos en el dashboard para el usuario nuevo de la variante con guía; registra cuándo se muestra, avanza y cierra (US64) | 26/11/2026 |
| safestept-frontend | feature/exit-survey-experiment | 2db2368 | feat(experiments): ask why the user leaves a simulation that was started and not finished | Diálogo con cinco motivos y texto opcional que no bloquea la salida; la página de simulación registra inicio, pasos y fin (US62) | 26/11/2026 |
| safestept-frontend | feature/coupon-price-experiment | 8eddc96 | feat(experiments): list the coupons again when the page opens and report views and redemptions | La página de cupones recarga la lista para mostrar el precio de la variante y registra la vista y el canje (US63) | 26/11/2026 |
| safestept-frontend | feature/experiment-progress-panel | e47580e | feat(experiments): add an administrator panel with the users per variant of each experiment | Panel con usuarios por variante y avance de la muestra, sin resultados, y exportación CSV al cerrar (US65) | 26/11/2026 |
| safestept-frontend | feature/experiment-progress-panel | 5921fef | test(e2e): cover the experiments with Selenium and Cucumber and send the closing events at once | `experiments.feature` con 14 escenarios; los eventos de cierre se envían al instante y con una petición *keep-alive* al ocultar la página (TS35) | 26/11/2026 |
| safestept-frontend | feature/experiments-notice | a67b89d | feat(experiments): tell players what the usage records are for and let them opt out | Aviso en el dashboard con «Entendido» y «No quiero participar», términos 1.1 con el registro de uso y 12 pruebas nuevas (10 unitarias y 2 de sistema) | 30/11/2026 |

#### Testing Suite Evidence

La suite del frontend pasó de 6 a **43 pruebas unitarias** (Vitest) y la de sistema de 15 a **31 escenarios** (Selenium y Cucumber). Todas pasan.

| Prueba | Pruebas | Qué comprueba |
| --- | :-: | --- |
| `event-tracker.spec.ts` | 7 | No registra nada sin sesión ni para administradores; envía un lote con la clave, la sesión, la plataforma y las asignaciones; reintenta una vez y descarta sin error; envía de inmediato los eventos de cierre; no pide nada con la cola vacía; mantiene la experiencia estándar si las variantes no cargan |
| `experiment-store.spec.ts` | 5 | Carga la clave y las variantes una vez; no muestra la guía al control ni con el experimento cerrado; informa solo las asignaciones activas; vuelve a lo estándar si falla; olvida todo al cerrar sesión |
| `welcome-guide.spec.ts` | 3 | Informa que se mostró; informa cada paso y cierra como completada tras el tercero; cierra como no completada al omitirla |
| `exit-survey-dialog.spec.ts` | 4 | Ofrece los cinco motivos; no se puede enviar sin motivo; se puede omitir; devuelve el motivo y el texto recortado |
| `coupon-redemption-page.spec.ts` | 4 | Recarga los cupones y registra la vista; muestra el precio de la variante; registra el canje con el precio mostrado y el saldo previo; no canjea lo que no alcanza |
| `experiments-page.spec.ts` | 4 | Lista usuarios y avance por variante; no muestra resultados; ofrece la exportación solo si está cerrado; arma el CSV |

Las pruebas de sistema (TS35) están en `e2e-tests/src/test/resources/features/experiments.feature`. Por cada variante recorren el flujo central de simulación, monedas y cupones:

```gherkin
@system @experiments @TS35 @US62 @US63 @US64 @US65
Feature: Experiments of chapter 8

  @welcome-guide
  Scenario: A new player in the guide variant sees the welcome guide and finishes it
    Given a new player who belongs to variant "B" of the "welcome-guide" experiment
    And a registered player who is signed in
    Then the dashboard shows the welcome guide
    When the player goes through the three steps of the welcome guide
    Then the welcome guide is no longer shown

  @welcome-guide
  Scenario Outline: The core flow works in each variant of the welcome guide
    Given a new player who belongs to variant "<variant>" of the "welcome-guide" experiment
    And a registered player who is signed in
    When the player completes a simulation worth at least 150 SafeCoins answering every question correctly
    Then the result panel shows an accuracy of 100 percent
    And the player earned the full reward of that simulation
    Examples: | A | B |

  @coupon-price
  Scenario Outline: The first coupon is offered at the price of the player's variant
    Given a new player who belongs to variant "<variant>" of the "coupon-price" experiment
    And a registered player who is signed in
    When the player completes a simulation worth at least 150 SafeCoins answering every question correctly
    And the player opens the coupon redemption page
    Then the first coupon is offered for <price> SafeCoins
    Examples: | A, 100 | B, 150 | C, 200 |
```

Los 14 escenarios son: guía mostrada y terminada, guía omitida, control sin guía, flujo central con cada variante de la guía (2), pregunta de salida omitida y respondida (2), precio del primer cupón en cada variante (3), canje al precio exacto de la variante (2), la variante de 200 monedas no puede canjear tras una sola simulación (1) y el panel del administrador sin resultados (1). Como la asignación es determinista, los pasos reproducen la regla del backend para escoger un usuario de la variante que se quiere probar (`ExperimentVariants.java`), en lugar de registrar usuarios hasta tener suerte.

**Dos hallazgos de las pruebas de sistema.** (1) El paso que responde las preguntas buscaba la opción correcta sin esperar a que la página la marcara; con la aplicación más ocupada fallaba de forma intermitente. Se agregó una espera explícita y se confirmó con dos corridas completas sin fallas. (2) El backend de pruebas usaba el puerto 8093, que desde 7.4 es el puerto de métricas del backend; se movió a 8095 (y el de gestión a 8096) y se actualizó el README de las pruebas.

#### Execution Evidence

<div align="center">
  <img src="../../assets/images/chapter-8/guia-bienvenida.png" alt="Guía de bienvenida en el dashboard" width="760"/>
  <p><i><b>Figura 8.3.1.</b> Guía de bienvenida (paso 1 de 3) en el dashboard de un usuario nuevo de la variante con guía. <b>Fuente</b>: Elaboración propia</i></p>
</div>

<div align="center">
  <img src="../../assets/images/chapter-8/encuesta-salida.png" alt="Pregunta de salida de una simulación" width="760"/>
  <p><i><b>Figura 8.3.2.</b> Pregunta de salida al abandonar una simulación después de responder un paso: cinco motivos, texto opcional y botón para omitir. <b>Fuente</b>: Elaboración propia</i></p>
</div>

<div align="center">
  <img src="../../assets/images/chapter-8/cupones-variante-A.png" alt="Cupones en la variante de 100 monedas" width="760"/>
  <p><i><b>Figura 8.3.3.</b> Página de cupones de un usuario de la variante A: el cupón de 5 % en toda la tienda cuesta 100 SafeCoins; los demás cupones mantienen su precio. <b>Fuente</b>: Elaboración propia</i></p>
</div>

<div align="center">
  <img src="../../assets/images/chapter-8/cupones-variante-B.png" alt="Cupones en la variante de 150 monedas" width="760"/>
  <p><i><b>Figura 8.3.4.</b> Variante B (control): el mismo cupón cuesta 150 SafeCoins, el precio del catálogo. <b>Fuente</b>: Elaboración propia</i></p>
</div>

<div align="center">
  <img src="../../assets/images/chapter-8/cupones-variante-C.png" alt="Cupones en la variante de 200 monedas" width="760"/>
  <p><i><b>Figura 8.3.5.</b> Variante C: el cupón cuesta 200 SafeCoins y el saldo ganado en una simulación no alcanza para canjearlo. <b>Fuente</b>: Elaboración propia</i></p>
</div>

<div align="center">
  <img src="../../assets/images/chapter-8/panel-experimentos.png" alt="Panel de experimentos del administrador" width="760"/>
  <p><i><b>Figura 8.3.6.</b> Panel de experimentos del administrador: usuarios por variante y avance de la muestra planificada, sin resultados. Los números son de la base de datos desechable de las pruebas de sistema. <b>Fuente</b>: Elaboración propia</i></p>
</div>

#### Deployment Evidence

El frontend se publica en GitHub Pages con `angular-cli-ghpages` y el backend se despliega en Render al integrar en `main`. Con la configuración por defecto, el experimento de la guía queda encendido y el del precio del cupón apagado (8.3.3), y un interruptor general (`SAFESTEP_EXPERIMENTS_ENABLED`) permite apagar todo el seguimiento. La publicación la hace el equipo al subir `main`, y la verificación posterior consiste en abrir la aplicación publicada con un usuario nuevo y comprobar la guía.

<div align="center">
  <img src="../../assets/images/chapter-8/publicado-aviso-y-guia-paso-1.png" alt="Aviso de uso de datos y guía de bienvenida, paso 1" width="900"/>
  <p><i><b>Figura 8.3.7.</b> Aplicación publicada en Render: el dashboard de un usuario nuevo muestra el aviso de uso de datos (con «No quiero participar» y «Entendido») y, debajo, el paso 1 de 3 de la guía de bienvenida. <b>Fuente</b>: Elaboración propia</i></p>
</div>

<div align="center">
  <img src="../../assets/images/chapter-8/publicado-guia-paso-2.png" alt="Guía de bienvenida, paso 2" width="900"/>
  <p><i><b>Figura 8.3.8.</b> Aplicación publicada: paso 2 de 3 de la guía («Gana y gasta SafeCoins»). <b>Fuente</b>: Elaboración propia</i></p>
</div>

<div align="center">
  <img src="../../assets/images/chapter-8/publicado-guia-paso-3.png" alt="Guía de bienvenida, paso 3" width="900"/>
  <p><i><b>Figura 8.3.9.</b> Aplicación publicada: paso 3 de 3 de la guía («Completa misiones»), cuyo botón final cierra la guía. <b>Fuente</b>: Elaboración propia</i></p>
</div>

Las capturas las tomó el equipo en la aplicación publicada, con un usuario nuevo, después del despliegue del 30 de noviembre de 2026.

#### Aviso de uso de datos y participación voluntaria

El 30 de noviembre de 2026, al revisar lo publicado en Render, se vio que el frontend ya enviaba eventos de uso de todas las personas con sesión y que no existía ni un aviso ni una política que lo explicara. Se agregó:

- **Aviso en el dashboard (`ExperimentNotice`).** La primera vez que un jugador entra a la aplicación, justo después de registrarse o iniciar sesión, ve una tarjeta que dice qué se registra (pantallas vistas, avance de las simulaciones y el motivo de abandono, con una clave seudónima y sin nombre ni correo), para qué se usa (mejorar el producto, incluso mostrar una pantalla distinta a algunas personas), cuándo se eliminan los registros (90 días después de cerrar el experimento) y cómo pedir que se borren antes, con un enlace a la sección de privacidad de los términos. Tiene dos botones: «Entendido» y «No quiero participar». No bloquea nada: es una tarjeta en la página, no una ventana (Figura 8.3.7).
- **Qué hace «No quiero participar».** `ConsentStore` guarda la decisión por cuenta en el navegador. Desde ese momento `EventTracker` deja de registrar eventos, se descartan los que estaban en cola y `ExperimentStore` deja de mostrar la guía de bienvenida. Las cuentas de administración nunca ven el aviso porque no se registran.
- **Términos y condiciones, versión 1.1.** La sección 9 (Privacidad) agrega tres filas: *registro de uso y experimentos*, *participación voluntaria* y *plazo de eliminación*. El enlace del aviso lleva directo a esa sección (`#privacidad`), y la casilla de registro de la pantalla de acceso ahora menciona el registro de uso.
- **Pruebas.** 10 pruebas unitarias nuevas (el almacén de la decisión, el componente y el rastreador, que no registra nada tras rechazar) y 2 escenarios de sistema (aceptar el aviso; rechazarlo y dejar de ver la guía). La suite quedó en 43 pruebas unitarias y 31 escenarios de sistema, todos aprobados.

**Límites.** La decisión vive en el navegador: si la persona entra desde otro navegador, el aviso vuelve a aparecer y, mientras no responda, el registro continúa. La asignación de variante (clave seudónima y variante) se guarda en el servidor aunque la persona rechace después. La eliminación automática a los 90 días **no está programada todavía**; hoy se haría a pedido.

#### Mejoras pendientes del frontend

- Un pipeline de Jenkins para el frontend (`ng test`, `ng build` y las pruebas de sistema).
- Emitir los 5 eventos que faltan (`reward_preview_viewed`, `streak_updated`, `product_suggestion_shown`, `product_opened`, `product_added_to_cart`) cuando se construyan las tarjetas Q2, Q6 y Q8.
- El criterio «exportar datos agregados» de US65 se cumple con el CSV de conteos por variante; la exportación de eventos completos queda para cuando haya un experimento cerrado con datos reales.

### 8.3.3.4. Implemented To-Be Native-Mobile Application Evidence

**La aplicación Android no participa en esta iteración.** La decisión del equipo (8.1.1) fue limitar los experimentos a la aplicación web: la aplicación Android 1.0.0 (5.2.5) todavía no emite eventos de analítica y tampoco incluye la guía, la pregunta de salida ni el precio de cupón por variante. No hay commits de este Sprint en `safeStept-android`.

Lo que se construyó queda listo para cuando se decida incorporarla, porque el backend ya acepta `platform = mobile` y el esquema de eventos es el mismo (8.2.8). Para que Android participe haría falta: (1) un cliente de eventos equivalente al `EventTracker` (cola, lotes y un reintento), (2) la llamada a `GET /api/v1/experiments/me` al iniciar sesión, (3) la guía de bienvenida y la pregunta de salida como pantallas, y (4) que la lista de cupones del cliente use el precio que devuelve el backend, que ya es el de la variante del usuario. Mientras tanto, los resultados de 8.4 se refieren solo a la web.

### 8.3.3.5. Implemented To-Be RESTful API and/or Serverless Backend Evidence

El backend (`safestept-backend`, Spring Boot 4) incorpora un séptimo bounded context, **`experimentation`**, con las cuatro capas habituales (`domain`, `application`, `infrastructure`, `interfaces`), y modifica el contexto `commerce` para que el precio del primer cupón dependa de la variante. Ambos se comunican mediante una fachada ACL (`ExperimentationContextFacade`), igual que el resto de los contextos.

| Bounded context | Responsabilidad | Piezas nuevas |
| --- | --- | --- |
| `experimentation` | Eventos de uso, variantes y avance de los experimentos | Agregados `UsageEvent`, `ExitFeedback` y `ExperimentAssignment`; catálogo del plan de seguimiento; `VariantAssigner`, `UserKeyService` y `ExperimentCatalog`; servicios de comandos y consultas; 3 tablas JPA |
| `commerce` | Precio del primer cupón | `CouponPricing`; el comando de canje admite un precio y la lista de cupones se calcula por usuario |
| `shared` | Rol del usuario autenticado | `CurrentUserService.isAdmin()` |

#### Decisiones de diseño relevantes

- **Clave seudónima.** El backend calcula la clave del usuario (SHA-256 con sal de su nombre de usuario, 16 caracteres) y **rechaza cualquier evento cuya clave no corresponda al usuario autenticado**, de modo que un cliente no puede escribir datos a nombre de otro.
- **Datos mínimos.** Cada evento solo admite las propiedades definidas en 8.2.8; cualquier otra (por ejemplo un correo) se rechaza. El texto libre de la pregunta de salida se separa del evento y se guarda en `exit_feedbacks`, atado solo a la clave.
- **Un evento inválido no daña el lote.** La respuesta cuenta los eventos aceptados, los duplicados (por `eventId`) y los rechazados con su motivo; el lote admite hasta 100 eventos.
- **Asignación estable.** La variante depende solo del nombre del experimento y la clave del usuario; se guarda la primera vez que se pide y desde entonces se devuelve la guardada. Un administrador siempre recibe la experiencia estándar y no se registra.
- **Avance sin resultados.** El endpoint de avance (solo administrador) devuelve usuarios por variante y porcentaje de la muestra planificada, nunca resultados.

- **Interruptor general.** `SAFESTEP_EXPERIMENTS_ENABLED` (por defecto `true`) detiene a la vez el registro de eventos y la asignación de variantes, y deja inactivos todos los experimentos; sirve para apagar el seguimiento en producción si hace falta. Se añadió el 30 de noviembre, porque hasta entonces el registro no dependía de ningún experimento activo.

#### Commits del Sprint 7 en el backend

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| --- | --- | --- | --- | --- | --- |
| safestept-backend | feature/experiment-event-tracking | 5e3eb06 | style(monitoring): wrap the comment lines that exceeded the Checkstyle limit of 100 characters | Corrige dos líneas de comentario de 7.4 que hacían fallar la etapa de Checkstyle del pipeline | 26/11/2026 |
| safestept-backend | feature/experiment-event-tracking | 38b1a66 | feat(experiments): record usage events and assign stable experiment variants | Contexto `experimentation`: eventos, variantes, clave seudónima, texto libre aparte y avance para el administrador (TS32, TS33, US62, US65) | 26/11/2026 |
| safestept-backend | feature/coupon-price-experiment | b2bc957 | feat(experiments): charge the first coupon at the price of the user's experiment variant | El primer cupón se lista y se canjea a 100, 150 o 200 SafeCoins según la variante (US63) | 26/11/2026 |
| safestept-backend | feature/experiment-analysis-scripts | b40323c | feat(experiments): add scripts that simulate usage events and analyse the experiments | Scripts de simulación y análisis con pruebas (8.4) | 26/11/2026 |
| safestept-backend | feature/experiments-general-switch | 6b6e04f | feat(experiments): add a general switch that stops the usage records and every experiment | `SAFESTEP_EXPERIMENTS_ENABLED` detiene el registro de eventos y la asignación de variantes; 1 prueba nueva | 30/11/2026 |

#### Testing Suite Evidence

La suite del backend pasó de 265 a **296 pruebas** (23 unitarias y 8 escenarios BDD nuevos), todas aprobadas. La regla de cobertura de JaCoCo se cumple (93.9 % de instrucciones en total y 93.7 % en el contexto nuevo) y Checkstyle informa 0 observaciones.

| Clase de prueba | Pruebas | Comportamiento |
| --- | :-: | --- |
| `VariantAssignerTest` | 5 | El mismo usuario recibe siempre la misma variante; con 30,000 usuarios la proporción es cercana a un tercio y a una mitad; dos experimentos son independientes; un experimento cerrado da la experiencia estándar |
| `UserKeyServiceTest` | 2 | La clave es estable, corta y no revela el nombre; cambia con el usuario y con la sal |
| `ExperimentationCommandServiceImplTest` | 10 | Guarda un lote válido; ignora duplicados; rechaza un evento inválido sin afectar a los demás (nombre desconocido, clave ajena, propiedades no permitidas, campos faltantes); separa el texto libre; rechaza un motivo fuera de las cinco opciones; asigna y registra una vez; devuelve la asignación guardada; trata a un usuario excluido y a un experimento cerrado |
| `ExperimentationQueryServiceImplTest` | 1 | El avance muestra usuarios y porcentaje de la muestra, nada más |
| `CouponPricingTest` | 3 | El primer cupón cuesta 100, 150 o 200 según la variante; el control sigue al catálogo; los demás cupones no consultan el experimento |
| `CommerceCouponRedemptionCommandServiceTest` | +1 | El canje cobra el precio de la variante cuando se indica |
| `experiment-tracking.feature` (BDD) | 8 | Variante estable; lote válido; evento repetido; evento desconocido; clave de otro usuario; visitante anónimo (401); administrador ve el avance; jugador sin permiso (403) |

```gherkin
@experiments @TS32 @TS33 @US65
Feature: Usage events and experiment variants

  Scenario: A player always receives the same variant
    Given a signed-in player
    When the player asks for their experiment variants twice
    Then both answers are identical
    And the welcome guide variant is "A" or "B"

  Scenario: An event with an unknown name is rejected without affecting the rest
    Given a signed-in player
    When the player sends the events "coupon_viewed" and "page_scrolled"
    Then 1 events were accepted and 1 were rejected
    And the rejected event reason is "unknown-event"

  Scenario: A player cannot send events for another user
    Given a signed-in player
    When the player sends an event with the key of another user
    Then 0 events were accepted and 1 were rejected
    And the rejected event reason is "user-key-mismatch"

  Scenario: A regular player cannot open the experiment progress
    Given a signed-in player
    When the player opens the experiment progress
    Then the response status is 403
```

**Verificación en la base de datos de la corrida de sistema.** Tras la primera corrida completa de las pruebas de sistema, la base de datos desechable contenía eventos de siete tipos distintos, 67 asignaciones del experimento de precio (A, B y C) y 67 del de la guía (A y B). En la corrida siguiente, ya con los eventos de cierre enviados al instante, aparecieron también `simulation_exit_reason`, `welcome_guide_dismissed` y `coupon_redeemed`. El flujo completo —navegador, backend y base de datos— funciona de extremo a extremo.

#### Services Documentation Evidence

Los endpoints nuevos se documentan con OpenAPI y aparecen en Swagger UI bajo la etiqueta *Experiments*.

| Endpoint | Acción | Acceso | Respuesta |
| --- | --- | --- | --- |
| `/api/v1/analytics/events` | `POST` con `{ "events": [ ... ] }` (hasta 100 eventos) | Usuario autenticado | `200`: `{ "accepted": n, "duplicates": n, "rejected": [ { "eventId", "reason" } ] }` |
| `/api/v1/experiments/me` | `GET` | Usuario autenticado | `200`: `{ "userKey", "assignments": { "welcome-guide": "B", ... }, "active": { ... } }` |
| `/api/v1/experiments/progress` | `GET` | Solo `ROLE_ADMIN` (403 en otro caso) | `200`: lista con, por experimento, `plannedPerVariant` y usuarios y porcentaje por variante |
| `/api/v1/commerce/coupons` | `GET` (modificado) | Público; calculado para el usuario si hay sesión | El primer cupón trae el precio de la variante del usuario |
| `/api/v1/commerce/coupons/{couponId}/redeem` | `POST` (modificado) | Usuario autenticado | Cobra el precio de la variante para el primer cupón |

Motivos de rechazo de un evento: `missing-event-id`, `unknown-event`, `missing-user-key`, `user-key-mismatch`, `missing-session`, `invalid-platform`, `missing-occurred-at`, `invalid-properties` e `invalid-reason`.

<div align="center">
  <img src="../../assets/images/chapter-8/swagger-experimentos.png" alt="Swagger de los endpoints de experimentos" width="760"/>
  <p><i><b>Figura 8.3.10.</b> Documentación Swagger de los endpoints de eventos, variantes y avance de los experimentos. <b>Fuente</b>: Elaboración propia</i></p>
</div>

#### Hallazgo de calidad: Checkstyle del monitoreo

Al empezar a trabajar en el Sprint 7 se ejecutó `mvn checkstyle:check` y se encontraron **dos líneas de comentario de más de 100 caracteres** introducidas en 7.4 (configuración de seguridad de las métricas) que ya estaban en `main`: la etapa de Checkstyle del pipeline de Jenkins habría fallado. Se corrigieron en un commit propio (`5e3eb06`) antes de continuar. La lección es ejecutar `checkstyle:check` junto con `verify` en cada rama; el comando `verify` por sí solo no lo incluye.

### 8.3.3.6. Team Collaboration Insights

El Sprint 7 se narra completo en 5.2.1.7. Las 23 tareas de 8.3.3.1 (63 horas) se repartieron entre los cinco integrantes con una carga parecida, y los tres frentes del monitoreo de 7.4 también se repartieron:

| Integrante | Tareas del Sprint 7 | Horas |
| --- | --- | :-: |
| Palacios Jáuregui, Kalid Jesus | T-701, T-702, T-703 y T-716 (registro de eventos y texto libre aparte) | 12 |
| Sanchez Arenas, Manuel Angel | T-704, T-707, T-710, T-721 y T-722 (pruebas del registro, de la asignación, del rastreador y de sistema) | 13 |
| Tello Palacios, Fabrizio Rafael | T-705, T-706, T-713, T-715, T-717 y T-719 (asignación de variantes, precio del cupón, eventos de simulación y avance) | 13 |
| Aylas De La Cruz, Paulo Smit | T-708, T-709, T-718 y T-720 (rastreador, variantes y panel de experimentos en el frontend) | 12 |
| Melgarejo Quiroz, Josep Eliu | T-711, T-712, T-714 y T-723 (guía de bienvenida, pregunta de salida y análisis con datos simulados) | 13 |

Este reparto es el **acuerdo de responsabilidades** del equipo. El historial de Git de esta iteración no lo refleja: todos los commits de las ramas de código y del informe figuran con la cuenta de **Melgarejo Quiroz, Josep Eliu**, porque las ramas se integraron desde un solo equipo de trabajo; la autoría por persona no se puede comprobar con los commits.

| Repositorio | Commits del Sprint 7 (sin contar integraciones) | Integraciones | Cuenta de Git |
| --- | :-: | :-: | --- |
| `safestept-backend` | 4 (experimentos) y 4 (monitoreo) | 4 | Melgarejo Quiroz, Josep Eliu |
| `safestept-frontend` | 6 | 6 | Melgarejo Quiroz, Josep Eliu |
| `safeStept-report` | los de 7.4 y de 8.3 a 8.6 | — | Melgarejo Quiroz, Josep Eliu |

Las acciones de cada integrante en la iteración están en el Student Outcome.

## Matriz de Evaluación Ética y de Impacto

La matriz sigue el Anexo F del curso y evalúa la plataforma **con los experimentos incorporados**, no solo el producto anterior. Cada fila nombra un riesgo o impacto real de SafeStep, a quién afecta y qué decisión de diseño lo atiende; las acciones marcadas con ✔ ya están en el código y las marcadas con ○ son compromisos pendientes.

| Dimensión / Criterio a evaluar | Identificación de riesgos e impactos (positivos y negativos) | Evaluación del impacto (¿a quién afecta y cuál es la magnitud?) | Estrategias de mitigación y acciones de diseño |
| --- | --- | --- | --- |
| **1. Salud pública y seguridad** | **Negativo:** SafeStep enseña primeros auxilios; un cambio de una regla educativa (umbral de aprobación de Q9, orden de las respuestas) podría hacer que una persona aprenda un procedimiento mal y lo aplique en una emergencia real. Los experimentos con recompensas podrían premiar completar rápido en vez de aprender bien.<br>**Positivo:** más personas practican y más veces. | Afecta a los usuarios y, indirectamente, a quienes ellos auxilien. Magnitud alta pero improbable. | ✔ Los experimentos ejecutados no tocan el contenido médico ni la corrección de las respuestas: solo cambian una guía, una pregunta de salida y un precio. ✔ Q9 (umbral de aprobación) se difirió porque modifica una regla educativa y exige revisión previa (8.2.5). ✔ La métrica de salud M16 vigila que la precisión no baje. ○ Cualquier experimento futuro sobre contenido pasa por la revisión de un brigadista. |
| **2. Inclusión y accesibilidad** | **Negativo:** la guía y la pregunta de salida añaden elementos que un lector de pantalla o un teléfono antiguo podrían no manejar bien; si la guía es la única explicación de las monedas, quien la omite queda en desventaja. Las personas con baja alfabetización digital (comunidades vecinales) pueden no entender la pregunta.<br>**Positivo:** la guía ataca el problema de 6.3 (el sistema de monedas no se entendía). | Afecta a usuarios de los tres segmentos, en especial comunidades vecinales y personas con discapacidad visual. | ✔ Ambas piezas usan componentes de Angular Material (con soporte de teclado y roles ARIA propios), no bloquean la salida y se pueden omitir; no se auditaron todavía con un lector de pantalla. ✔ La guía se puede omitir y el dashboard explica las monedas por sí mismo. ✔ Los textos están en español e inglés y en lenguaje sencillo. ○ Auditar la guía y el diálogo con un lector de pantalla y con el estándar WCAG 2.2 AA antes de abrir el experimento al público. |
| **3. Impacto social y cultural** | **Negativo:** una economía de monedas puede empujar a «farmear» simulaciones por recompensa en lugar de aprender; mostrar precios distintos a personas de una misma comunidad puede generar desconfianza si lo comentan entre vecinos.<br>**Positivo:** aumentar la práctica de primeros auxilios mejora la respuesta de la comunidad ante emergencias. | Afecta a comunidades vecinales y grupos de estudiantes, donde los usuarios se conocen. | ✔ Aviso en la aplicación, la primera vez que se entra, de que las pantallas pueden variar para mejorar el producto y de qué se registra (8.2.6), con la opción «No quiero participar» (implementado el 30 de noviembre). ✔ El experimento de precio es corto y, al cerrarse, todos pasan al precio estándar. ○ Al cerrar Q7, **reembolsar la diferencia en SafeCoins** a quienes pagaron más que el precio que se adopte, para que nadie quede perjudicado por haber estado en una variante. |
| **4. Impacto económico** | **Negativo:** el precio del cupón decide cuánto vale el esfuerzo del usuario; un precio mal calibrado puede devolver más descuentos de los sostenibles para los comercios aliados o dejar las monedas sin valor. **Positivo:** conocer qué precio funciona evita decidirlo a ciegas. | Afecta a los usuarios (valor de sus monedas) y a la economía del producto; no afecta dinero real, porque las SafeCoins no tienen valor monetario. | ✔ Los experimentos no tocan pagos con Stripe ni precios en soles. ✔ La métrica M5 (monedas emitidas frente a gastadas) se vigila como métrica de salud. ✔ El precio se limita a un cupón de 5 % y a tres valores. ○ Acordar con los comercios aliados un tope de descuentos antes de adoptar el precio más bajo. |
| **5. Impacto ambiental (antrópico)** | **Negativo:** guardar y enviar eventos consume energía y almacenamiento; un seguimiento excesivo es un gasto que no se justifica.<br>**Positivo:** medir antes de construir evita desarrollar funciones que nadie usa. | Afecta marginalmente a la infraestructura en la nube; magnitud baja. | ✔ Los eventos se envían en lotes de hasta 50 (en lugar de una petición por evento) y solo se emiten los 12 que los experimentos necesitan. ✔ Los eventos se eliminan 90 días después de cerrar el experimento (8.2.8). ✔ Los administradores no generan eventos. ○ Programar la eliminación automática de los eventos vencidos. |
| **6. Enfoque global** | **Negativo:** los datos de uso viajan a servicios de nube de terceros (Render y GitHub Pages), probablemente fuera del Perú; la Ley N.° 29733 de Protección de Datos Personales del Perú exige consentimiento y finalidad clara; usuarios de otros países quedarían bajo otra normativa.<br>**Positivo:** un diseño con datos mínimos sirve para cualquier país. | Afecta a la privacidad de todos los usuarios. | ✔ **Datos mínimos y seudónimos:** el evento lleva una clave derivada con sal y nunca el nombre ni el correo; propiedades fuera del esquema se rechazan. ✔ El texto libre se guarda aparte y solo con la clave. ✔ El backend impide escribir eventos con la clave de otra persona. ✔ Los Términos y Condiciones (versión 1.1) explican el registro de uso, la participación voluntaria y cómo pedir el borrado (sección 9); el aviso enlaza a esa sección. ○ Programar la eliminación automática de los registros a los 90 días. |
| **7. Revelación de peligros y responsabilidad** | **Riesgo identificado:** durante el trabajo se detectó que dos líneas de 7.4 habían dejado el pipeline en rojo y que el puerto de pruebas de sistema chocaba con el de métricas; también, que un experimento de precios puede percibirse como trato desigual. **Riesgo de proceso:** los resultados de 8.4 son **simulados**; presentarlos como reales sería una falta de integridad. | Afecta a la confiabilidad del producto y a la honestidad hacia el profesor y los usuarios. | ✔ Los hallazgos se corrigieron y se documentaron (8.3.3.3 y 8.3.3.5). ✔ Todo resultado simulado se rotula como tal en 8.4 y los scripts son reproducibles. ✔ Si un experimento empeora una métrica de salud por razones técnicas, se detiene sin mirar la medida principal (8.2.6). ○ Informar a los usuarios, al cerrar cada experimento, qué se probó y qué se decidió (Shareback, 8.5). |

## 8.3.4. To-Be Validation Interviews

Las entrevistas de validación To-Be comprueban con personas de los tres segmentos objetivo si las tres experiencias nuevas (la guía, la pregunta de salida y el precio del cupón) se entienden y resultan aceptables. Complementan los números de 8.4: un experimento dice *cuánto* cambia una conducta, la entrevista dice *por qué*. También cumplen la parte cualitativa de Q5, que pide 8 entrevistas breves a quienes abandonan una simulación (8.1.5).

### 8.3.4.1. Diseño de Entrevistas

**Objetivos.** (1) Comprobar si la guía de bienvenida explica con claridad XP, SafeCoins y misiones, y si los tres pasos son los necesarios. (2) Comprobar que la pregunta de salida no resulta intrusiva y que sus cinco opciones cubren los motivos reales. (3) Comprobar cómo se percibe el precio del cupón y si ver un precio distinto al de otra persona genera desconfianza. (4) Profundizar los motivos de abandono (Q5).

**Participantes.** De 3 a 5 personas por segmento (estudiantes universitarios, comunidades vecinales y brigadistas, 1.3), de 9 a 15 en total, preferentemente de quienes ya participaron en las entrevistas de 6.3 para ver si el problema #1 de esa evaluación (el sistema de monedas no queda explicado) se resolvió. Para Q5 se invita a quienes abandonaron una simulación y aceptaron ser contactados.

**Formato.** Sesión individual de 25 minutos por videollamada, grabada con permiso, con la aplicación publicada o el entorno de pruebas. Se usa un usuario de prueba para cada variante, de modo que la persona vea las tres experiencias sin que eso afecte a los datos reales.

**Flujos de usuario que se evalúan.**

| Flujo | Recorrido | Historia | Tarea que se pide |
| --- | --- | --- | --- |
| F1 | Registro, dashboard con la guía de bienvenida y primera simulación | US64 | «Explique con sus palabras para qué sirven las SafeCoins y las misiones» |
| F2 | Simulación iniciada y salida anticipada, con la pregunta de salida | US62 | «Salga de la simulación cuando quiera y responda lo que le parezca» |
| F3 | Página de cupones con el precio de su variante y canje | US63 | «Elija un cupón y diga si el precio le parece justo» |
| F4 | Solo con administradores: panel de experimentos | US65 | «Indique cuántos usuarios hay en cada variante» |

**Guía de preguntas** (principales y complementarias, formuladas sin inducir la respuesta):

| Segmento | Preguntas principales | Preguntas complementarias |
| --- | --- | --- |
| Estudiantes universitarios | ¿Qué entendió de la guía? ¿Qué cambiaría? · ¿Qué le pareció la pregunta al salir de la simulación? · ¿Cuántas monedas esperaría pagar por un cupón de 5 %? | ¿Qué otra información habría querido ver al empezar? · ¿Volvería a usar la aplicación mañana? ¿Por qué? |
| Comunidades vecinales | ¿La guía le resultó fácil de leer en el teléfono? · ¿Entendió la pregunta de salida? ¿Alguna opción le faltó? · Si un vecino pagó otro precio por el mismo cupón, ¿cómo se sentiría? | ¿Qué parte le pareció más difícil de la simulación? · ¿Con qué frecuencia podría practicar? |
| Brigadistas | ¿La guía describe bien lo que la aplicación ofrece? · ¿Qué motivo de abandono falta entre las cinco opciones? · ¿Las monedas le motivan a practicar con más rigor o a hacerlo rápido? | ¿Qué riesgo ve en premiar con monedas? · ¿Recomendaría el cupón a sus compañeros? |

**Entrevista breve de Q5 (8 personas).** Se pregunta: «Recuerde la última vez que dejó una simulación sin terminar: ¿qué estaba pasando?», «¿Qué habría hecho falta para terminarla?» y «¿Hay algo del sistema de monedas que no quedó claro?». Requiere aceptación explícita.

**Consentimiento y ética.** Al inicio se lee un guion: el propósito, que se graba, que la participación es voluntaria, que se puede omitir cualquier pregunta y que lo dicho se usa solo para mejorar SafeStep. Se registran nombres solo en el informe de las entrevistas, no en los datos de los experimentos.

**Registro y evaluación.** Por cada tarea se registran el éxito, el tiempo y los errores, y una calificación de facilidad de 1 a 7. Las sesiones se evalúan con el formato de heurísticas de usabilidad, arquitectura de información y diseño inclusivo del Anexo D, con la misma escala de severidad de 6.3.3.

### 8.3.4.2. Registro de Entrevistas

Para cada segmento se piden de 3 a 5 entrevistas, con nombres y apellidos, edad, distrito, una captura del video, el URL del video con su duración y un resumen de las principales respuestas.

**Fuente del registro.** Para esta entrega se usan las **cuatro entrevistas de validación de 6.3.2**, hechas con personas de los tres segmentos. Son las mismas entrevistas, con su video y su transcripción completa en 6.3.2; aquí se registran con el formato que pide 8.3.4. No se hicieron entrevistas nuevas para los experimentos.

<table align="center">
    <tr>
        <td colspan="2" align="center">
            <b>Entrevista de Validación N° 2</b> (6.3.2)
        </td>
    </tr>
    <tr>
        <td width="30%" align="center">
            <img src="../../assets/images/chapter-5/Vivian.png" width="180">
        </td>
        <td width="70%">
            <b>Entrevistado</b>: Vivian Paredes <br/>
            <b>Entrevistador</b>: Josep Melgarejo <br/>
            <b>Duración</b>: 12:34 <br/>
            <b>Género</b>: Femenino <br/>
            <b>Edad</b>: 22 años <br/>
            <b>Segmento</b>: Estudiante universitario<br/>
            <b>Lugar de Residencia</b>: Chorrillos<br/>
        </td>
    </tr>
    <tr>
        <td colspan="2" align="center">
            Link de la entrevista: <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u202315165_upc_edu_pe/IQCL5jTx-skXTo0-TpL3it1kAe_J86duOpp7QmsUrMbwsUg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=BcA9Ee" style="word-break: break-all; overflow-wrap: anywhere;">https://upcedupe-my.sharepoint.com/:v:/g/personal/u202315165_upc_edu_pe/IQCL5jTx-skXTo0-TpL3it1kAe_J86duOpp7QmsUrMbwsUg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=BcA9Ee</a>
        </td>
    </tr>
    <tr>
        <td colspan="2" align="center">
            <img src="../../assets/images/chapter-5/VivianInterview.png" width="500">
        </td>
    </tr>
    <tr>
        <td colspan="2" align="center">
            <b>Resumen de las respuestas:</b>
        </td>
    </tr>
    <tr>
        <td colspan="2">
Impresión positiva y navegación sencilla. Dijo que al inicio la parte de monedas y recompensas «podría explicarse un poco más», aunque «después de usarla se entiende mejor». Cree que la gamificación vuelve el aprendizaje más dinámico. Calificó la utilidad con 5, la facilidad con 4 y la confianza con 4, y la usaría y la recomendaría.
        </td>
    </tr>
</table>

<table align="center">
    <tr>
        <td colspan="2" align="center">
            <b>Entrevista de Validación N° 1</b> (6.3.2)
        </td>
    </tr>
    <tr>
        <td width="30%" align="center">
            <img src="../../assets/images/chapter-5/Luciana.png" width="180">
        </td>
        <td width="70%">
            <b>Entrevistado</b>: Luciana Celeste Sanchez Silva <br/>
            <b>Entrevistador</b>: Josep Melgarejo <br/>
            <b>Duración</b>: 14:07 <br/>
            <b>Género</b>: Femenino <br/>
            <b>Edad</b>: 21 años <br/>
            <b>Segmento</b>: Comunidad vecinal<br/>
            <b>Lugar de Residencia</b>: San Miguel<br/>
        </td>
    </tr>
    <tr>
        <td colspan="2" align="center">
            Link de la entrevista: <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u202315165_upc_edu_pe/IQAyHQ9zYCXpTK-6YH-8ZX6DAaCHFlV8RjsE_FTgyGTXgyg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=XugCte" style="word-break: break-all; overflow-wrap: anywhere;">https://upcedupe-my.sharepoint.com/:v:/g/personal/u202315165_upc_edu_pe/IQAyHQ9zYCXpTK-6YH-8ZX6DAaCHFlV8RjsE_FTgyGTXgyg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=XugCte</a>
        </td>
    </tr>
    <tr>
        <td colspan="2" align="center">
            <img src="../../assets/images/chapter-5/LucianaInterview.png" width="500">
        </td>
    </tr>
    <tr>
        <td colspan="2" align="center">
            <b>Resumen de las respuestas:</b>
        </td>
    </tr>
    <tr>
        <td colspan="2">
Entendió la propuesta con claridad y recorrió la aplicación sin dificultad. Lo más útil le pareció las simulaciones y su retroalimentación. Señaló que la parte de recompensas y monedas «podría necesitar una pequeña explicación» al inicio, para saber cómo se ganan y para qué sirven. Dijo que las misiones y las monedas dan sentido de avance, que la tienda es útil y que la usaría y la recomendaría; sugirió más respaldo de instituciones.
        </td>
    </tr>
</table>

<table align="center">
    <tr>
        <td colspan="2" align="center">
            <b>Entrevista de Validación N° 3</b> (6.3.2)
        </td>
    </tr>
    <tr>
        <td width="30%" align="center">
            <img src="../../assets/images/chapter-5/validation-entrevista-rodrigo.png" width="180">
        </td>
        <td width="70%">
            <b>Entrevistado</b>: Rodrigo Andres Gonzales Portugal <br/>
            <b>Entrevistador</b>: Angel Thyago Flores Eusebio <br/>
            <b>Duración</b>: 6:24 <br/>
            <b>Género</b>: Masculino <br/>
            <b>Edad</b>: 20 <br/>
            <b>Segmento</b>: Comunidad vecinal<br/>
            <b>Lugar de Residencia</b>: Lima<br/>
        </td>
    </tr>
    <tr>
        <td colspan="2" align="center">
            Link de la entrevista: <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231b781_upc_edu_pe/IQB9y3zKDB4MQ6OIm5edG54IAYUEwJSO7r1IzjdVk2xAfb4?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=Wcf3ss" style="word-break: break-all; overflow-wrap: anywhere;">https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231b781_upc_edu_pe/IQB9y3zKDB4MQ6OIm5edG54IAYUEwJSO7r1IzjdVk2xAfb4?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=Wcf3ss</a>
        </td>
    </tr>
    <tr>
        <td colspan="2" align="center">
            <img src="../../assets/images/chapter-5/validation-entrevista-rodrigo2.png" width="500">
        </td>
    </tr>
    <tr>
        <td colspan="2" align="center">
            <b>Resumen de las respuestas:</b>
        </td>
    </tr>
    <tr>
        <td colspan="2">
Impresión positiva; necesitó unos minutos para familiarizarse. Señaló que los puntos, las monedas y las recompensas podrían explicarse mejor y que sería útil indicar desde el comienzo cómo se consiguen y para qué sirven; también, que algunas opciones de las simulaciones podrían usar palabras más sencillas. Cree que las misiones motivarían a jóvenes y familias y que la tienda ayuda a saber qué botiquines tener en casa.
        </td>
    </tr>
</table>

<table align="center">
    <tr>
        <td colspan="2" align="center">
            <b>Entrevista de Validación N° 4</b> (6.3.2)
        </td>
    </tr>
    <tr>
        <td width="30%" align="center">
            <img src="../../assets/images/chapter-5/Juan.jpg" width="180">
        </td>
        <td width="70%">
            <b>Entrevistado</b>: Juan Miguel Barrios Casanova <br/>
            <b>Entrevistador</b>: Mathias Enrique Sánchez Espinoza <br/>
            <b>Duración</b>: 09:38 <br/>
            <b>Género</b>: Masculino <br/>
            <b>Edad</b>: 20 <br/>
            <b>Segmento</b>: Brigadista<br/>
            <b>Lugar de Residencia</b>: Lima - San Miguel<br/>
        </td>
    </tr>
    <tr>
        <td colspan="2" align="center">
            Link de la entrevista: <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231c524_upc_edu_pe/IQBUW35fykXxQa3Zw5aIlyysAZ9SJmB69--ppxUl8eElCLQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=VIEHA9" style="word-break: break-all; overflow-wrap: anywhere;">https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231c524_upc_edu_pe/IQBUW35fykXxQa3Zw5aIlyysAZ9SJmB69--ppxUl8eElCLQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=VIEHA9</a>
        </td>
    </tr>
    <tr>
        <td colspan="2" align="center">
            <img src="../../assets/images/chapter-5/JuanInterview.jpg" width="500">
        </td>
    </tr>
    <tr>
        <td colspan="2" align="center">
            <b>Resumen de las respuestas:</b>
        </td>
    </tr>
    <tr>
        <td colspan="2">
Se presentó como persona que se especializa en primeros auxilios y trabaja con la Municipalidad de Lima. No encontró nada confuso. Valoró las simulaciones como bien centradas en lo que se necesita aprender, y opinó que las misiones y los objetos que se pueden conseguir despiertan la competitividad y mantienen a la gente usando la aplicación. Dijo que la usaría y la recomendaría.
        </td>
    </tr>
</table>

**Cobertura por segmento.**

| Segmento | Entrevistas pedidas | Entrevistas registradas | Estado |
| --- | :-: | :-: | --- |
| Estudiantes universitarios | 3 a 5 | 1 | Por debajo del mínimo |
| Comunidades vecinales | 3 a 5 | 2 | Por debajo del mínimo |
| Brigadistas | 3 a 5 | 1 | Por debajo del mínimo |

Ningún segmento llega a las tres entrevistas mínimas; con cuatro entrevistas en total, el registro es **más pequeño de lo que pide el curso**. Los videos están en 6.3.2 como entrevistas separadas, no como un solo video editado.

**Qué responden estas entrevistas y qué no.**

- **Q1, guía de bienvenida (objetivo 1 de 8.3.4.1).** Tres de las cuatro personas (una estudiante y dos de comunidades vecinales) dijeron, sin que se les preguntara por las monedas, que esa parte «podría explicarse mejor» al inicio; la cuarta, el brigadista, no la encontró confusa. Es el mismo hallazgo que el problema #1 de 6.3.3 y el motivo por el que se construyó la guía. Sirve como **antecedente** de Q1: nadie vio la guía.
- **Pregunta de salida y precio del cupón (objetivos 2 y 3).** No se cubren: las entrevistas se hicieron antes de construir la pregunta de salida y la página de cupones con precios por variante, y no se les preguntó por ellas.
- **Motivos de abandono (Q5, objetivo 4).** No se cubren: nadie de los entrevistados abandonó una simulación en la sesión, y las 8 entrevistas breves que pide Q5 no se hicieron.
- **Contraste con 8.4.** El sentido del hallazgo (explicar las monedas al empezar ayuda) coincide con el efecto que muestra el experimento Q1 con datos simulados (+16.5 puntos de activación). Como esos datos son simulados y las cuatro entrevistas son un registro pequeño, no se confirman una a otra: la coincidencia sugiere una dirección, no la demuestra.

Las características de cada persona (dispositivo, navegador y actitud ante las monedas) no se registraron en 6.3.2, de modo que este registro no las incluye.
