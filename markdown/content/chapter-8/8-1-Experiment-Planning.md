# 8.1. Experiment Planning

Este capítulo aplica el enfoque **Experiment-Driven Product Development (XDPD)** de Paul Rissen a SafeStep. En XDPD la pregunta, y no la solución, es el punto de partida: primero se reúne la materia prima (ideas, afirmaciones, supuestos y vacíos de conocimiento), luego se formulan preguntas que se pueden responder con un experimento, se priorizan y, por cada pregunta, se redacta una **Experiment Card**. Siguiendo el plan de experimentación XDPD de la clase, la tarjeta de cada experimento es **autosuficiente**: reúne en siete campos numerados la pregunta, la motivación, lo más simple útil, la hipótesis, las medidas, las condiciones y la escala, de modo que el diseño de cada experimento se lee en un solo lugar (8.1.5). La sección 8.2 reúne lo que es común a todos (catálogo de métricas, cálculos y reglas de decisión, métodos y herramienta, indicadores y plan de seguimiento) y las historias de usuario que se derivan de las preguntas priorizadas están en 8.3. La estructura recorre tres tramos del libro de Rissen: la planificación (8.1.1 a 8.1.4), las hipótesis, las medidas y las condiciones (campos 4 a 6 de cada tarjeta) y la escala y el método (campos 3 y 7).

**Eje experimental.** SafeStep ya existe como producto (capítulos 5 a 7), de modo que los experimentos no validan si la aplicación funciona, sino cómo mejorarla. El eje elegido es el **bucle de incentivos SafeCoins → cupones y repetición de práctica**: cómo las monedas, las recompensas y los cupones influyen en que una persona empiece, termine y repita simulaciones de primeros auxilios. Es el eje donde se concentran los hallazgos de las entrevistas de validación (6.3) y donde las reglas del producto contienen supuestos que nunca se han contrastado con comportamiento real.

**Alcance y datos del capítulo.** Con autorización del profesor del curso, los datos de uso de los experimentos de este capítulo (eventos, usuarios y respuestas) son **simulados**: los genera un script reproducible (`scripts/experiments/simulate_events.py`, con semilla fija) con las mismas columnas de la tabla `usage_events` del backend, y los efectos que supone se declararon en el script antes de ejecutarlo. El proceso de planificación, medición, análisis y decisión es el que se aplicaría con datos de uso reales: cuando los haya basta exportar la tabla y ejecutar el mismo script de análisis. Los resultados numéricos, en cambio, no describen el comportamiento de personas reales. Donde aparecen valores de partida (por ejemplo, «tasa base de 50 %») son **supuestos de planificación**, rotulados como tales, que deben sustituirse por mediciones antes de decidir con ellos.

## 8.1.1. As-Is Summary

**El producto hoy.** SafeStep es una aplicación web (Angular 21 y Spring Boot, publicada en Render) para practicar primeros auxilios mediante simulaciones con retroalimentación inmediata. El catálogo contiene 18 simulaciones de cuatro pasos cada una (8 de nivel Básico, 6 Intermedio y 4 Avanzado, de 9 a 22 minutos), 14 misiones, 18 insignias, una tienda de 32 productos en 14 categorías y 6 cupones de descuento. Existe un panel de administración y una página de estadísticas personales. La calidad técnica está documentada en el capítulo 6: 260 pruebas automatizadas en el backend, 15 escenarios de pruebas de sistema que recorren el flujo completo, y un pipeline de integración continua (capítulo 7).

**Cómo funciona el bucle de incentivos.** Estas son las reglas vigentes, tomadas del código:

| Elemento | Regla actual |
| --- | --- |
| Recompensa de una simulación | Cada simulación tiene una recompensa base de SafeCoins (entre 53 y 179) y de XP |
| Aprobación | Se gana SafeCoins solo si la precisión es de al menos **70 %** (3 de 4 pasos correctos) |
| Cálculo | `monedas = ⌊recompensa base × precisión × multiplicador⌋`, con `multiplicador = 1 / 2^k` y `k` = intentos aprobados previos de **esa misma simulación** (el segundo intento aprobado paga la mitad, el tercero un cuarto) |
| Cupones | 6 cupones; el más barato cuesta 120 monedas (5 % en compras desde S/ 100) y el siguiente 150 (5 % en toda la tienda); los demás llegan a 600 |
| Uso del cupón | Se canjea con monedas, queda en «Mis cupones» y se aplica en el pago |
| Misiones y rachas | Misiones diarias y semanales con bonificación de XP y monedas; insignias de racha de 7 y 30 días |

**Qué dicen los usuarios.** Las diez entrevistas exploratorias (2.2) mostraron una necesidad de práctica compartida por los tres segmentos: los estudiantes se sienten parcialmente preparados y valoran practicar; las comunidades vecinales señalan la falta de tiempo; los brigadistas piden más realismo y práctica sin esperar una emergencia. Las entrevistas de validación (6.3) concluyeron que la gamificación se percibe como motivadora, pero la evaluación heurística registró cinco problemas, todos de severidad 1 o 2:

| # | Hallazgo de 6.3 | Severidad |
| --- | --- | :-: |
| 1 | Monedas, recompensas y progreso no se explican lo suficiente en el primer uso | 2 |
| 2 | Algunas simulaciones tienen poca profundidad para quienes ya tienen experiencia | 2 |
| 3 | Falta reforzar la confianza y el respaldo del contenido médico | 2 |
| 4 | Algunas opciones de respuesta usan lenguaje demasiado técnico | 2 |
| 5 | La tienda no explica la relación entre lo practicado y los productos sugeridos | 1 |

**Lo que no sabemos.** SafeStep no tiene hoy datos de comportamiento que permitan calcular una tasa base. Se identificaron cuatro limitaciones concretas:

1. El intento de una simulación se registra **solo al terminar**. No existe registro de inicios ni de abandonos, por lo que la tasa de finalización no se puede calcular.
2. La hora de inicio y el tiempo empleado de un intento se calculan a partir de la duración nominal de la simulación, no se miden; no hay tiempos reales por paso.
3. No hay eventos de uso (visitas, clics, aperturas de la guía, vistas de la tienda ni de los cupones) ni identificación de qué variante de una pantalla vio cada persona.
4. Los datos de las entrevistas son de muestras pequeñas (3 a 4 personas por segmento), de selección por conveniencia y con preguntas que sugerían respuestas; describen percepciones, no conductas.

**Conclusión del As-Is.** El producto funciona y el bucle SafeCoins → cupón está probado de punta a punta, pero las decisiones de diseño del bucle (el umbral de 70 %, la reducción a la mitad por intento, el costo de los cupones, la explicación inicial) se tomaron sin evidencia de uso. Por eso los experimentos de este capítulo son, en su mayoría, de dos clases: *experimentos de línea base y exploratorios*, que miden lo que hoy se ignora, y *experimentos guiados por una creencia*, que contrastan una mejora concreta.

## 8.1.2. Raw Material: Assumptions, Knowledge Gaps, Ideas, Claims

El material bruto es el punto de partida: se reúne primero, se descubren las premisas que esconde y solo después se preparan las preguntas.

<div align="center">
  <img src="../../assets/images/chapter-8/flujo-materia-prima.png" alt="De la materia prima a la tarjeta de experimento" width="900"/>
  <p><i><b>Figura 8.1.1.</b> Del material bruto a la tarjeta de experimento: descubrir las premisas, preparar las preguntas, priorizarlas y redactar la tarjeta. <b>Fuente</b>: Elaboración propia</i></p>
</div>

La materia prima se clasificó en las cuatro categorías de XDPD. Cada elemento lleva un código (I, C, A, K) y su origen, para que cada pregunta de 8.1.3 sea rastreable.

### Business Outcomes y User Outcomes

Antes de reunir la materia prima se declara qué esperamos lograr, como negocio y como usuarios. Los resultados de negocio llevan una meta numérica y se vinculan con las métricas que 8.2.1 define; las metas que dependen de una tasa base son supuestos de planificación, rotulados como tales.

**Business Outcomes.** Como startup, tras los experimentos queremos:

