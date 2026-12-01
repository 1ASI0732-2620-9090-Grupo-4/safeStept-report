# 8.2. Experiment Design

La fase de diseño convierte cada pregunta de 8.1 en un experimento confiable. Siguiendo a Rissen, el diseño descansa en tres pilares: las **hipótesis** (qué creemos que pasará), las **medidas** (cómo detectaremos la evidencia) y las **condiciones** (en qué entorno lo probaremos), y se completa con la **escala** (cuánta evidencia hace falta) y el **método** (con qué técnica se recogerá). Todo se decide antes de escribir una sola línea de código.

Siguiendo el plan de experimentación de la clase, esos elementos **no se reparten en secciones separadas**: el diseño completo de cada experimento está reunido en los campos 3 a 7 de su **tarjeta autosuficiente** (8.1.5), de modo que se lee en un solo lugar. Por eso las secciones del enunciado *Hypotheses*, *Measures* y *Conditions* se integran en las tarjetas y esta sección se renumera. Aquí queda lo que es común a todos los experimentos:

| Sección | Qué reúne |
| --- | --- |
| 8.2.1. Domain Business Metrics | El catálogo cerrado de métricas M1 a M24 a las que se refieren las medidas de las tarjetas |
| 8.2.2. Scale Calculations and Decisions | Las fórmulas del tamaño de muestra, cómo se estima la duración, las reglas de decisión y las decisiones de escala |
| 8.2.3. Methods Selection | La herramienta de recolección y los principios que rigen todos los experimentos |
| 8.2.4. Data Analytics: Goals, KPIs and Metrics Selection | Los objetivos analíticos y sus indicadores |
| 8.2.5. Web and Mobile Tracking Plan | Los eventos que emite la aplicación |

Los valores de partida que aparecen como «(supuesto)» no son mediciones: SafeStep no registra hoy el comportamiento de uso (8.1.1), así que cada tasa base es una estimación de planificación que debe reemplazarse por la medición de un experimento de línea base antes de ejecutar el experimento correspondiente.

## 8.2.1. Domain Business Metrics

Esta sección alinea la medición de los experimentos con los objetivos del negocio. Aquí se definen **todas** las métricas del dominio de SafeStep que se usarán para evaluar los experimentos, cada una con su **fórmula de cálculo**, su **técnica de recolección** y su **meta deseada**. Es el catálogo cerrado de métricas: las *Experiment Cards* (8.1.5) y los indicadores (8.2.4) solo pueden referirse a métricas definidas en esta tabla, por su código. No se permiten métricas ad-hoc ni no definidas previamente; así se evita decidir con *vanity metrics* (visitas totales, clics totales) que no distinguen si la persona aprendió o solo navegó.

**Métrica guía (norte):** **simulaciones aprobadas por usuario activo por semana**. Resume el propósito del producto, que las personas practiquen y mejoren, y es la que se espera que mueva el conjunto de los experimentos.

La **técnica de recolección** indica de dónde sale el dato: *datos existentes* son los que SafeStep ya guarda (intentos terminados, transacciones de monedas, cupones canjeados); *eventos* son los que habilita el plan de seguimiento de 8.2.5, que hoy no existen. Las **metas** que dependen de una tasa base son supuestos de planificación (8.2.2) y se confirman con la línea base; las de preguntas exploratorias son criterios de suficiencia, no de mejora.

