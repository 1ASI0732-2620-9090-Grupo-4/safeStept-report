# 8.5. Continuous Learning

Un experimento solo vale si lo aprendido cambia lo que el equipo hace después (8.2.5). El aprendizaje continuo es el proceso que lo asegura: cada resultado se comparte, se decide qué hacer con él, se vuelve a puntuar el backlog de preguntas y se prepara el siguiente experimento. Esta sección define ese proceso y deja los artefactos de la sesión de *shareback* con lo aprendido en Q5, Q7 y Q1 (8.4).

> Los resultados que aparecen en los artefactos provienen de **datos simulados** (véase el aviso de 8.4). Los artefactos se llenaron con ellos para demostrar el proceso; cuando haya datos reales se rehacen con el mismo formato.

## 8.5.1. Shareback Session Artifacts: Learning Workflow

### Learning Workflow

<div align="center">
  <img src="../../assets/images/chapter-8/flujo-aprendizaje.png" alt="Flujo de aprendizaje continuo" width="900"/>
  <p><i><b>Figura 8.5.1.</b> Flujo de aprendizaje continuo: recolectar, analizar, compartir, decidir, re-priorizar y actuar. <b>Fuente</b>: Elaboración propia</i></p>
</div>

| Paso | Qué ocurre | Responsable | Artefacto de salida | Dónde está |
| :-: | --- | --- | --- | --- |
| 1. Recolectar | La aplicación web registra los eventos del plan de seguimiento; el backend los valida y los guarda. Se hacen las entrevistas de validación | Equipo de desarrollo y quien entrevista | Tabla `usage_events`, `exit_feedbacks` y registro de entrevistas | 8.2.8, 8.3.3.5 y 8.3.4 |
| 2. Analizar | Se exportan los datos al cerrar el experimento y se calculan las métricas, las pruebas y la decisión, sin mirar antes de reunir la muestra | Quien analiza | `resultados.json` y `resultados.md` y figuras | 8.4.1 y `scripts/experiments` |
| 3. Shareback | Se presenta lo aprendido al equipo en una sesión corta y se discute qué sorprendió | Quien analiza presenta; todo el equipo participa | Tarjeta de aprendizaje y acta | Esta sección |
| 4. Decidir | Se aplica la regla de decisión de 8.2.5 y se registra qué se adopta, qué se itera y qué se descarta | Líder del equipo | Registro de decisiones | Esta sección |
| 5. Re-priorizar | Se puntúan de nuevo las preguntas con la matriz de 8.1.4 y se agregan las nuevas | Equipo | Backlog actualizado | 8.4.2 |
| 6. Actuar | Se cambia el producto según la decisión o se prepara el siguiente experimento | Equipo de desarrollo | Historias en el Product Backlog | 8.3.1 y 8.3.2 |

**Reglas que sostienen el flujo.**

- **No mirar antes de tiempo.** Los resultados se miran al alcanzar la muestra completa; antes solo se comprueba que se registren datos y cuántos hay (el panel del administrador de US65 muestra conteos y ningún resultado).
- **Una decisión por pregunta.** Cada experimento termina en una decisión de la tabla de 8.2.5, incluso «evidencia preliminar», que no se presenta como respuesta.
- **El aprendizaje vuelve al backlog.** Toda sesión de *shareback* termina con la matriz de 8.4.2 actualizada.
- **Se comunica a los usuarios.** Al cerrar un experimento se informa en la aplicación qué se probó y qué se decidió, y los usuarios que pagaron más por el cupón en la variante de precio reciben la diferencia en SafeCoins (matriz ética, dimensión 3).

### Sesión de shareback

**Formato.** Sesión de 30 minutos, al cerrar cada experimento, con todo el equipo. Se prepara con una hoja de una página por experimento y se levanta un acta.

| Minuto | Actividad | Quién |
| :-: | --- | --- |
| 0–5 | Recordar la pregunta, la hipótesis (H1 y H0) y la regla de decisión fijada antes del experimento | Quien analiza |
| 5–15 | Presentar los números: tamaño de la muestra, medida principal con su intervalo, métricas de salud y límites | Quien analiza |
| 15–22 | Discutir qué sorprendió, qué dicen las entrevistas y qué explicaciones alternativas hay | Todo el equipo |
| 22–27 | Registrar la decisión y su responsable | Líder del equipo |
| 27–30 | Actualizar el backlog de preguntas y elegir el siguiente experimento | Todo el equipo |

**Quién asiste.** Los cuatro integrantes del equipo; el profesor puede asistir a la sesión de cierre del curso. La primera sesión con estos resultados se presenta en la sustentación del Trabajo Final; **no se ha realizado una sesión previa con el equipo completo**, y el acta de esa sesión queda pendiente.