| Código | Resultado de negocio | Métrica (8.2.1) | Meta |
| --- | --- | --- | --- |
| BO1 | Que los usuarios nuevos empiecen a practicar desde la primera semana | M1 Activación | Al menos 70 % termina una simulación en 7 días (base supuesta: 50 %) |
| BO2 | Que la práctica sea regular y no un uso aislado | M3 Regularidad | Pasar de 3 a 4 días con práctica en 14 días (base supuesta) |
| BO3 | Que las SafeCoins mantengan su valor como incentivo | M5 Economía de monedas | Emisión entre 1 y 3 veces el gasto (a calibrar con la línea base) |
| BO4 | Que las monedas se conviertan en cupones | M6 Canje del primer cupón | Al menos 60 % de los usuarios elegibles canjea su primer cupón en 30 días (base supuesta: 40 %) |
| BO5 | Que practicar de nuevo enseñe algo | M8 Aprendizaje observable | Mejora de al menos 5 puntos más entre el primer y el segundo intento |

**User Outcomes.** Al terminar los experimentos esperamos que cada segmento de 1.3 consiga lo siguiente, según lo que dijeron en las entrevistas (2.2 y 6.3):

| Segmento | Resultado esperado |
| --- | --- |
| Estudiantes universitarios | Entender cómo funciona SafeStep desde el primer uso, terminar su primera simulación sin ayuda y volver a practicar con regularidad; usan principalmente laptop (4/4 en las entrevistas), por lo que el eje es la aplicación web |
| Comunidades vecinales | Practicar en sesiones cortas, porque la falta de tiempo fue la barrera mencionada por los tres entrevistados (3/3); las simulaciones de 9 a 22 minutos deben poder terminarse o dejarse sin perder lo avanzado ni la recompensa |
| Brigadistas | Encontrar práctica con más realismo y profundidad, y no abandonar lo básico por falta de reto (hallazgo 2 de 6.3) |

### Ideas

Soluciones propuestas por el equipo o derivadas de la evaluación heurística. No se prueban como tales: se examinan las premisas que las sostienen.

| Código | Idea | Origen | Premisa subyacente |
| --- | --- | --- | --- |
| I1 | Guía de bienvenida de tres pasos que explique XP, SafeCoins y misiones | 6.3, problema 1 | Quien entiende cómo se ganan y se gastan las monedas empieza y termina más simulaciones |
| I2 | Modo avanzado con más pasos y retroalimentación detallada | 6.3, problema 2 | Las personas con experiencia abandonan antes las simulaciones básicas |
| I3 | Producto sugerido con una frase contextual tras una simulación aprobada («para practicar lo aprendido en RCP») | 6.3, problema 5 | Un producto relacionado con lo practicado despierta más interés que una lista genérica |
| I4 | Mostrar antes de empezar cuánto pagará el intento y que repetir paga la mitad | Reglas de recompensa | Conocer la regla orienta a probar simulaciones distintas en lugar de repetir una sola |
| I5 | Bonificación por racha de días consecutivos de práctica | Insignias de racha | Premiar la continuidad aumenta los días de práctica |
| I6 | Mensaje de salida no bloqueante al abandonar una simulación a medias | Equipo | Preguntar en el momento del abandono revela la causa real |
| I7 | Sección de respaldo y fuentes del contenido médico en la landing | 6.3, problema 3 | El respaldo visible aumenta la disposición a crear una cuenta |
| I8 | Glosario breve dentro de la retroalimentación | 6.3, problema 4 | Un lenguaje más simple mejora la comprensión de quienes no tienen formación |

### Claims

Afirmaciones que se hacen sobre el producto, buenas o malas, dentro y fuera del equipo.

| Código | Afirmación | Origen |
| --- | --- | --- |
| C1 | «Las SafeCoins motivan a seguir usando la aplicación» | Validación 6.3: los participantes percibieron la gamificación como motivadora |
| C2 | «La tienda es una extensión natural del aprendizaje» | 6.3, problema 5: se entiende como complemento útil |
| C3 | «Practicar con escenarios y retroalimentación prepara mejor que el contenido pasivo» | Propuesta de valor (1.2) |
| C4 | «Tener interés por aprender no garantiza estar preparado» | Antecedentes de 1.2 (Caicedo Vega y Zumbado Fernández, 2023) |

### Assumptions

Supuestos que el equipo da por ciertos y que están incorporados en el producto.

| Código | Supuesto | Dónde está incorporado |
| --- | --- | --- |
| A1 | Los usuarios entienden que repetir una simulación paga menos y, aun así, repiten para aprender | Multiplicador `1 / 2^k` |
| A2 | El umbral de 70 % de precisión es exigente sin desanimar | Regla de aprobación |
| A3 | El costo de los cupones (desde 120 monedas) es alcanzable y motiva a seguir practicando | Catálogo de cupones |
| A4 | Las personas con experiencia previa encuentran básicas las simulaciones de nivel Básico | Niveles de dificultad |
| A5 | Quien inicia una simulación de cuatro pasos la termina | Diseño de simulaciones de 9 a 22 minutos |
| A6 | Los usuarios llegan a la aplicación principalmente desde laptop | Entrevistas a estudiantes (4/4 usan laptop); web primero |

### Knowledge Gaps

Cosas que el equipo sabe que no sabe.

| Código | Vacío de conocimiento | Por qué no se puede responder hoy |
| --- | --- | --- |
| K1 | ¿Qué porcentaje de usuarios nuevos termina su primera simulación? | No se registran inicios ni abandonos |
| K2 | ¿Qué tipo de emergencia y qué punto de entrada eligen primero? | No hay eventos de navegación |
| K3 | ¿Por qué se abandona una simulación iniciada? | No hay registro de abandonos ni espacio para preguntar |
| K4 | ¿Cada cuánto tiempo vuelven los usuarios y cuánto se olvida entre sesiones? | No hay registro de sesiones |
| K5 | ¿Qué factores de confianza buscan los usuarios en un contenido médico? | Las entrevistas fueron pocas y dirigidas |

## 8.1.3. Experiment-Ready Questions

Cada pregunta se formuló con las cinco W y una H, se clasificó como **guiada por una creencia** (*belief-led*, hay una premisa que contrastar) o **exploratoria** (no hay creencia previa) y se vinculó con su materia prima. Cubren los cuatro tipos de material y las seis preguntas del método.

<div align="center">
  <img src="../../assets/images/chapter-8/tipos-de-pregunta.png" alt="Preguntas guiadas por una creencia y exploratorias" width="900"/>
  <p><i><b>Figura 8.1.2.</b> Las dos clases de pregunta: las guiadas por una creencia llevan hipótesis alterna y nula; las exploratorias no llevan hipótesis. <b>Fuente</b>: Elaboración propia</i></p>
</div>

| ID | W/H | Tipo | Materia prima | Pregunta |
| --- | --- | --- | --- | --- |
| Q1 | How | Belief-led | I1, A1, 6.3 (1) | ¿Cómo afecta mostrar una guía de bienvenida de tres pasos sobre XP, SafeCoins y misiones a la proporción de usuarios nuevos que terminan su primera simulación en los primeros 7 días? |
| Q2 | What | Belief-led | I4, A1 | ¿Qué efecto tiene mostrar antes de empezar una simulación cuántas monedas pagará ese intento (y que repetir paga la mitad) sobre el número de simulaciones distintas que una persona completa en 14 días? |
| Q3 | Who | Belief-led | I2, A4, 6.3 (2) | ¿Quiénes abandonan antes una simulación de nivel Básico: las personas con experiencia previa en primeros auxilios o las que no la tienen? |
| Q4 | Where | Exploratoria | K2 | ¿En qué tipo de emergencia y desde qué punto de entrada (catálogo, filtro, tarjeta «continuar» del dashboard) inician su primera simulación los usuarios nuevos? |
| Q5 | Why | Exploratoria | K3, A5, I6 | ¿Por qué abandonan los usuarios una simulación después de iniciarla y antes de completar sus cuatro pasos? |
| Q6 | How | Belief-led | I3, C2, 6.3 (5) | ¿Cómo influye mostrar, tras una simulación aprobada, un producto sugerido con una frase contextual en lugar de la lista genérica sobre la proporción de personas que abren la ficha de un producto? |
| Q7 | What | Belief-led | A3, C1 | ¿Qué costo del cupón de 5 % en toda la tienda (100, 150 o 200 SafeCoins) maximiza la proporción de usuarios elegibles que canjean su primer cupón en 30 días? |
| Q8 | What | Belief-led | I5, C1 | ¿Qué impacto tiene una bonificación de +20 % de monedas al practicar tres días consecutivos sobre el número de días con práctica en 14 días? |
| Q9 | How | Belief-led | A2 | ¿Cómo cambia la mejora de precisión entre el primer y el segundo intento de una misma simulación si el umbral de aprobación es de 60 %, 70 % o 80 %? |
| Q10 | When | Exploratoria | K4, C4 | ¿Cada cuánto tiempo vuelven los usuarios a practicar y qué relación existe entre el intervalo entre sesiones y la precisión de la sesión siguiente? |