| Código | Métrica | Fórmula | Técnica de recolección | Meta deseada | Preguntas |
| --- | --- | --- | --- | --- | --- |
| M1 | Activación | Usuarios nuevos que terminan su primera simulación en 7 días ÷ usuarios nuevos | Eventos `account_registered` y `simulation_completed` | ≥ 70 % en la variante con guía (base supuesta 50 %) | Q1 |
| M2 | Amplitud de práctica | Simulaciones distintas completadas por usuario en 14 días | Datos existentes (intentos terminados) | ≥ 2.75 en la variante con recompensa visible (base supuesta 2.0) | Q2 |
| M3 | Regularidad | Días con al menos una simulación completada en 14 días | Datos existentes (fecha de finalización de los intentos) | ≥ 4 días con bonificación (base supuesta 3) | Q8 |
| M4 | Retención | Usuarios de la cohorte que vuelven entre el día 2 y el 7 ÷ usuarios de la cohorte | Evento `session_started` | No bajar más de 5 puntos frente al control (métrica de salud) | Q1, Q3, Q6, Q7 |
| M5 | Economía de monedas | SafeCoins emitidas ÷ SafeCoins gastadas en cupones, por semana | Datos existentes (transacciones de monedas y cupones canjeados) | Entre 1.0 y 3.0 (supuesto, se calibra con la línea base) | Q7, Q9 |
| M6 | Canje del primer cupón | Usuarios elegibles que canjean su primer cupón en 30 días ÷ usuarios elegibles | Datos existentes (cupones canjeados) y evento `coupon_redeemed` | ≥ 60 % con el precio de 100 monedas (base supuesta 40 %) | Q7 |
| M7 | Interés por la tienda | Simulaciones aprobadas tras las cuales se abre la ficha de un producto sugerido ÷ simulaciones aprobadas | Eventos `product_suggestion_shown` y `product_opened` | ≥ 20 % con la frase contextual (base supuesta 10 %) | Q6 |
| M8 | Aprendizaje observable | Precisión del segundo intento menos precisión del primero, en la misma simulación (puntos) | Datos existentes (intentos terminados) | Diferencia de al menos +5 puntos frente al control | Q9 |
| M9 | Abandono de simulaciones | Simulaciones iniciadas y no terminadas ÷ simulaciones iniciadas | Eventos `simulation_started` y `simulation_completed` | No empeorar más de 5 puntos frente al control; en Q3, describir la diferencia entre grupos (base supuesta 20 % y 40 %) | Q3, Q2, Q4, Q5, Q10 |
| M10 | Motivos de abandono | Respuestas por motivo ÷ respuestas totales (%) | Evento `simulation_exit_reason` | 30 respuestas; actuar sobre cualquier motivo que supere 30 % | Q5 |
| M11 | Respuesta al mensaje de salida | Respuestas al mensaje ÷ veces que se mostró el mensaje | Eventos `simulation_exit_prompted` y `simulation_exit_reason` | ≥ 50 % (supuesto) | Q5 |
| M12 | Paso de abandono | Distribución de los abandonos por paso (1 a 4) | Evento `simulation_exit_prompted` (propiedad `stepIndex`) | Descriptiva: identificar el paso con más abandonos | Q5 |
| M13 | Tiempo hasta la primera simulación | Mediana de horas entre el registro y la primera simulación completada | Eventos `account_registered` y `simulation_completed` | Menor que en el control (secundaria de Q1) | Q1 |
| M14 | Omisión de la guía | Usuarios que omiten la guía sin completarla ÷ usuarios a los que se les mostró | Eventos `welcome_guide_viewed` y `welcome_guide_dismissed` | ≤ 40 % (supuesto) | Q1 |
| M15 | Racha de tres días | Usuarios que completan simulaciones tres días seguidos ÷ usuarios del grupo | Evento `streak_updated` | Mayor en la variante con bonificación (secundaria de Q8) | Q8 |
| M16 | Precisión promedio | Promedio de la precisión (%) de las simulaciones completadas | Datos existentes (intentos terminados) | No bajar más de 3 puntos frente al control (métrica de salud) | Q8, Q3 |
| M17 | Tasa de reintento | Intentos de una simulación ya intentada antes por la misma persona ÷ intentos totales | Datos existentes (intentos terminados) | Descriptiva; no se fija meta | Q2, Q9 |
| M18 | Monedas ganadas por usuario | SafeCoins ganadas por usuario en la ventana del experimento | Datos existentes (transacciones de monedas) | Descriptiva; vigilar junto con M5 | Q7, Q8, Q9, Q2 |
| M19 | Saldo sin gastar | Mediana del saldo de monedas al día 30 | Evento `session_started` (propiedad `balance`) | Descriptiva; vigilar junto con M5 | Q7 |
| M20 | Abandono tras un intento no aprobado | Usuarios con un intento no aprobado que no inician otra simulación en 7 días ÷ usuarios con un intento no aprobado | Eventos `simulation_completed` (propiedad `passed`) y `simulation_started` | No empeorar más de 5 puntos frente al control (métrica de salud) | Q9 |
| M21 | Conversión a carrito desde la sugerencia | Usuarios que agregan al carrito un producto abierto desde la sugerencia ÷ usuarios que lo abrieron | Eventos `product_opened` y `product_added_to_cart` | Descriptiva (secundaria de Q6) | Q6 |
| M22 | Distribución de la primera simulación | Primeras simulaciones por tipo de emergencia, por punto de entrada y por dificultad (%) | Evento `simulation_started` (primera de cada usuario) | 97 primeras simulaciones (±10 puntos al 95 %) | Q4 |
| M23 | Intervalo entre sesiones | Mediana de días entre sesiones consecutivas de un usuario | Evento `session_started` | Descriptiva: 100 usuarios con tres o más sesiones | Q10 |
| M24 | Correlación intervalo–precisión | Correlación de Spearman entre el intervalo previo y la precisión de la sesión siguiente | Eventos `session_started` y `simulation_completed` | Descriptiva: informar el coeficiente y su intervalo | Q10 |

