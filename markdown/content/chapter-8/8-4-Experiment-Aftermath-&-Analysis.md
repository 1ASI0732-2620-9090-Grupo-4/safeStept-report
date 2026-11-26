# 8.4. Experiment Aftermath & Analysis

Esta fase interpreta lo que dejaron los experimentos: qué se decide con cada resultado y qué preguntas nuevas aparecen. Se aplican las reglas fijadas **antes** de mirar los datos en 8.2.5: nivel de significancia de 0.05 (0.025 con Bonferroni cuando hay tres variantes), efecto mínimo detectable (MDE), métricas de salud y regla de decisión.

> **Aviso sobre los datos.** Los números de esta sección provienen de un **registro de eventos simulado**, no de usuarios reales. El profesor del curso permitió simular los datos de los experimentos, y se hizo con un script reproducible (`scripts/experiments/simulate_events.py`, semilla fija) que genera eventos con las mismas columnas de la tabla `usage_events` del backend. Los efectos «verdaderos» que se asumieron se declararon en el script antes de ejecutarlo y no se ajustaron para obtener un resultado. Lo que esta sección demuestra es que **el procedimiento de análisis funciona y que las decisiones se toman con las reglas de 8.2.5**; no dice nada sobre el comportamiento de las personas que usarán SafeStep. Cuando haya datos reales basta exportar la tabla y ejecutar el mismo script de análisis.

## 8.4.1. Analysis and Interpretation of Results

### Datos y procedimiento

| Aspecto | Valor |
| --- | --- |
| Origen | Registro de eventos simulado (semilla `20261126`), con las columnas de `usage_events` |
| Tamaño | 3,584 eventos de 527 usuarios simulados |
| Fase 1 (Q1 y Q5) | 182 usuarios nuevos: 91 sin guía (A) y 91 con guía (B), reclutados en 8 semanas simuladas |
| Fase 2 (Q7) | 345 usuarios nuevos que ganaron al menos 100 SafeCoins: 115 por precio (100, 150 y 200), registrados después de cerrar la fase 1 (8.2.6) |
| Asignación | La misma regla del backend (`VariantAssigner`): SHA-256 del experimento y la clave del usuario, con lo que los grupos salen casi iguales sin ser exactos; se dejó de enrolar en una variante al llegar a su muestra planificada |
| Análisis | `scripts/experiments/analyze_experiments.py`: prueba z de dos proporciones (bilateral), intervalos de confianza de Wilson y de la diferencia, métricas de 8.2.2 |
| Verificación del análisis | `test_experiments.py`: reproduce a mano la prueba z y el intervalo de Wilson, y los tamaños de muestra de 8.2.5 (91 y 115) |

**Efectos asumidos al simular** (los números que el análisis debe recuperar con el ruido propio del muestreo): activación de 50 % sin guía y 66 % con guía; canje del primer cupón de 58 %, 42 % y 30 % con 100, 150 y 200 monedas; retención entre el día 2 y el 7 de 45 % en todos los grupos (43 % con 200 monedas); una respuesta al mensaje de salida de 55 % con la distribución de motivos 32, 18, 22, 18 y 10 %.

### Q1 — Guía de bienvenida (H1: la guía sube 20 puntos la activación)

| Variante | Usuarios | Terminan su primera simulación en 7 días (M1) | Tasa | IC 95 % (Wilson) |
| --- | :-: | :-: | :-: | :-: |
| A (control) | 91 | 47 | 51.6 % | 41.5 % – 61.6 % |
| B (con guía) | 91 | 62 | 68.1 % | 58.0 % – 76.8 % |

<div align="center">
  <img src="../../assets/images/chapter-8/q1-activacion.png" alt="Activación por variante en Q1" width="760"/>
  <p><i><b>Figura 8.4.1.</b> Q1 (datos simulados): primera simulación terminada en 7 días, con intervalo de confianza de 95 %. <b>Fuente</b>: Elaboración propia con <code>analyze_experiments.py</code></i></p>
</div>