**Ideas que no se convirtieron en pregunta.** I7 (sección de respaldo en la landing) y I8 (glosario) se dejaron fuera de este conjunto porque no pertenecen al eje del bucle de incentivos; quedan registradas en el backlog (8.1.4) como candidatas para una segunda ronda, junto con el vacío K5.

## 8.1.4. Question Backlog

### Matriz de priorización

Cada pregunta se puntuó en una escala discreta de 1 a 5 en los cuatro criterios de XDPD:

- **Confianza (C):** certeza del equipo en conocer la respuesta actual (menor puntaje = mayor necesidad de investigación).
- **Riesgo (R):** costo o peligro para el producto si la premisa subyacente es falsa.
- **Impacto (I):** magnitud del beneficio para el producto o los usuarios si la pregunta se resuelve.
- **Interés (IN):** motivación del equipo por responder la pregunta.

`Stotal = C + R + I + IN`. **Regla de desempate (XDPD):** en un empate se prioriza el mayor Riesgo y, si persiste, el mayor Impacto.

| Prioridad | ID | Pregunta corta | C | R | I | IN | Total | Criterio de orden |
| :-: | --- | --- | :-: | :-: | :-: | :-: | :-: | --- |
| 1 | Q5 | Motivo del abandono de una simulación (Why) | 2 | 5 | 5 | 4 | **16** | Empate a 16 con Q7; mayor R (5 > 4) |
| 2 | Q7 | Costo del primer cupón (What) | 2 | 4 | 5 | 5 | **16** | Empate a 16 con Q5; menor R |
| 3 | Q1 | Guía de bienvenida y primera simulación (How) | 3 | 3 | 5 | 4 | **15** | Empate a 15 con Q8; mayor I (5 > 4) |
| 4 | Q8 | Bonificación por racha (What) | 3 | 3 | 4 | 5 | **15** | Empate a 15 con Q1; menor I |
| 5 | Q3 | Experiencia previa y abandono del nivel Básico (Who) | 4 | 3 | 4 | 3 | **14** | Puntuación única |
| 6 | Q9 | Umbral de aprobación (How) | 2 | 4 | 4 | 3 | **13** | Empate a 13 con Q2; mayor R (4 > 3) |
| 7 | Q2 | Recompensa visible antes de empezar (What) | 2 | 3 | 4 | 4 | **13** | Empate a 13 con Q9; menor R |
| 8 | Q6 | Producto sugerido con frase contextual (How) | 3 | 2 | 4 | 3 | **12** | Puntuación única |
| 9 | Q4 | Primera simulación y punto de entrada (Where) | 2 | 2 | 3 | 4 | **11** | Puntuación única |
| 10 | Q10 | Frecuencia de regreso (When) | 3 | 2 | 3 | 2 | **10** | Puntuación única |

**Lectura de la matriz.** Las tres preguntas con mayor prioridad (Q5, Q7 y Q1) pertenecen al bucle de incentivos y comparten una característica: hoy no hay evidencia para responderlas y equivocarse sale caro. Q5 puntúa más alto en riesgo porque, si no se sabe por qué se abandona, todo el bucle de recompensas se diseña a ciegas; Q7 porque un cupón mal calibrado hace que las monedas pierdan valor o que se regalen. Q9 y Q2 tienen confianza baja, pero impacto y riesgo menores que las anteriores. Q4 y Q10 son exploratorias y de bajo riesgo, por lo que quedan al final.

### Arquitectura del backlog

Se mantiene un **backlog ancho** (*broad backlog*): las 10 preguntas sondean áreas distintas del producto (activación, economía de monedas, dificultad, tienda, retención), de modo que descubrir que una premisa es falsa no deja inservible el resto. Cada pregunta puede crecer luego en una rama profunda con preguntas encadenadas; la primera revisión del backlog se documenta en 8.4.2.

## 8.1.5. Experiment Cards

La tarjeta de experimento es el artefacto que reúne todo lo necesario antes de ejecutar un experimento. Cada una es **autosuficiente**: se puede leer sola, sin consultar otra sección. Tiene dos caras y siete campos numerados, y las diez se presentan en orden de prioridad (8.1.4).

| Cara | N.° | Campo | Qué contiene | Criterio que cumple |
| --- | :-: | --- | --- | --- |
| Anverso | 1 | QUESTION | La pregunta, redactada con las cinco W y una H | Es una pregunta y no una solución |
| Anverso | 2 | WHY | La motivación del negocio y del equipo | Justifica el esfuerzo del experimento |
| Anverso | 3 | WHAT | Lo más simple útil: el objeto de indagación y, por separado, el método, con la alternativa descartada | El método más económico que alcanza el MDE sin contaminar los datos |
| Anverso | 4 | HYPOTHESIS | H1 y H0 con su decisión, solo en las preguntas guiadas por una creencia; «sin hipótesis» en las exploratorias | Testeable, falseable y medible; la hipótesis se prueba, no se valida |
| Reverso | 5 | MEASURES | La métrica primaria representativa, las complementarias y las métricas de salud (*Do No Harm*) con su umbral | Representativa, proporcional y frugal; toda medida es una métrica de 8.2.1 |
| Reverso | 6 | CONDITIONS | El control (A) y el tratamiento (B), o los criterios de inclusión y exclusión; cómo se asigna | El control actúa suponiendo que H0 es cierta |
| Reverso | 7 | SCALE & RIGOR | α, poder, MDE, tamaño de muestra, ventana y duración, regla de no-peeking, efecto novedad y método | Calculado antes de empezar con las fórmulas de 8.2.2 |

**Reglas comunes a todas las tarjetas.**

- **Una hipótesis se prueba, no se valida.** El experimento no busca demostrar H1, sino reunir evidencia suficiente para rechazar H0: si el valor p es menor que el nivel de significancia y la diferencia alcanza el MDE, se rechaza H0.
- **Toda medida es una métrica definida en 8.2.1** y se cita por su código (M1 a M24); no se usan métricas que no estén definidas allí.
- **Métricas de salud en todas las tarjetas.** Incluso las exploratorias llevan una métrica *Do No Harm*, para comprobar que registrar los datos no daña la experiencia.
- **Asignación estable.** La variante de un usuario se calcula a partir de su identificador seudónimo y el nombre del experimento, de modo que la misma persona ve siempre la misma variante.
- **Exclusiones comunes.** Se excluyen las cuentas de administración, las cuentas de prueba y los usuarios inscritos en otro experimento que modifique el mismo recorrido (8.2.3).
- **Valores «(supuesto)».** Las tasas base y las desviaciones estándar no son mediciones: deben medirse con un experimento de línea base antes de ejecutar (8.2.2).

### Experiment Card 1 (Prioridad 1) — Q5: Motivo del abandono de una simulación

**Tipo:** Exploratoria · **W/H:** Why · **Materia prima:** K3, A5, I6

**Anverso (Front Side)**