**Equilibrio entre métricas.** M5 es una métrica de equilibrio de la economía del producto: si las monedas se emiten mucho más rápido de lo que se gastan, pierden valor; si casi no se emiten, no motivan. Los experimentos Q7, Q8 y Q9 modifican las entradas y salidas de esa economía, por lo que M5 se vigila como métrica de salud en ellos.

## 8.2.2. Scale Calculations and Decisions

La escala es la cantidad de evidencia que hay que reunir para que una respuesta sea útil y confiable. Depende de tres parámetros que protegen al producto de los dos errores posibles:

- **Nivel de significancia (α = 0.05):** la probabilidad aceptada de un falso positivo (error tipo I): creer que hay una mejora cuando solo hay ruido.
- **Poder estadístico (1 − β = 0.80):** la probabilidad de detectar un efecto real; su complemento es el falso negativo (error tipo II): descartar una mejora real porque el experimento no fue lo bastante sensible.
- **Efecto mínimo detectable (MDE):** el cambio más pequeño, respecto de la métrica base, que justificaría implementar la función. Puede expresarse como diferencia absoluta (de 50 % a 70 % son 20 puntos) o relativa (un aumento de 40 %).

Cuanto menor es el MDE o mayor la certeza exigida, mayor es la muestra y más largo el experimento. Por eso se fijó un MDE que justifica el esfuerzo de construir cada cambio y no uno arbitrariamente pequeño.

### Fórmulas

Para comparar dos proporciones, con prueba bilateral, el tamaño por variante es:

`n = (Z(1−α/2) + Z(1−β))² · [p₁(1 − p₁) + p₂(1 − p₂)] / (p₂ − p₁)²`

Para comparar dos medias, con desviación estándar σ y diferencia mínima δ:

`n = 2 · σ² · (Z(1−α/2) + Z(1−β))² / δ²`

Con α = 0.05 y potencia 0.80, `Z(0.975) = 1.96` y `Z(0.80) = 0.8416`. En los experimentos con tres variantes se compara cada variante contra el control y se aplica la **corrección de Bonferroni**: α = 0.05 / 2 = 0.025 por comparación (`Z(0.9875) = 2.2414`). Para las preguntas exploratorias se usa el margen de error de una proporción: `n = Z² · 0.25 / e²`, que con e = ±10 puntos y 95 % de confianza da 97.