### Artefacto 1: tarjetas de aprendizaje (*Learning Cards*)

Cada experimento deja una tarjeta con lo mínimo que alguien necesita para entender lo aprendido sin haber estado presente.

| | **Q1 — Guía de bienvenida** | **Q7 — Precio del primer cupón** | **Q5 — Motivo del abandono** |
| --- | --- | --- | --- |
| **Pregunta** | ¿Explicar XP, SafeCoins y misiones al empezar ayuda a terminar la primera simulación? | ¿Qué precio de 100, 150 o 200 SafeCoins maximiza el canje del primer cupón? | ¿Por qué se abandona una simulación empezada? |
| **Qué se hizo** | Guía de tres pasos para la mitad de los usuarios nuevos | Tres precios asignados al azar (1/3 cada uno) | Pregunta de salida con cinco motivos y texto opcional |
| **Qué aprendimos** | La guía sube la activación 16.5 puntos (68.1 % frente a 51.6 %), p = 0.0233 | El canje cae al subir el precio (63.5, 44.3 y 29.6 %); 100 monedas sube 19.1 puntos, p = 0.0036 | La muestra es insuficiente (16 de 30 respuestas); «me interrumpieron» lidera con un intervalo muy ancho |
| **Qué sorprendió** | El 37.4 % omite la guía; el efecto es menor que el MDE de 20 puntos | El precio de 100 casi alcanza el MDE sin desbalancear la economía (M5 = 2.23) | Una de cada cuatro respuestas es «no entendí cómo funcionan las monedas» |
| **Decisión (8.2.5)** | **Iterar:** conservar la guía y mejorarla | **Iterar:** no fijar aún el precio; probar uno intermedio | **Evidencia preliminar:** seguir recolectando |
| **Responsable** | Líder del equipo | Líder del equipo | Quien entrevista |
| **Próximo paso** | Experimento Q13 (guía más corta o como misión) | Experimento Q11 (precio de 120 monedas) | Completar 30 respuestas y las 8 entrevistas de 8.3.4; si se confirma, Q12 |
| **Confianza en el resultado** | Media: datos simulados, una sola corrida | Media: datos simulados, una sola corrida | Baja: muestra incompleta |

### Artefacto 2: registro de decisiones

| Fecha | Pregunta | Decisión | Regla aplicada | Efecto en el producto |
| --- | --- | --- | --- | --- |
| 26/11/2026 | Q1 | Iterar | p < 0.05, efecto menor que el MDE, sin deterioro de salud | La guía de bienvenida sigue activa; se abre Q13 |
| 26/11/2026 | Q7 | Iterar | p < 0.025, efecto menor que el MDE; la variante de 200 solo confirma el sentido de H1 | El precio estándar sigue en 150; se abre Q11 |
| 26/11/2026 | Q5 | Evidencia preliminar | Muestra incompleta (16 de 30) | Sin cambios; el mensaje de salida sigue activo |

Las decisiones están fechadas con el día en que se corrió el análisis simulado. Cuando se tomen con datos reales, el registro lleva la fecha de la sesión de *shareback*.

### Artefacto 3: backlog de preguntas actualizado

La matriz re-puntuada, con las tres preguntas nuevas (Q11, Q12 y Q13), está en 8.4.2.

### Artefacto 4: hoja de una página para compartir con los usuarios

Al cerrar un experimento, la aplicación debe mostrar a los usuarios un mensaje breve como el siguiente (todavía no está implementado, véase la matriz ética):

> **Gracias por ayudarnos a mejorar SafeStep.** En las últimas semanas, algunas personas vieron una guía de bienvenida, y otras pagaron un precio distinto por el cupón de 5 %. Con lo que aprendimos mantenemos la guía y seguiremos probando el precio del cupón. A quienes pagaron más por el cupón les devolvemos la diferencia en SafeCoins. No guardamos tu nombre ni tu correo en estos datos.

### Qué mejora este proceso en el siguiente ciclo

- **Medir antes de comparar.** La primera acción del siguiente ciclo es ejecutar la línea base de 8.2.5 con datos reales, porque todas las tasas base de este capítulo son supuestos.
- **Completar Q5.** Es la pregunta con menos evidencia y la que más orienta al resto.
- **Un panel de resultados para el equipo.** Hoy el panel del administrador solo cuenta usuarios, a propósito. Conviene un segundo panel, que se habilite al cerrar el experimento, que muestre los resultados con su intervalo, para que la sesión de *shareback* no dependa de ejecutar un script.