1. **QUESTION.** ¿Por qué abandonan los usuarios una simulación después de iniciarla y antes de completar sus cuatro pasos?
2. **WHY.** Cada simulación abandonada es práctica perdida y recompensa que nunca se cobra. Si el abandono se debe a la dificultad, a la duración o a no entender el sistema de monedas, las soluciones son distintas; sin saber la causa, cualquier cambio al bucle de incentivos es una apuesta.
3. **WHAT (lo más simple útil).** **Objeto de indagación:** las causas del abandono de una simulación. **Método:** un mensaje no bloqueante de una pregunta que aparece cuando la persona sale de una simulación a medias, con cinco opciones fijas y un campo de texto libre opcional, más entrevistas breves a quienes acepten (método mixto). **Por qué es lo más simple útil:** pregunta en el momento exacto del abandono, cuando el motivo está fresco, y las entrevistas profundizan. **Alternativa descartada:** encuesta posterior por correo, con menor respuesta y recuerdo impreciso.
4. **HYPOTHESIS.**
   - **SIN HIPÓTESIS.** Es una pregunta exploratoria: no existe una creencia previa probada sobre los motivos del abandono. Forzar una hipótesis contaminaría la recolección con sesgos de confirmación (creencias latentes) y provocaría un bucle método-pregunta, en el que el método elegido terminaría definiendo la pregunta.
   - **Qué se espera descubrir:** las causas del abandono (duración, dificultad, falta de comprensión del sistema, interrupción u otras).
   - **Decisión:** no tiene decisión de adopción; sus resultados alimentan la matriz de 8.4.2 y las preguntas nuevas.

**Reverso (Reverse Side)**

5. **MEASURES.**
   - **Métrica primaria representativa:** M10 (motivos de abandono, porcentaje por motivo).
   - **Métricas complementarias:** M11 (respuesta al mensaje de salida) y M12 (paso de abandono).
   - **Métricas de salud (Do No Harm):** M9 (abandono de simulaciones): el mensaje no debe empeorarlo más de 5 puntos frente a la línea base; M11 ≥ 50 % (supuesto): si cae por debajo, el mensaje resulta intrusivo y se rediseña.
6. **CONDITIONS.** **Criterio de inclusión (gatillo):** persona que sale de una simulación después de responder al menos un paso y sin terminarla. **Criterio de exclusión:** cuentas de administración, cuentas de prueba y usuarios inscritos en otro experimento que modifique el mismo recorrido (8.2.3). **Control:** no aplica; entran todos los que cumplen el gatillo. **Herramienta:** una pregunta con cinco opciones (muy larga, muy difícil, no entendí cómo funcionan las monedas, me interrumpieron, otro) y texto libre opcional.
7. **SCALE & RIGOR.**
   - **Muestra y granularidad:** 30 respuestas y 8 entrevistas breves, o hasta que las respuestas nuevas dejen de aportar categorías (saturación).
   - **Poder estadístico:** no se calcula; no hay hipótesis que falsear.
   - **Ventana temporal:** hasta reunir esas cifras o 6 semanas. Entra a la población el 16 % de los usuarios nuevos (inician, abandonan y responden): 6.2 semanas con 30 usuarios nuevos por semana y 1.9 con 100.
   - **Control de sesgos:** análisis temático inductivo de las respuestas libres y de las entrevistas, para identificar patrones por encima de anécdotas; el texto libre se revisa antes de citarse.
   - **Método:** mixto (mensaje en la aplicación y entrevistas).

### Experiment Card 2 (Prioridad 2) — Q7: Costo del primer cupón

**Tipo:** Guiada por una creencia (belief-led) · **W/H:** What · **Materia prima:** A3, C1

**Anverso (Front Side)**

1. **QUESTION.** ¿Qué costo del cupón de 5 % en toda la tienda (100, 150 o 200 SafeCoins) maximiza la proporción de usuarios elegibles que canjean su primer cupón en 30 días?
2. **WHY.** Las monedas solo motivan si tienen un destino alcanzable. El costo actual de 150 monedas se fijó sin datos: si es muy alto, nadie canjea y las monedas pierden sentido; si es muy bajo, los cupones se regalan.
3. **WHAT (lo más simple útil).** **Objeto de indagación:** el efecto del precio del cupón sobre el canje. **Método:** asignar al azar a cada usuario nuevo uno de tres precios para el cupón de 5 % (prueba A/B/C) y medir cuántos canjean su primer cupón. **Por qué es lo más simple útil:** el precio es un parámetro del backend; una prueba controlada aísla su efecto. **Alternativa descartada:** preguntar a los usuarios cuánto pagarían, porque las respuestas declaradas no predicen la conducta.
4. **HYPOTHESIS.**
   - **Premisa (belief):** A3, el precio del cupón decide si las monedas se perciben alcanzables y motivan a seguir practicando.
   - **H1:** el precio de 100 SafeCoins aumentará la proporción de usuarios elegibles que canjean su primer cupón en 30 días de 40 % a 60 % (supuesto) frente al precio actual de 150, y el de 200 la reducirá.
   - **H0:** el precio del cupón no produce diferencias significativas en la proporción de canje en 30 días (p ≥ α).
   - **Plantilla XDPD:** creemos que un precio menor para el primer cupón aumenta el canje; la evidencia se reflejará en la proporción de usuarios elegibles que canjean en 30 días (M6), bajo las circunstancias de usuarios nuevos asignados al azar a 100, 150 o 200 monedas.
   - **Verificación:** testeable (la asignación aleatoria de precio es una configuración del backend), falseable (si la proporción de canje no difiere, se mantiene H0) y medible (canje registrado en 30 días).
   - **Decisión si se rechaza H0:** fijar como precio estándar del primer cupón el de la variante ganadora y recalibrar los demás cupones.

**Reverso (Reverse Side)**

5. **MEASURES.**
   - **Métrica primaria representativa:** M6 (canje del primer cupón).
   - **Métricas complementarias:** M18 (monedas ganadas por usuario) y M19 (saldo sin gastar).
   - **Métricas de salud (Do No Harm):** M5 (economía de monedas) debe mantenerse entre 1.0 y 3.0; M4 (retención) no debe bajar más de 5 puntos frente al control.
6. **CONDITIONS.** **Control (B):** 150 monedas, el precio actual. **Tratamiento 1 (A):** 100 monedas. **Tratamiento 2 (C):** 200 monedas. **Criterio de inclusión:** usuarios nuevos que ganaron al menos 100 monedas. **Criterio de exclusión:** cuentas de administración, cuentas de prueba y usuarios inscritos en otro experimento que modifique el mismo recorrido (8.2.3). **Asignación:** al azar, un tercio por variante, fija desde el registro.
7. **SCALE & RIGOR.**
   - **Significancia (α):** 0.025 por comparación (corrección de Bonferroni para dos comparaciones con el mismo control).
   - **Poder estadístico (1 − β):** 0.80.
   - **Efecto mínimo detectable (MDE):** +20 puntos (relativo +50 %) sobre una tasa base de 40 % (supuesto).
   - **Tamaño muestral (n):** 115 usuarios elegibles por variante (345 en total).
   - **Ventana y duración:** 30 días desde que cada usuario se vuelve elegible. Entra a la población el 50 % de los usuarios nuevos: 27.3 semanas con 30 usuarios nuevos por semana y 11.2 con 100.
   - **Regla de no-peeking:** No se revisan los resultados antes de reunir la muestra completa (8.2.2): antes solo se verifica que los datos se registren y cuántos hay.
   - **Efecto novedad:** no aplica; el canje es una decisión de compra de una sola vez.
   - **Método:** prueba A/B/C con asignación aleatoria.

### Experiment Card 3 (Prioridad 3) — Q1: Guía de bienvenida y primera simulación

**Tipo:** Guiada por una creencia (belief-led) · **W/H:** How · **Materia prima:** I1, A1, 6.3 (1)

**Anverso (Front Side)**