### Resultado del cálculo

El valor base, el MDE, la desviación estándar, el nivel de significancia y el tamaño de muestra de cada experimento están en el campo 7 de su tarjeta (8.1.5); aquí solo se explica cómo se calcularon.

### Duración estimada

La duración depende del tráfico que SafeStep reciba, que hoy no se conoce. Se estima en dos escenarios supuestos: **30 usuarios nuevos por semana** (conservador, sin campaña) y **100 por semana** (con una campaña dirigida a universidades, comunidades vecinales y grupos de brigadistas). La duración es el tiempo para reunir la muestra más la ventana de observación; el porcentaje es la fracción de usuarios nuevos que entra a la población del experimento (supuesto).

La duración de cada experimento se calcula como `n total ÷ (usuarios nuevos por semana × fracción que entra a la población) + ventana de observación`. Las cifras de cada pregunta están en el campo 7 de su tarjeta y se comparan en la tabla de parámetros que cierra 8.1.5.

### Reglas de decisión

Un experimento solo vale si cambia lo que el equipo hace después. Por eso se fija de antemano qué se decidirá según el resultado, una vez reunida la muestra completa y sin haber mirado antes.

| Resultado | Decisión |
| --- | --- |
| El valor p es menor que α y la diferencia alcanza el efecto mínimo detectable, sin deterioro en las métricas de salud | **Adoptar** la variante para todos los usuarios |
| El valor p es menor que α, pero la diferencia es menor que el efecto mínimo | **Iterar**: el efecto existe pero es menor que el que justifica el cambio; se adopta solo si su costo de mantenimiento es muy bajo, o se rediseña la variante |
| El valor p es mayor o igual que α con la muestra completa | **Descartar** la variante, mantener H0 y revisar la premisa que la originó |
| Alguna métrica de salud empeora más que el margen fijado en 8.2.1 | **No adoptar**, aunque la medida principal mejore, y registrar el daño observado |
| La muestra no se completó | **Informar como evidencia preliminar**, sin declarar significancia, y decidir si se amplía el plazo |

**Qué se hará con cada pregunta si se rechaza H0:** la decisión de cada experimento está en el campo 4 de su tarjeta (8.1.5). Las preguntas exploratorias (Q5, Q4 y Q10) no tienen decisión de adopción: sus resultados alimentan la matriz de 8.4.2 y las preguntas nuevas.

### Decisiones de escala

1. **Medir antes de comparar.** Como las tasas base son supuestos, la primera acción es un **experimento de línea base** de dos semanas, sin intervención, que registre los eventos de 8.2.5. Los cálculos se rehacen con las tasas medidas. Si una tasa base real difiere mucho del supuesto, cambia el tamaño de muestra y la decisión de ejecutar.
2. **Umbral de ejecutabilidad.** Se considera ejecutable en un periodo académico un experimento que reúna su muestra en **12 semanas o menos**. Con 30 usuarios nuevos por semana lo son Q1, Q2, Q4, Q5 y, en el límite, Q3; con 100 por semana lo son todos salvo Q9 (14.9 semanas). Q8 solo lo es con 100 por semana (10.4 semanas), porque exige una ventana de 60 días contra el efecto novedad. Q9 queda diseñado pero no se ejecutará salvo que el tráfico supere ese nivel o se acepte un MDE mayor, y por modificar una regla educativa exige además una revisión previa del equipo.
3. **Corrección por comparaciones múltiples.** Q7 y Q9 usan Bonferroni (α = 0.025) porque comparan dos variantes con el mismo control.
4. **Qué se hará si no se alcanza la muestra.** No se declarará significancia con menos usuarios que el tamaño calculado. Un resultado con muestra incompleta se informa como evidencia preliminar, con su intervalo de confianza, y no como respuesta a la pregunta.
5. **Regla de «no mirar».** No se revisan los resultados antes de alcanzar la muestra: solo se verifica, a los pocos días de empezar, que los datos se estén registrando, y después la cantidad de datos, no los resultados. Detener un experimento al ver una ventaja prematura invalida su confiabilidad estadística.
6. **Experimentos de línea base y exploratorios.** Q4, Q5 y Q10 no calculan poder estadístico porque no hay hipótesis que falsear; su escala se define por precisión (Q4), saturación de categorías (Q5) y tamaño de cohorte (Q10).
7. **Efecto novedad.** Las mecánicas que se repiten (la racha, el texto de la recompensa, la sugerencia de la tienda) pueden perder atractivo con el tiempo, y medirlas solo al principio exagera su efecto. Q8, que es la más expuesta, se observa durante 60 días y vuelve a calcular su medida entre los días 46 y 60; Q2 y Q6 comparan la primera parte de su ventana con la segunda. En todos los casos, si el efecto posterior es menos de la mitad del inicial, se informa como efecto novedad y no se adopta la variante sin repetir el experimento.