- **Prueba.** Diferencia de 16.5 puntos (IC 95 %: 2.4 a 30.5), z = 2.269, **p = 0.0233 < 0.05**. Se **rechaza H0**: la diferencia no parece ser azar.
- **Frente al MDE.** El MDE era de 20 puntos y la diferencia observada es de 16.5; el intervalo (2.4 a 30.5) incluye valores muy por debajo y por encima de 20. Con esta muestra no se puede afirmar que el efecto alcance lo que justifica el cambio.
- **Medidas secundarias.** M13: la mediana del tiempo hasta la primera simulación terminada es de 28.0 horas con guía y 30.8 sin ella (diferencia pequeña y solo descriptiva). M14: el 37.4 % de quienes vieron la guía la omitió (34 de 91), dentro de la meta de 40 % o menos.
- **Métrica de salud.** M4 (retención entre el día 2 y el 7): 38.5 % con guía frente a 39.6 % sin ella, una diferencia de −1.1 puntos (p = 0.879); no se deterioró más del margen de 5 puntos.
- **Decisión (regla de 8.2.5): Iterar.** El efecto es significativo, pero menor que el MDE. La guía no daña nada y su costo de mantenimiento es bajo, por lo que se **conserva activa** mientras se rediseña (véase Q13 en 8.4.2): más de un tercio de los usuarios la omite, y acortarla o convertirla en una misión es la forma más barata de acercar el efecto al MDE.

### Q7 — Precio del primer cupón (H1: 100 monedas sube el canje a 60 %; 200 lo reduce)

| Variante | Precio | Elegibles | Canjearon en 30 días (M6) | Tasa | IC 95 % (Wilson) |
| --- | :-: | :-: | :-: | :-: | :-: |
| A | 100 monedas | 115 | 73 | 63.5 % | 54.4 % – 71.7 % |
| B (control) | 150 monedas | 115 | 51 | 44.3 % | 35.6 % – 53.5 % |
| C | 200 monedas | 115 | 34 | 29.6 % | 22.0 % – 38.5 % |

<div align="center">
  <img src="../../assets/images/chapter-8/q7-canje.png" alt="Canje del primer cupón por precio" width="760"/>
  <p><i><b>Figura 8.4.2.</b> Q7 (datos simulados): primer cupón canjeado en 30 días según su precio, con intervalo de confianza de 95 %. <b>Fuente</b>: Elaboración propia con <code>analyze_experiments.py</code></i></p>
</div>

Cada variante se compara con el control de 150 monedas y, por ser dos comparaciones con el mismo control, el nivel de significancia es **0.025** (Bonferroni).

| Comparación | Diferencia (puntos) | IC 97.5 % de la diferencia | z | p | Resultado |
| --- | :-: | :-: | :-: | :-: | --- |
| 100 frente a 150 | +19.1 | 4.7 a 33.6 | 2.910 | 0.0036 | Significativa (< 0.025); menor que el MDE de 20 |
| 200 frente a 150 | −14.8 | −28.9 a −0.7 | −2.322 | 0.0202 | Significativa (< 0.025), en el sentido esperado: más precio, menos canje |

- **Interpretación.** Se **rechaza H0**: el precio cambia el canje. La tasa baja de forma ordenada al subir el precio (63.5 %, 44.3 % y 29.6 %), lo que apoya la premisa A3 de 8.1.2: el precio decide si las monedas se perciben alcanzables.
- **Frente al MDE.** El precio de 100 monedas sube el canje 19.1 puntos, casi el MDE de 20, pero con un intervalo amplio (4.7 a 33.6).
- **Métrica de salud M5 (economía de monedas).** Monedas emitidas entre monedas gastadas: 2.23 con 100, 2.10 con 150 y 2.41 con 200; todas dentro del rango deseado de 1.0 a 3.0. Bajar el precio no desbalancea la economía en este escenario.
- **Métrica de salud M4 (retención).** Frente al control, +7.8 puntos con 100 monedas y −7.0 con 200 (IC 97.5 %: −20.8 a +6.9, p = 0.26). La variante de 200 monedas supera el margen de 5 puntos en la estimación, pero el intervalo incluye el cero; como esa variante no es candidata a adoptarse, no cambia la decisión.
- **Decisión (regla de 8.2.5): Iterar.** El precio de 100 monedas mejora el canje de forma significativa pero algo por debajo del MDE. No se fija todavía como precio estándar: conviene probar un precio intermedio (Q11 en 8.4.2) antes de recalibrar los demás cupones. La variante de 200 monedas confirma el sentido de H1 y se descarta como opción de adopción.