1. **QUESTION.** ¿Cómo afecta mostrar una guía de bienvenida de tres pasos sobre XP, SafeCoins y misiones a la proporción de usuarios nuevos que terminan su primera simulación en los primeros 7 días?
2. **WHY.** La validación (6.3) mostró que el sistema de monedas no se entiende bien al principio. Si esa falta de comprensión frena la primera simulación, es el punto de mayor pérdida de todo el embudo.
3. **WHAT (lo más simple útil).** **Objeto de indagación:** el efecto de la guía de bienvenida sobre la activación. **Método:** mostrar a la mitad de los usuarios nuevos una tarjeta breve en el dashboard, con tres pasos y un botón para omitirla; la otra mitad ve el dashboard actual (prueba A/B). **Por qué es lo más simple útil:** una tarjeta con interruptor de variante; no cambia la lógica de negocio. **Alternativa descartada:** entrevistas de usabilidad, que no estiman proporciones.
4. **HYPOTHESIS.**
   - **Premisa (belief):** I1 y A1, quien entiende cómo se ganan y se gastan las monedas empieza y termina más simulaciones.
   - **H1:** los usuarios nuevos que ven la guía de tres pasos terminarán su primera simulación en los primeros 7 días en una proporción 20 puntos mayor (50 % → 70 %, supuesto) que quienes no la ven.
   - **H0:** la guía no produce diferencias significativas en la proporción de primera simulación terminada en 7 días (p ≥ α).
   - **Plantilla XDPD:** creemos que explicar XP, SafeCoins y misiones al inicio ayuda a terminar la primera simulación; la evidencia se reflejará en la proporción de usuarios nuevos que la terminan en 7 días (M1), bajo las circunstancias de usuarios nuevos asignados al azar a ver o no la guía.
   - **Verificación:** testeable (una tarjeta en el dashboard con interruptor de variante), falseable (igual proporción en ambos grupos refuta H1) y medible (primera simulación terminada en 7 días).
   - **Decisión si se rechaza H0:** mostrar la guía de bienvenida a todos los usuarios nuevos.

**Reverso (Reverse Side)**

5. **MEASURES.**
   - **Métrica primaria representativa:** M1 (activación).
   - **Métricas complementarias:** M13 (tiempo hasta la primera simulación) y M14 (omisión de la guía).
   - **Métricas de salud (Do No Harm):** M4 (retención) no debe bajar más de 5 puntos frente al control.
6. **CONDITIONS.** **Control (A):** dashboard actual. **Tratamiento (B):** dashboard con la guía de tres pasos. **Criterio de inclusión:** usuarios nuevos registrados desde el inicio del experimento. **Criterio de exclusión:** cuentas de administración, cuentas de prueba y usuarios inscritos en otro experimento que modifique el mismo recorrido (8.2.3). **Asignación:** al azar, la mitad por variante.
7. **SCALE & RIGOR.**
   - **Significancia (α):** 0.05.
   - **Poder estadístico (1 − β):** 0.80.
   - **Efecto mínimo detectable (MDE):** +20 puntos (relativo +40 %) sobre una tasa base de 50 % (supuesto).
   - **Tamaño muestral (n):** 91 usuarios por variante (182 en total).
   - **Ventana y duración:** 7 días por usuario. Entra a la población el 100 % de los usuarios nuevos: 7.1 semanas con 30 por semana y 2.8 con 100.
   - **Regla de no-peeking:** No se revisan los resultados antes de reunir la muestra completa (8.2.2): antes solo se verifica que los datos se registren y cuántos hay.
   - **Efecto novedad:** no aplica; la guía se muestra una sola vez por persona y se mide sobre sus primeros 7 días.
   - **Método:** prueba A/B.

### Experiment Card 4 (Prioridad 4) — Q8: Bonificación por racha

**Tipo:** Guiada por una creencia (belief-led) · **W/H:** What · **Materia prima:** I5, C1

**Anverso (Front Side)**

1. **QUESTION.** ¿Qué impacto tiene una bonificación de +20 % de monedas al practicar tres días consecutivos sobre el número de días con práctica en 14 días?
2. **WHY.** SafeStep ya tiene insignias de racha, pero no premia la continuidad con monedas. Los antecedentes (1.2) indican que el aprendizaje de primeros auxilios requiere refuerzo repetido; premiar la regularidad podría sostenerlo.
3. **WHAT (lo más simple útil).** **Objeto de indagación:** el efecto de la bonificación por racha sobre la regularidad. **Método:** activar a la mitad de los usuarios un contador de racha con la bonificación y comparar los días activos (prueba A/B de reglas de gamificación). **Por qué es lo más simple útil:** la bonificación es una regla de cálculo de monedas. **Alternativa descartada:** simular el efecto con datos sembrados, que no refleja el comportamiento real.
4. **HYPOTHESIS.**
   - **Premisa (belief):** I5, premiar la continuidad aumenta los días de práctica.
   - **H1:** los usuarios con bonificación de +20 % por tres días consecutivos practicarán un día más en 14 días (3 → 4, supuesto).
   - **H0:** la bonificación no produce diferencias significativas en los días con práctica en 14 días (p ≥ α).
   - **Plantilla XDPD:** creemos que premiar la continuidad aumenta la regularidad; la evidencia se reflejará en los días con al menos una simulación completada en 14 días (M3), bajo las circunstancias de usuarios con una simulación completada asignados al azar a tener o no la bonificación.
   - **Verificación:** testeable (una regla de bonificación y un contador), falseable (igual cantidad de días activos refuta H1) y medible (días con simulación completada).
   - **Decisión si se rechaza H0:** activar la bonificación por racha para todos los usuarios.

**Reverso (Reverse Side)**

5. **MEASURES.**
   - **Métrica primaria representativa:** M3 (regularidad), calculada sobre los primeros 14 días de cada usuario.
   - **Métricas complementarias:** M15 (racha de tres días) y M18 (monedas ganadas por usuario).
   - **Métricas de salud (Do No Harm):** M16 (precisión promedio) no debe bajar más de 3 puntos frente al control, para detectar práctica más frecuente pero peor.
6. **CONDITIONS.** **Control (A):** sin bonificación. **Tratamiento (B):** contador de racha y bonificación de +20 %. **Criterio de inclusión:** usuarios con al menos una simulación completada. **Criterio de exclusión:** cuentas de administración, cuentas de prueba y usuarios inscritos en otro experimento que modifique el mismo recorrido (8.2.3). **Asignación:** al azar, la mitad por variante.
7. **SCALE & RIGOR.**
   - **Significancia (α):** 0.05.
   - **Poder estadístico (1 − β):** 0.80.
   - **Efecto mínimo detectable (MDE):** +1 día (relativo +33 %) sobre una base de 3.0 días (supuesto), con desviación estándar de 2.0 días (supuesto).
   - **Tamaño muestral (n):** 63 usuarios por variante (126 en total).
   - **Ventana y duración:** la decisión se toma con los primeros 14 días de cada usuario, y se lo sigue durante 60 días para controlar el efecto novedad. Entra a la población el 70 % de los usuarios nuevos: 14.6 semanas con 30 por semana y 10.4 con 100.
   - **Regla de no-peeking:** No se revisan los resultados antes de reunir la muestra completa (8.2.2): antes solo se verifica que los datos se registren y cuántos hay.
   - **Efecto novedad:** la racha es una mecánica que se repite y su atractivo puede decaer; por eso la ventana mínima es de 60 días y M3 se vuelve a calcular entre los días 46 y 60 de cada usuario. Si el efecto de ese último periodo es menos de la mitad del de los primeros 14 días, se informa como efecto novedad y no se adopta la bonificación.
   - **Método:** prueba A/B de reglas de gamificación.

### Experiment Card 5 (Prioridad 5) — Q3: Experiencia previa y abandono del nivel Básico

**Tipo:** Guiada por una creencia (belief-led) · **W/H:** Who · **Materia prima:** I2, A4, 6.3 (2)

**Anverso (Front Side)**

1. **QUESTION.** ¿Quiénes abandonan antes una simulación de nivel Básico: las personas con experiencia previa en primeros auxilios o las que no la tienen?
2. **WHY.** Si quienes ya saben primeros auxilios abandonan lo básico, un modo avanzado (hallazgo 2 de 6.3) retiene a un segmento valioso (brigadistas); si no, no hace falta construirlo.
3. **WHAT (lo más simple útil).** **Objeto de indagación:** la diferencia de abandono entre dos grupos de usuarios. **Método:** preguntar en el registro «¿tienes experiencia previa en primeros auxilios?» y comparar el abandono entre ambos grupos en simulaciones de nivel Básico (estudio comparativo de cohortes, observacional). **Por qué es lo más simple útil:** no se puede asignar la experiencia previa; basta clasificar y comparar. **Alternativa descartada:** un experimento que asigne la experiencia, que es imposible.
4. **HYPOTHESIS.**
   - **Premisa (belief):** A4, las personas con experiencia previa encuentran básicas las simulaciones de nivel Básico.
   - **H1:** las personas con experiencia previa declarada abandonarán las simulaciones de nivel Básico el doble que las que no la tienen (40 % frente a 20 %, supuesto).
   - **H0:** la experiencia previa no se asocia a diferencias significativas en el abandono de las simulaciones de nivel Básico (p ≥ α).
   - **Plantilla XDPD:** creemos que quienes ya saben primeros auxilios abandonan lo básico; la evidencia se reflejará en la proporción de simulaciones de nivel Básico iniciadas y no terminadas (M9), bajo las circunstancias de usuarios que declaran o no experiencia previa.
   - **Verificación:** testeable (una pregunta en el registro y datos de abandono), falseable (igual abandono entre grupos refuta H1) y medible (simulaciones iniciadas y no terminadas).
   - **Decisión si se rechaza H0:** construir el modo avanzado para quienes tienen experiencia.