## 8.2.3. Methods Selection

El método es el vehículo técnico con el que se recogerán los datos. No todo experimento de software es una prueba A/B, y no toda prueba A/B exige modificar el código en producción. Para cada pregunta se aplicó el filtro de **lo más simple útil** (*simplest useful thing*): el método más económico y rápido que siga siendo capaz de alcanzar el MDE diseñado sin contaminar los datos.

El objeto de indagación, el método elegido, por qué es lo más simple útil y la alternativa descartada de cada pregunta están en el campo 3 de su tarjeta (8.1.5).

### Herramienta de recolección y análisis

Además del método de cada pregunta hay que decidir con qué herramienta se recogerán y analizarán los datos. Se compararon cinco opciones con criterios cualitativos; los planes y precios de cada proveedor cambian, por lo que deben verificarse antes de contratar cualquiera.

| Criterio | Registro propio (eventos en PostgreSQL) | Google Analytics 4 | Mixpanel | PostHog | Matomo |
| --- | --- | --- | --- | --- | --- |
| Costo | Sin costo adicional: usa la base de datos existente | Gratuito con límites en los informes | Plan gratuito con límite de eventos | Código abierto; también ofrece servicio alojado | Código abierto autoalojado; el servicio alojado es de pago |
| Cruce con datos internos (intentos, monedas, cupones) | Directo, con una consulta SQL | Requiere exportar a un almacén de datos externo | Requiere sincronizar datos | Requiere sincronizar datos | Requiere sincronizar datos |
| Asignación de variantes | La decide el backend y queda en el mismo registro | Depende de herramientas externas de pruebas | Depende de integraciones | Incluye banderas de funcionalidad y experimentos | Complemento o integración externa |
| Control y privacidad de los datos | Total: los datos no salen de la infraestructura y se pueden borrar a los 90 días | Los datos se procesan en servicios de terceros | Servicio de terceros | Total si se autoaloja | Total si se autoaloja |
| Esfuerzo de integración | Medio: hay que construir el punto de entrada y el servicio del frontend (TS32 y TS34) | Bajo | Bajo | Medio | Medio |
| Análisis estadístico | Hay que calcularlo (pruebas de proporciones y de medias) | Informes de exploración, sin prueba de hipótesis | Informes de embudos y retención | Incluye análisis de experimentos | Informes básicos |