### Q5 — Motivo del abandono (pregunta exploratoria, sin hipótesis)

| Motivo (M10) | Respuestas | % | IC 95 % |
| --- | :-: | :-: | :-: |
| Me interrumpieron | 5 | 31.2 % | 14.2 % – 55.6 % |
| No entendí cómo funcionan las monedas | 4 | 25.0 % | 10.2 % – 49.5 % |
| Es muy difícil | 4 | 25.0 % | 10.2 % – 49.5 % |
| Es muy larga | 3 | 18.8 % | 6.6 % – 43.0 % |
| Otro motivo | 0 | 0 % | — |

<div align="center">
  <img src="../../assets/images/chapter-8/q5-motivos.png" alt="Motivos de abandono en Q5" width="760"/>
  <p><i><b>Figura 8.4.3.</b> Q5 (datos simulados): motivos de abandono de una simulación (16 respuestas), con intervalo de confianza de 95 %. <b>Fuente</b>: Elaboración propia con <code>analyze_experiments.py</code></i></p>
</div>

- **Respuesta al mensaje (M11).** El mensaje se mostró 27 veces y se respondió 16 (59.3 %), por encima de la meta de 50 %. Tres personas escribieron un texto libre.
- **Paso de abandono (M12).** 6, 6, 9 y 6 abandonos en los pasos 1, 2, 3 y 4 (22.2, 22.2, 33.3 y 22.2 %): no hay un paso único donde se concentre el abandono.
- **Suficiencia.** El criterio de 8.2.1 pide **30 respuestas** y 8 entrevistas, y hay **16**. La muestra es insuficiente, de modo que el resultado se informa como **evidencia preliminar**, sin sacar conclusiones.
- **Qué se puede decir.** «Me interrumpieron» (31.2 %) supera el 30 % que la meta de M10 fija para actuar, pero su intervalo de confianza (14.2 a 55.6 %) es tan ancho que no se distingue de «no entendí cómo funcionan las monedas» ni de «es muy difícil» (25 %). Que las monedas generen confusión aparece en una de cada cuatro respuestas, lo que coincide con el problema #1 de la evaluación heurística de 6.3.3 y con la hipótesis detrás de Q1.
- **Decisión.** Q5 **no se cierra**: se mantiene abierta hasta reunir 30 respuestas y completar las 8 entrevistas de 8.3.4. No tiene decisión de adopción (8.2.5); sus resultados alimentan el backlog de 8.4.2.

### Resumen de decisiones

| Pregunta | Resultado | Decisión según 8.2.5 | Qué se hace |
| --- | --- | --- | --- |
| Q1 | p = 0.0233; +16.5 puntos frente a un MDE de 20; sin deterioro de M4 | **Iterar** | La guía sigue activa; se rediseña para bajar su omisión (Q13) |
| Q7 | 100 frente a 150: p = 0.0036, +19.1 puntos; 200 frente a 150: p = 0.0202, −14.8 puntos | **Iterar** | No se fija todavía el precio estándar; se prueba un precio intermedio (Q11) |
| Q5 | 16 respuestas de 30 necesarias | **Evidencia preliminar** | Sigue abierto hasta completar la muestra y las entrevistas |

### Límites del análisis

- **Los datos son simulados** (véase el aviso inicial): los porcentajes confirman el procedimiento, no el producto.
- **Una sola corrida.** El resultado de una simulación con una semilla es una de las muchas que podrían darse; por ejemplo, con 91 usuarios por grupo el poder estadístico es de 0.8 para un efecto de 20 puntos, de modo que para un efecto real de 16 puntos es habitual no alcanzar la significancia en parte de las repeticiones.
- **Saldo suficiente en Q7.** Los usuarios de Q7 se simularon con un saldo suficiente para canjear en cualquier variante; en producción, quien gana menos de 200 monedas con una simulación no puede canjear en la variante C, un efecto que sí forma parte de lo que mide el experimento.
- **No hay datos móviles.** El experimento solo cubre la aplicación web (8.3.3.4).
- **Elegibilidad.** La población de Q7 se acotó a quienes tenían al menos 100 monedas al ver los cupones, como define 8.2.4.

## 8.4.2. Re-scored and Re-prioritized Question Backlog