**Reverso (Reverse Side)**

5. **MEASURES.**
   - **Métrica primaria representativa:** M9 (abandono de simulaciones), solo en el nivel Básico.
   - **Métricas complementarias:** M16 (precisión promedio de quienes terminan).
   - **Métricas de salud (Do No Harm):** M4 (retención): la pregunta nueva del registro no debe hacer que menos personas vuelvan; no se acepta un empeoramiento de más de 5 puntos frente a la línea base.
6. **CONDITIONS.** **Grupo 1:** con experiencia previa declarada. **Grupo 2:** sin experiencia declarada. **Criterio de inclusión:** usuarios que inician al menos una simulación de nivel Básico. **Criterio de exclusión:** cuentas de administración, cuentas de prueba y usuarios inscritos en otro experimento que modifique el mismo recorrido (8.2.3). **Asignación:** autodeclarada en el registro; es observacional y no se asigna el grupo.
7. **SCALE & RIGOR.**
   - **Significancia (α):** 0.05.
   - **Poder estadístico (1 − β):** 0.80.
   - **Efecto mínimo detectable (MDE):** +20 puntos (relativo +100 %) sobre una tasa base de 20 % (supuesto).
   - **Tamaño muestral (n):** 79 usuarios por grupo (158 en total).
   - **Ventana y duración:** 7 días por usuario. Entra a la población el 24 % de los usuarios nuevos (grupo con experiencia que inicia el nivel Básico): 12.0 semanas con 30 por semana y 4.3 con 100.
   - **Regla de no-peeking:** No se revisan los resultados antes de reunir la muestra completa (8.2.2): antes solo se verifica que los datos se registren y cuántos hay.
   - **Efecto novedad:** no aplica; es un estudio observacional sin intervención.
   - **Método:** estudio comparativo de cohortes (observacional).

### Experiment Card 6 (Prioridad 6) — Q9: Umbral de aprobación

**Tipo:** Guiada por una creencia (belief-led) · **W/H:** How · **Materia prima:** A2

**Anverso (Front Side)**

1. **QUESTION.** ¿Cómo cambia la mejora de precisión entre el primer y el segundo intento de una misma simulación si el umbral de aprobación es de 60 %, 70 % o 80 %?
2. **WHY.** El umbral de 70 % decide quién cobra monedas. Si es muy bajo, se aprueba sin aprender; si es muy alto, se desanima. Es una decisión educativa y económica a la vez.
3. **WHAT (lo más simple útil).** **Objeto de indagación:** el efecto del umbral de aprobación sobre el aprendizaje entre intentos. **Método:** asignar al azar uno de tres umbrales a cada usuario nuevo y comparar cuánto mejora entre el primer y el segundo intento (prueba A/B/C). **Por qué es lo más simple útil:** el umbral es un parámetro de la regla de recompensa. **Alternativa descartada:** cambiar el umbral para todos y comparar antes y después, que confunde el efecto con el paso del tiempo.
4. **HYPOTHESIS.**
   - **Premisa (belief):** A2, el umbral de aprobación decide cuánto se aprende del primer error.
   - **H1:** con un umbral de 80 % la mejora de precisión entre el primer y el segundo intento de una misma simulación será 5 puntos mayor que con el umbral actual de 70 % (supuesto).
   - **H0:** el umbral de aprobación no produce diferencias significativas en la mejora de precisión entre intentos (p ≥ α).
   - **Plantilla XDPD:** creemos que un umbral más exigente impulsa a aprender más del primer error; la evidencia se reflejará en la diferencia de precisión entre el segundo y el primer intento (M8), bajo las circunstancias de usuarios nuevos asignados al azar a 60, 70 u 80 %.
   - **Verificación:** testeable (el umbral es un parámetro de la regla de recompensa), falseable (igual mejora entre intentos refuta H1) y medible (precisión del segundo menos la del primer intento).
   - **Decisión si se rechaza H0:** cambiar el umbral de aprobación por el de la variante ganadora, con revisión educativa previa.

**Reverso (Reverse Side)**

5. **MEASURES.**
   - **Métrica primaria representativa:** M8 (aprendizaje observable).
   - **Métricas complementarias:** M17 (tasa de reintento) y M18 (monedas ganadas por usuario).
   - **Métricas de salud (Do No Harm):** M20 (abandono tras un intento no aprobado) no debe empeorar más de 5 puntos frente al control; M5 (economía de monedas) debe mantenerse entre 1.0 y 3.0.
6. **CONDITIONS.** **Control (B):** umbral de 70 %. **Tratamiento 1 (A):** 60 %. **Tratamiento 2 (C):** 80 %. **Criterio de inclusión:** usuarios nuevos que completan dos intentos de una misma simulación. **Criterio de exclusión:** cuentas de administración, cuentas de prueba y usuarios inscritos en otro experimento que modifique el mismo recorrido (8.2.3). **Asignación:** al azar, un tercio por variante, fija desde el registro. Por modificar una regla educativa, exige además una revisión previa del equipo.
7. **SCALE & RIGOR.**
   - **Significancia (α):** 0.025 por comparación (corrección de Bonferroni).
   - **Poder estadístico (1 − β):** 0.80.
   - **Efecto mínimo detectable (MDE):** +5 puntos de mejora sobre una base de +8 puntos (supuesto), con desviación estándar de 15 puntos (supuesto).
   - **Tamaño muestral (n):** 172 usuarios por variante (516 en total).
   - **Ventana y duración:** 14 días por usuario. Entra a la población el 40 % de los usuarios nuevos: 45.0 semanas con 30 por semana y 14.9 con 100, por lo que supera el umbral de 12 semanas de 8.2.2 y queda diseñada pero no se ejecutará salvo que el tráfico crezca o se acepte un MDE mayor.
   - **Regla de no-peeking:** No se revisan los resultados antes de reunir la muestra completa (8.2.2): antes solo se verifica que los datos se registren y cuántos hay.
   - **Efecto novedad:** no aplica; es una regla de la plataforma y no un elemento visual nuevo.
   - **Método:** prueba A/B/C.

### Experiment Card 7 (Prioridad 7) — Q2: Recompensa visible antes de empezar

**Tipo:** Guiada por una creencia (belief-led) · **W/H:** What · **Materia prima:** I4, A1

**Anverso (Front Side)**

1. **QUESTION.** ¿Qué efecto tiene mostrar antes de empezar una simulación cuántas monedas pagará ese intento (y que repetir paga la mitad) sobre el número de simulaciones distintas que una persona completa en 14 días?
2. **WHY.** Hoy el multiplicador `1 / 2^k` solo se descubre al terminar. Si las personas lo conocen antes, podrían explorar más simulaciones en lugar de repetir la misma, lo que amplía lo que practican.
3. **WHAT (lo más simple útil).** **Objeto de indagación:** el efecto de ver la recompensa sobre la amplitud de la práctica. **Método:** mostrar a la mitad de los usuarios, en la tarjeta de cada simulación, la recompensa que pagaría el siguiente intento (prueba A/B). **Por qué es lo más simple útil:** un texto adicional en la tarjeta. **Alternativa descartada:** un prototipo en papel, que no mide conducta repetida.
4. **HYPOTHESIS.**
   - **Premisa (belief):** I4, conocer la regla de recompensa orienta a probar simulaciones distintas en lugar de repetir una sola.
   - **H1:** mostrar antes de empezar cuánto pagará el intento aumentará en 0.75 las simulaciones distintas completadas en 14 días (2.0 → 2.75, supuesto).
   - **H0:** mostrar la recompensa no produce diferencias significativas en las simulaciones distintas completadas (p ≥ α).
   - **Plantilla XDPD:** creemos que conocer la regla de recompensa orienta a probar simulaciones distintas; la evidencia se reflejará en el número de simulaciones distintas completadas en 14 días (M2), bajo las circunstancias de usuarios con una simulación completada asignados al azar a ver o no la recompensa del próximo intento.
   - **Verificación:** testeable (un texto adicional en la tarjeta de simulación), falseable (igual cantidad de simulaciones distintas refuta H1) y medible (simulaciones distintas completadas).
   - **Decisión si se rechaza H0:** mostrar la recompensa del próximo intento en todas las tarjetas de simulación.