**Decisión.** Se adopta el **registro propio** como fuente primaria de datos. Las razones son tres. Primero, las métricas más importantes (M5, M6, M8, M16, M18) combinan datos de uso con intentos, monedas y cupones que ya están en la base de datos de SafeStep, y cruzarlos es inmediato si los eventos viven allí. Segundo, el backend asigna las variantes y debe guardarlas junto al evento, sin depender de un servicio externo. Tercero, los datos de uso de personas que practican primeros auxilios se mantienen bajo control del equipo, de acuerdo con la Ley N.° 29733 de Protección de Datos Personales del Perú, con retención limitada a 90 días tras el experimento. El costo es construir el registro (historias TS32 a TS34) y calcular a mano las pruebas estadísticas, algo asumible porque solo se usan dos fórmulas (8.2.2). Si el volumen o la necesidad de análisis crecen, PostHog es la alternativa que se reevaluaría, porque se puede autoalojar y trae análisis de experimentos.

### Principios que rigen todos los experimentos

- **No hacer daño.** El riesgo colateral sobre la experiencia de los usuarios debe ser proporcional al aprendizaje esperado. Los experimentos no tocan pagos reales: las SafeCoins no tienen valor monetario y no se modifica el pago con Stripe. Las métricas de salud de 8.1.5 son la alerta temprana; si una de ellas empeora de forma marcada por razones técnicas (por ejemplo, errores del sistema), el experimento se detiene sin revisar la medida principal.
- **Datos mínimos y seudónimos.** Se registra un identificador seudónimo, nunca nombres, correos ni texto libre que identifique a alguien. Las respuestas libres de Q5 son opcionales y se revisan antes de citarse.
- **Consentimiento.** Se informa en la aplicación que las pantallas pueden variar para mejorar el producto y que hay registro anónimo de uso; las entrevistas de Q5 requieren aceptación explícita. El aviso en la aplicación se implementó el 30 de noviembre de 2026 (8.3.3.3), con la opción de no participar.
- **Experimentos en paralelo.** Dos experimentos que actúan sobre el mismo recorrido pueden contaminarse. Q1 (primera simulación) y Q7 (primer cupón) comparten a los usuarios nuevos y Q1 modifica cuántas monedas se ganan al principio, lo que afecta quién es elegible para Q7. Por eso se ejecutan en fases: **fase 1** (semanas 1 a 8): línea base, Q5 y Q1; **fase 2**: Q7, con usuarios que se registraron después de cerrar Q1. Q5 no asigna variantes (solo pregunta al abandonar) y puede correr junto a cualquiera de los dos.
- **Asignación independiente.** Cuando dos experimentos sí coinciden, cada uno usa su propio nombre en el cálculo de la variante, de modo que las asignaciones no estén correlacionadas.

## 8.2.4. Data Analytics: Goals, KPIs and Metrics Selection

Para no medir «todo» se parte de los objetivos analíticos, se derivan las preguntas que los responden y se eligen los indicadores mínimos: un enfoque Goal–Question–Metric. Medir sin propósito genera deuda técnica, ralentiza la aplicación y aumenta el riesgo de privacidad; por eso cada indicador de la tabla se retirará al terminar el experimento que lo necesita.

| Objetivo analítico | Pregunta | KPI | Meta o umbral de decisión | Fuente | Frecuencia de revisión |
| --- | --- | --- | --- | --- | --- |
| Entender por qué se abandona | Q5 | M10 Motivos de abandono (%) | 30 respuestas en total; actuar sobre cualquier motivo que supere 30 % | Evento de motivo de salida | Al cerrar el experimento |
| Calibrar el valor de las monedas | Q7 | M6 Canje del primer cupón en 30 días, por variante | Diferencia de 20 puntos con p < 0.025 | Cupones canjeados | Al cerrar el experimento |
| Mejorar la activación | Q1 | M1 Activación | Diferencia de 20 puntos con p < 0.05 | Eventos de inicio y fin de simulación | Al cerrar el experimento |
| Sostener la regularidad | Q8, Q10 | M3 Regularidad; M23 Intervalo entre sesiones | +1 día con p < 0.05; intervalo descriptivo | Intentos y sesiones | Al cerrar el experimento |
| Retener a quienes tienen experiencia | Q3 | M9 Abandono de simulaciones (nivel Básico), por grupo | Diferencia de 20 puntos con p < 0.05 | Inicio, fin y perfil | Al cerrar el experimento |
| Equilibrar la economía | Q7, Q8, Q9 | M5 Economía de monedas | Entre 1.0 y 3.0 (supuesto, a calibrar con la línea base) | Transacciones de monedas | Semanal, como métrica de salud |
| Medir aprendizaje observable | Q9 | M8 Aprendizaje observable | +5 puntos con p < 0.025 | Intentos | Al cerrar el experimento |
| Vincular tienda y aprendizaje | Q6 | M7 Interés por la tienda | +10 puntos con p < 0.05 | Eventos de tienda | Al cerrar el experimento |