Con lo aprendido se puntúan de nuevo las preguntas con los mismos criterios de 8.1.4 (Confianza, Riesgo, Impacto e Interés, de 1 a 5; en caso de empate se prioriza el mayor Riesgo y luego el mayor Impacto) y se agregan las preguntas nuevas que dejaron los resultados.

**Preguntas nuevas.**

| ID | Pregunta | Nace de | Por qué |
| --- | --- | --- | --- |
| Q11 | ¿Un precio intermedio para el primer cupón (por ejemplo, 120 monedas) alcanza el MDE de 20 puntos de canje sin desbalancear la economía (M5)? | Q7: 100 monedas logra 19.1 puntos, casi el MDE, con un intervalo amplio | El precio estándar no se fija hasta saber si un valor intermedio funciona igual o mejor |
| Q12 | ¿Poder guardar el avance de una simulación interrumpida y retomarla reduce el abandono por «me interrumpieron»? | Q5: «me interrumpieron» es el motivo más frecuente (31.2 %), con evidencia preliminar | Si se confirma, la solución es de producto y no de recompensas |
| Q13 | ¿Una guía más corta, o presentada como misión, baja la omisión de la guía (hoy 37.4 %) sin perder su efecto en la activación? | Q1: efecto significativo pero menor que el MDE, y M14 en 37.4 % | Es la vía más barata para acercar la guía al MDE |

**Matriz actualizada.** Se destaca en negrita lo que cambió respecto de 8.1.4.

| Prioridad | ID | C | R | I | IN | Total | Cambio respecto de 8.1.4 |
| :-: | --- | :-: | :-: | :-: | :-: | :-: | --- |
| 1 | Q5 | **3** | **4** | 5 | 4 | **16** | Mantiene el primer lugar: la muestra es insuficiente; sube la confianza porque ya hay una primera pista, y baja el riesgo porque la causa más probable (interrupciones) no daña el aprendizaje |
| 2 | Q7 | **3** | **3** | 5 | **4** | **15** | De 16 a 15: ya se sabe que el precio importa; falta saber cuánto |
| 3 | Q8 | 3 | 3 | 4 | 5 | **15** | Sin cambios en su puntuación; sube del lugar 4 al 3 porque Q1 baja de 15 a 13 |
| 4 | Q12 | 2 | 4 | 4 | 4 | **14** | **Nueva**, nacida de Q5 |
| 5 | Q3 | 4 | 3 | 4 | 3 | **14** | Sin cambios |
| 6 | Q9 | 2 | 4 | 4 | 3 | **13** | Sin cambios; sigue exigiendo revisión educativa |
| 7 | Q2 | 2 | 3 | 4 | 4 | **13** | Sin cambios |
| 8 | Q11 | 3 | 3 | 3 | 4 | **13** | **Nueva**, nacida de Q7 |
| 9 | Q1 | **4** | **2** | **4** | **3** | **13** | De 15 a 13: la guía ya funciona; solo falta mejorarla (Q13) |
| 10 | Q6 | 3 | 2 | 4 | 3 | **12** | Sin cambios |
| 11 | Q13 | 4 | 2 | 3 | 3 | **12** | **Nueva**, nacida de Q1 |
| 12 | Q4 | 2 | 2 | 3 | 4 | **11** | Sin cambios |
| 13 | Q10 | 3 | 2 | 3 | 2 | **10** | Sin cambios |

**Lectura.** El orden cambia poco, como corresponde a un backlog ancho (8.1.4): lo aprendido no invalida las demás preguntas, y las tres nuevas cuelgan de las respuestas obtenidas. Q5 sigue primero porque su muestra no se completó; el siguiente experimento que conviene ejecutar es **Q8** (bonificación por racha), ya diseñado y que solo necesita eventos que el sistema ya recibe (`streak_updated`), o **Q12** si las 8 entrevistas de 8.3.4 confirman que las interrupciones son el motivo principal.

**Estado de las diez tarjetas.** Q5, Q7 y Q1 se ejecutaron (con datos simulados); Q8, Q3, Q9, Q2, Q6, Q4 y Q10 siguen diseñadas y en espera (8.3.2). Las preguntas I7, I8 y K5 de 8.1.4 siguen siendo candidatas de una segunda ronda.