**Reverso (Reverse Side)**

5. **MEASURES.**
   - **Métrica primaria representativa:** M2 (amplitud de práctica).
   - **Métricas complementarias:** M17 (tasa de reintento) y M18 (monedas ganadas por usuario).
   - **Métricas de salud (Do No Harm):** M9 (abandono de simulaciones) no debe empeorar más de 5 puntos frente al control.
6. **CONDITIONS.** **Control (A):** tarjeta actual. **Tratamiento (B):** tarjeta con la recompensa del próximo intento. **Criterio de inclusión:** usuarios con al menos una simulación completada. **Criterio de exclusión:** cuentas de administración, cuentas de prueba y usuarios inscritos en otro experimento que modifique el mismo recorrido (8.2.3). **Asignación:** al azar, la mitad por variante.
7. **SCALE & RIGOR.**
   - **Significancia (α):** 0.05.
   - **Poder estadístico (1 − β):** 0.80.
   - **Efecto mínimo detectable (MDE):** +0.75 simulaciones (relativo +37 %) sobre una base de 2.0 (supuesto), con desviación estándar de 1.5 (supuesto).
   - **Tamaño muestral (n):** 63 usuarios por variante (126 en total).
   - **Ventana y duración:** 14 días por usuario. Entra a la población el 70 % de los usuarios nuevos: 8.0 semanas con 30 por semana y 3.8 con 100.
   - **Regla de no-peeking:** No se revisan los resultados antes de reunir la muestra completa (8.2.2): antes solo se verifica que los datos se registren y cuántos hay.
   - **Efecto novedad:** el texto se repite en cada tarjeta; se calcula M2 por semana y, si el efecto de la segunda semana es menos de la mitad del de la primera, se informa como posible efecto novedad y no se adopta sin repetir el experimento.
   - **Método:** prueba A/B.

### Experiment Card 8 (Prioridad 8) — Q6: Producto sugerido con frase contextual

**Tipo:** Guiada por una creencia (belief-led) · **W/H:** How · **Materia prima:** I3, C2, 6.3 (5)

**Anverso (Front Side)**

1. **QUESTION.** ¿Cómo influye mostrar, tras una simulación aprobada, un producto sugerido con una frase contextual en lugar de la lista genérica sobre la proporción de personas que abren la ficha de un producto?
2. **WHY.** La evaluación 6.3 pidió conectar mejor lo practicado con la tienda. Si la frase contextual aumenta el interés, la tienda deja de ser un anexo y pasa a ser parte del aprendizaje.
3. **WHAT (lo más simple útil).** **Objeto de indagación:** el efecto de la frase contextual sobre el interés por la tienda. **Método:** cambiar, para la mitad de los usuarios, el encabezado de la sugerencia por una frase del tipo «Producto recomendado para practicar lo aprendido en RCP» (prueba A/B de contenido). **Por qué es lo más simple útil:** cambia únicamente un texto. **Alternativa descartada:** entrevistas, que no miden clics reales.
4. **HYPOTHESIS.**
   - **Premisa (belief):** I3, un producto relacionado con lo practicado despierta más interés que una lista genérica.
   - **H1:** la frase contextual aumentará en 10 puntos porcentuales (10 % → 20 %, supuesto) la proporción de simulaciones aprobadas tras las cuales se abre la ficha de un producto.
   - **H0:** la frase contextual no produce diferencias significativas en la apertura de fichas (p ≥ α).
   - **Plantilla XDPD:** creemos que relacionar el producto con lo practicado despierta interés; la evidencia se reflejará en la proporción de aperturas de ficha tras una simulación aprobada (M7), bajo las circunstancias de usuarios asignados al azar a la sugerencia genérica o contextual.
   - **Verificación:** testeable (un cambio de texto en la sugerencia), falseable (igual apertura de fichas refuta H1) y medible (apertura de ficha tras una simulación aprobada).
   - **Decisión si se rechaza H0:** usar la frase contextual en todas las sugerencias de producto.

**Reverso (Reverse Side)**

5. **MEASURES.**
   - **Métrica primaria representativa:** M7 (interés por la tienda).
   - **Métricas complementarias:** M21 (conversión a carrito desde la sugerencia).
   - **Métricas de salud (Do No Harm):** M4 (retención) no debe bajar más de 5 puntos frente al control.
6. **CONDITIONS.** **Control (A):** sugerencia genérica actual. **Tratamiento (B):** sugerencia con frase contextual. **Criterio de inclusión:** usuarios que aprueban una simulación. **Criterio de exclusión:** cuentas de administración, cuentas de prueba y usuarios inscritos en otro experimento que modifique el mismo recorrido (8.2.3). **Asignación:** al azar, la mitad por variante.
7. **SCALE & RIGOR.**
   - **Significancia (α):** 0.05.
   - **Poder estadístico (1 − β):** 0.80.
   - **Efecto mínimo detectable (MDE):** +10 puntos (relativo +100 %) sobre una tasa base de 10 % (supuesto).
   - **Tamaño muestral (n):** 197 usuarios por variante (394 en total).
   - **Ventana y duración:** hasta completar la muestra; el evento se mide en cada simulación aprobada. Entra a la población el 60 % de los usuarios nuevos: 21.9 semanas con 30 por semana y 6.6 con 100.
   - **Regla de no-peeking:** No se revisan los resultados antes de reunir la muestra completa (8.2.2): antes solo se verifica que los datos se registren y cuántos hay.
   - **Efecto novedad:** se compara M7 de la primera mitad de la muestra con el de la segunda; si el efecto de la segunda mitad es menos de la mitad del de la primera, se informa como posible efecto novedad.
   - **Método:** prueba A/B de contenido.

### Experiment Card 9 (Prioridad 9) — Q4: Primera simulación y punto de entrada

**Tipo:** Exploratoria · **W/H:** Where · **Materia prima:** K2

**Anverso (Front Side)**

1. **QUESTION.** ¿En qué tipo de emergencia y desde qué punto de entrada (catálogo, filtro, tarjeta «continuar» del dashboard) inician su primera simulación los usuarios nuevos?
2. **WHY.** Saber qué atrae primero permite ordenar el catálogo, decidir qué mostrar en el dashboard y elegir con qué contenido empezar una campaña.
3. **WHAT (lo más simple útil).** **Objeto de indagación:** la distribución real de la primera simulación por tipo de emergencia y punto de entrada. **Método:** registrar el tipo de emergencia y el punto de entrada de la primera simulación de cada usuario nuevo (análisis exploratorio de eventos). **Por qué es lo más simple útil:** el evento de inicio de simulación ya basta. **Alternativa descartada:** una encuesta de preferencias, con sesgo de deseabilidad.
4. **HYPOTHESIS.**
   - **SIN HIPÓTESIS.** Es una pregunta exploratoria: no existe una creencia previa probada sobre las preferencias reales de los usuarios nuevos. Forzar una hipótesis contaminaría la recolección con sesgos de confirmación (creencias latentes) y provocaría un bucle método-pregunta, en el que el método elegido terminaría definiendo la pregunta.
   - **Qué se espera descubrir:** la distribución de la primera simulación por tipo de emergencia, por punto de entrada y por dificultad.
   - **Decisión:** no tiene decisión de adopción; sus resultados alimentan la matriz de 8.4.2 y las preguntas nuevas.

**Reverso (Reverse Side)**

5. **MEASURES.**
   - **Métrica primaria representativa:** M22 (distribución de la primera simulación por tipo de emergencia, punto de entrada y dificultad, en porcentaje).
   - **Métricas complementarias:** Ninguna.
   - **Métricas de salud (Do No Harm):** M9 (abandono de simulaciones): registrar el evento no debe aumentarlo más de 5 puntos frente a la línea base.