**Indicadores que no se usarán.** Visitas totales, clics totales y tiempo total en la aplicación (medidas de volumen sin interpretación), y la satisfacción declarada como sustituto del comportamiento: los antecedentes de 1.2 muestran que el interés y la autopercepción no equivalen a estar preparado.

**Qué datos ya existen y cuáles faltan.** Los intentos terminados, las transacciones de monedas y los cupones canjeados ya se guardan y alimentan M2, M3, M5, M8, M16, M17 y M18 (y parte de M6). Faltan los eventos de inicio de simulación, abandono, navegación, sesión, tienda, carrito y asignación de variante, que habilitan el resto de las métricas de 8.2.1 y que se definen en 8.2.5. Hasta que existan, los experimentos que dependen de ellos no pueden ejecutarse.

## 8.2.5. Web and Mobile Tracking Plan

El plan de seguimiento define qué eventos emite la aplicación, cuándo y con qué propiedades. Se limita a lo que necesitan los diez experimentos.

**Propiedades comunes a todos los eventos**

| Propiedad | Tipo | Descripción |
| --- | --- | --- |
| `eventId` | texto | Identificador único del evento, para evitar duplicados |
| `occurredAt` | fecha y hora (UTC) | Momento del evento |
| `userKey` | texto | Identificador seudónimo del usuario (huella del identificador interno, sin nombre ni correo) |
| `sessionId` | texto | Identificador de la sesión de uso |
| `platform` | `web` o `mobile` | Plataforma que emite el evento |
| `appVersion` | texto | Versión de la aplicación |
| `assignments` | objeto | Variante asignada en cada experimento activo, por ejemplo `{"welcome-guide": "B"}` |

**Eventos**

| Evento | Se emite cuando | Propiedades propias | Preguntas | Web | Móvil |
| --- | --- | --- | --- | --- | --- |
| `account_registered` | Se crea una cuenta | `priorExperience` (sí o no) | Q3 | Se implementa | Pendiente |
| `session_started` | La persona abre la aplicación con sesión iniciada | `balance` (saldo de SafeCoins) | Q7, Q10 | Se implementa | Pendiente |
| `welcome_guide_viewed` | Se muestra la guía de bienvenida | — | Q1 | Se implementa | Pendiente |
| `welcome_guide_step` | Se avanza un paso de la guía | `step` (1 a 3) | Q1 | Se implementa | Pendiente |
| `welcome_guide_dismissed` | Se omite o se cierra la guía | `completed` (sí o no) | Q1 | Se implementa | Pendiente |
| `simulation_started` | Se contesta o se abre el primer paso de una simulación | `simulationId`, `emergencyType`, `difficulty`, `entryPoint` | Q1, Q3, Q4, Q5 | Se implementa | Pendiente |
| `simulation_step_answered` | Se responde un paso | `stepIndex`, `correct` | Q5, Q9 | Se implementa | Pendiente |
| `simulation_exit_prompted` | Se muestra el mensaje de salida | `stepIndex` | Q5 | Se implementa | Pendiente |
| `simulation_exit_reason` | La persona elige un motivo | `reason`, `hasFreeText`, `stepIndex` | Q5 | Se implementa | Pendiente |
| `simulation_completed` | Se termina una simulación | `simulationId`, `accuracy`, `passed`, `attemptNumber`, `earnedCoins`, `multiplier`, `passThreshold` | Q1, Q2, Q3, Q8, Q9, Q10 | Se implementa | Pendiente |
| `reward_preview_viewed` | Se muestra la recompensa del próximo intento | `previewCoins` | Q2 | Definido; no se emite en esta iteración | Pendiente |
| `streak_updated` | Cambia la racha de días consecutivos | `streakDays`, `bonusApplied` | Q8 | Definido; no se emite en esta iteración | Pendiente |
| `coupon_viewed` | Se abre la página de cupones | `balance` | Q7 | Se implementa | Pendiente |
| `coupon_redeemed` | Se canjea un cupón | `couponId`, `costShown`, `balanceBefore` | Q7 | Se implementa | Pendiente |
| `product_suggestion_shown` | Se muestra la sugerencia tras una simulación aprobada | `variant`, `productId` | Q6 | Definido; no se emite en esta iteración | Pendiente |
| `product_opened` | Se abre la ficha de un producto sugerido | `productId`, `fromSuggestion` | Q6 | Definido; no se emite en esta iteración | Pendiente |
| `product_added_to_cart` | Se agrega al carrito un producto abierto desde la sugerencia | `productId`, `fromSuggestion` | Q6 | Definido; no se emite en esta iteración | Pendiente |