6. **CONDITIONS.** **Criterio de inclusión:** usuarios nuevos que inician al menos una simulación. **Criterio de exclusión:** cuentas de administración, cuentas de prueba y usuarios inscritos en otro experimento que modifique el mismo recorrido (8.2.3). **Control:** no aplica; es una observación sin intervención.
7. **SCALE & RIGOR.**
   - **Muestra y granularidad:** al menos 97 primeras simulaciones (margen de error de ±10 puntos al 95 % de confianza).
   - **Poder estadístico:** no se calcula; no hay hipótesis que falsear.
   - **Ventana temporal:** hasta alcanzar la cifra. Entra a la población el 80 % de los usuarios nuevos: 4.0 semanas con 30 por semana y 1.2 con 100.
   - **Regla de calidad:** los patrones se agrupan por tipo de emergencia y punto de entrada, sin emitir juicios causales precipitados.
   - **Método:** análisis exploratorio cuantitativo de eventos.

### Experiment Card 10 (Prioridad 10) — Q10: Frecuencia de regreso

**Tipo:** Exploratoria · **W/H:** When · **Materia prima:** K4, C4

**Anverso (Front Side)**

1. **QUESTION.** ¿Cada cuánto tiempo vuelven los usuarios a practicar y qué relación existe entre el intervalo entre sesiones y la precisión de la sesión siguiente?
2. **WHY.** La retención de habilidades de primeros auxilios decae con el tiempo (1.2). Conocer los intervalos reales indica cuándo conviene recordar a una persona que practique.
3. **WHAT (lo más simple útil).** **Objeto de indagación:** el intervalo entre sesiones y su relación con la precisión. **Método:** registrar las sesiones de cada usuario durante 45 días y cruzar el intervalo entre sesiones con la precisión de la sesión siguiente (análisis exploratorio de cohorte). **Por qué es lo más simple útil:** los eventos de sesión y de simulación ya permiten el cruce. **Alternativa descartada:** un diario del usuario, por su carga excesiva.
4. **HYPOTHESIS.**
   - **SIN HIPÓTESIS.** Es una pregunta exploratoria: no existe una creencia previa probada sobre la relación entre la separación de las sesiones y el desempeño. Forzar una hipótesis contaminaría la recolección con sesgos de confirmación (creencias latentes) y provocaría un bucle método-pregunta, en el que el método elegido terminaría definiendo la pregunta.
   - **Qué se espera descubrir:** el intervalo típico entre sesiones y su relación con la precisión de la sesión siguiente.
   - **Decisión:** no tiene decisión de adopción; sus resultados alimentan la matriz de 8.4.2 y las preguntas nuevas.

**Reverso (Reverse Side)**

5. **MEASURES.**
   - **Métrica primaria representativa:** M23 (intervalo entre sesiones).
   - **Métricas complementarias:** M24 (correlación entre el intervalo y la precisión de la sesión siguiente).
   - **Métricas de salud (Do No Harm):** M9 (abandono de simulaciones): registrar las sesiones no debe aumentarlo más de 5 puntos frente a la línea base.
6. **CONDITIONS.** **Criterio de inclusión:** usuarios con al menos tres sesiones. **Criterio de exclusión:** cuentas de administración, cuentas de prueba y usuarios inscritos en otro experimento que modifique el mismo recorrido (8.2.3). **Control:** no aplica; es una observación sin intervención.
7. **SCALE & RIGOR.**
   - **Muestra y granularidad:** al menos 100 usuarios con tres o más sesiones.
   - **Poder estadístico:** no se calcula; no hay hipótesis que falsear.
   - **Ventana temporal:** 45 días por usuario. Entra a la población el 20 % de los usuarios nuevos: 23.1 semanas con 30 por semana y 11.4 con 100.
   - **Regla de calidad:** la correlación de Spearman se informa con su intervalo de confianza, sin inferir causalidad.
   - **Método:** análisis exploratorio de cohorte con registro de sesiones.

### Resumen de parámetros de diseño y rigor experimental

**Parámetros de las diez tarjetas.**

| Prioridad | Tarjeta | Tipo | Método | α | Poder | MDE | N total | Ventana | Duración con 30 / 100 por semana | Estado |
| :-: | --- | --- | --- | :-: | :-: | --- | --- | --- | --- | --- |
| 1 | Q5 — Abandono de una simulación | Exploratoria | Mensaje contextual y entrevistas | — | — | — | 30 respuestas y 8 entrevistas | Hasta 30 respuestas o 6 semanas | 6.2 / 1.9 semanas | Implementada (8.3.3) |
| 2 | Q7 — Costo del primer cupón | Belief-led | A/B/C | 0.025 | 0.80 | +20 puntos | 345 | 30 días | 27.3 / 11.2 semanas | Implementada (8.3.3) |
| 3 | Q1 — Guía de bienvenida | Belief-led | A/B | 0.05 | 0.80 | +20 puntos | 182 | 7 días | 7.1 / 2.8 semanas | Implementada (8.3.3) |
| 4 | Q8 — Bonificación por racha | Belief-led | A/B de gamificación | 0.05 | 0.80 | +1 día | 126 | 14 días y seguimiento hasta 60 | 14.6 / 10.4 semanas | Diseñada y en espera |
| 5 | Q3 — Experiencia previa | Belief-led | Cohortes (observacional) | 0.05 | 0.80 | +20 puntos | 158 | 7 días | 12.0 / 4.3 semanas | Diseñada y en espera |
| 6 | Q9 — Umbral de aprobación | Belief-led | A/B/C | 0.025 | 0.80 | +5 puntos | 516 | 14 días | 45.0 / 14.9 semanas | Diseñada y en espera |
| 7 | Q2 — Recompensa visible | Belief-led | A/B | 0.05 | 0.80 | +0.75 simulaciones | 126 | 14 días | 8.0 / 3.8 semanas | Diseñada y en espera |
| 8 | Q6 — Producto sugerido | Belief-led | A/B de contenido | 0.05 | 0.80 | +10 puntos | 394 | Hasta completar la muestra | 21.9 / 6.6 semanas | Diseñada y en espera |
| 9 | Q4 — Primera simulación | Exploratoria | Análisis de eventos | — | — | ±10 puntos (95 %) | 97 | Hasta alcanzar la cifra | 4.0 / 1.2 semanas | Diseñada y en espera |
| 10 | Q10 — Frecuencia de regreso | Exploratoria | Análisis de cohorte | — | — | — | 100 usuarios | 45 días | 23.1 / 11.4 semanas | Diseñada y en espera |

**Criterios metodológicos aplicados en el plan.**

| Criterio metodológico | Estándar aplicado |
| --- | --- |
| Probar vs. validar | Evaluaciones neutrales con H1 y H0 explícitas en las siete preguntas guiadas por una creencia |
| Preguntas exploratorias | Ausencia obligatoria de H1 y H0 en Q5, Q4 y Q10, para evitar creencias latentes y el bucle método-pregunta |
| Métricas de salud | Guardrails *Do No Harm* con umbral en las diez tarjetas |
| Certeza estadística | α = 0.05 (0.025 por comparación con corrección de Bonferroni cuando hay tres variantes) y poder (1 − β) = 0.80 |
| Tamaño de muestra | Calculado en función de α, 1 − β y el MDE específico de cada pregunta (8.2.2) |
| Regla de no-peeking | Prohibido detener un experimento ni mirar sus resultados antes de reunir la muestra completa |
| Efecto novedad | Ventana de 60 días en la prueba de racha (Q8) y comparación entre la primera y la segunda parte de la ventana en Q2 y Q6 |
| Simplest useful thing | El objeto de indagación se separa de la técnica de desarrollo en el campo 3 de cada tarjeta |
| Datos mínimos | Identificador seudónimo, sin nombres ni correos (8.2.5) |

Siguiendo el consejo del libro de no experimentar con soluciones sin haber contrastado sus premisas, las tres tarjetas de mayor prioridad son las que se convierten en historias de usuario en 8.3.1. Las siete restantes quedan **diseñadas pero no ejecutadas** y esperan en el backlog de preguntas.