**Estado de la implementación (26 de noviembre de 2026).** En esta iteración se implementan los experimentos Q5, Q7 y Q1 (8.3). Por eso la aplicación web emite los 12 eventos que ellos necesitan; los 5 eventos de las tarjetas que quedan en espera (Q2, Q6 y Q8) están definidos y el backend ya los acepta, pero la aplicación todavía no los emite (columna «Web» de la tabla). La propiedad `priorExperience` de `account_registered` tampoco se envía hasta que se construya la pregunta de experiencia previa de Q3.

**Cobertura de las métricas.** Cada métrica de 8.2.1 se puede calcular con los datos que ya existen o con los eventos de esta tabla, y ningún evento queda sin una métrica que lo justifique:

| Evento | Métricas que alimenta |
| --- | --- |
| `account_registered` | M1, M13 |
| `session_started` | M4, M19, M23, M24 |
| `welcome_guide_viewed`, `welcome_guide_step`, `welcome_guide_dismissed` | M14 |
| `simulation_started` | M9, M20, M22 |
| `simulation_step_answered` | Análisis del paso de abandono (apoya a M12) |
| `simulation_exit_prompted` | M11, M12 |
| `simulation_exit_reason` | M10, M11 |
| `simulation_completed` | M1, M9, M13, M16, M17, M18, M20, M24 |
| `reward_preview_viewed` | Verifica la exposición a la variante de Q2 (M2) |
| `streak_updated` | M15 |
| `coupon_viewed`, `coupon_redeemed` | M6 |
| `product_suggestion_shown`, `product_opened`, `product_added_to_cart` | M7, M21 |

**Reglas de captura**

1. Los eventos se envían en lotes al backend mediante un punto de entrada nuevo (`POST /api/v1/analytics/events`), que los valida y los guarda en una tabla propia, separada de los datos del producto.
2. Si el envío falla, no se interrumpe la experiencia de la persona: el evento se descarta o se reintenta una vez.
3. El texto libre de `simulation_exit_reason` no se guarda en la tabla de eventos; si la persona lo escribe, se almacena aparte, solo con el identificador seudónimo.
4. Los eventos se conservan 90 días después de cerrar el experimento que los necesita y luego se eliminan; la tabla no se usa para ningún otro fin.
5. **Móvil.** La aplicación Android (5.2.5) todavía no emite eventos de analítica; cuando lo haga usará el mismo esquema con `platform = mobile`, de modo que los resultados de web y móvil se puedan comparar. Esa columna se completará entonces.
