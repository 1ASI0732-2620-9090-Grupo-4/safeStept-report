# 8.6. To-Be Software Platform Pre-launch

Esta sección prepara el lanzamiento de la plataforma «To-Be», es decir, SafeStep con los experimentos incorporados: un video que presenta el producto a quien llegue por primera vez y una matriz que resume el sistema desde cuatro lentes (global, económico, ambiental y social).

## 8.6.1. About-the-Product Intro Video

**Propósito y público.** Un video corto de presentación de SafeStep para quien visita la Landing Page o abre la aplicación por primera vez, antes del lanzamiento a los tres segmentos objetivo (estudiantes universitarios, comunidades vecinales y brigadistas). Complementa el video *About-the-Product* de 5.3, que explica el producto completo en 19 minutos; este lo resume y muestra además lo nuevo: la guía de bienvenida, el sistema de monedas explicado y los cupones. El tono es el del producto: cercano, claro y sin tecnicismos.

**Datos del video (por completar al publicarlo).**

| Elemento | Información |
| --- | --- |
| Título | Video About-the-Product (Intro) — SafeStep |
| Duración prevista | 3 minutos |
| Estado | **Pendiente de grabar** |
| URL en OneDrive del docente | Pendiente |
| URL en YouTube (para incrustarlo en la Landing Page) | Pendiente |
| Duración final | Pendiente |

[CAPTURA PENDIENTE C-807 · chapter-8/video-intro-producto.png: captura de un cuadro representativo del video con su URL y su duración]

**Guion previsto.** La grabación sigue este guion; los tiempos son referenciales y los responsables siguen el reparto del video de 5.3.

| Escena | Tiempo | Responsable | Imagen | Narración |
| :-: | :-: | --- | --- | --- |
| 1 | 0:00 – 0:25 | Melgarejo Quiroz, Josep Eliu | Titulares y estadísticas de emergencias cotidianas; logotipo de SafeStep | «Un atragantamiento, una quemadura, una persona que se desmaya: la mayoría no sabe qué hacer en los primeros minutos. SafeStep nace para cambiar eso practicando.» |
| 2 | 0:25 – 0:55 | Ayala Fernandez, Jorge Brayan | Landing Page: propuesta de valor y botón «Empezar» | «SafeStep es una plataforma para aprender primeros auxilios con simulaciones guiadas, pensada para estudiantes, vecinos y brigadistas.» |
| 3 | 0:55 – 1:35 | Flores Eusebio, Angel Thyago | Registro, dashboard con la guía de bienvenida de tres pasos (Figura 8.3.1) y primera simulación | «Al entrar, una guía de tres pasos te explica cómo ganar XP, qué son las SafeCoins y cómo funcionan las misiones. Después eliges una simulación y practicas con retroalimentación inmediata.» |
| 4 | 1:35 – 2:15 | Sanchez Espinoza, Mathias Enrique | Resultado de una simulación, saldo de SafeCoins y página de cupones (Figura 8.3.3) | «Cada simulación aprobada te da SafeCoins. Las cambias por cupones de descuento en la tienda, para armar tu botiquín gastando menos.» |
| 5 | 2:15 – 2:45 | Todo el equipo | Testimonio de una persona entrevistada en la validación | Testimonio positivo grabado en las entrevistas de validación (6.3 u 8.3.4) |
| 6 | 2:45 – 3:00 | Melgarejo Quiroz, Josep Eliu | Pantalla final con la dirección de la aplicación | «Practica hoy, ayuda mañana. Entra a SafeStep.» |

**Requisitos de la entrega del video** (según el Anexo C del enunciado): grabar con voz clara, mostrar la interfaz real con datos de ejemplo, incluir **al menos un testimonio positivo** de una persona que participó en las entrevistas de validación, subir una versión al OneDrive del docente y otra a YouTube para incrustarla en la Landing Page, e indicar en esta sección el cuadro de video, ambas direcciones y la duración. El testimonio debe ser real y con permiso de la persona; mientras no se grabe, el video no se publica.

## 8.6.2. Resumen usando Gees Framework

**Matriz de resumen del sistema informático (Framework GEES).** Resume SafeStep con las cuatro lentes del curso. Cada hallazgo se puede comprobar en el informe o en el código; donde no se midió algo, la fila lo dice, en lugar de inventar una cifra.

| Lente GEES | Indicador / Criterio clave | Hallazgo / Estado del sistema | Estándar internacional de referencia |
| --- | --- | --- | --- |
| **Global** | Interoperabilidad, soberanía de datos y cadena de suministro tecnológica | **Interoperabilidad:** API REST con 76 operaciones documentadas con OpenAPI (3 nuevas de los experimentos), consumida por la aplicación web y la aplicación Android sin acoplarse a su implementación (5.2.6). **Datos:** contraseñas con BCrypt, sesión con JWT, y en los experimentos una clave seudónima con sal en lugar del nombre o el correo (8.3.3.5); el almacén de datos está en un servicio de nube de terceros en el extranjero, por lo que la transferencia transfronteriza se rige por la Ley N.° 29733. **Cadena de suministro:** dependencias de Maven y npm analizadas con SonarQube, imagen de contenedor publicada en Docker Hub (7.2); **no hay** inventario de componentes (SBOM) ni firma de imágenes. | ISO/IEC 27001 (seguridad de la información) e ISO/IEC 27701 (privacidad). **Alineación parcial, sin certificación** |
| **Economic** | Costo total de propiedad (TCO), eficiencia operativa y retorno | **Costo:** el producto se ejecuta en planes gratuitos (Render, GitHub Pages y Docker Hub) y con herramientas de código abierto o con versión gratuita (Jenkins, SonarQube, Prometheus y Grafana), por lo que el costo es principalmente de horas de trabajo; el plan gratuito de Render suspende la API tras unos 15 minutos sin tráfico (7.4). **Eficiencia operativa:** el pipeline automatiza Checkstyle (0 observaciones), 296 pruebas con 93.9 % de cobertura y análisis de calidad (7.1 y 8.3.3.5). **Retorno:** los experimentos buscan que cada cambio de monedas y cupones se decida con evidencia; su retorno **no se ha medido con datos reales** (los resultados de 8.4 son simulados). | ISO/IEC 25010 (calidad del software) y marcos de gestión financiera de TI. **Sin cálculo de TCO ni ROI** |
| **Environmental** | Huella de carbono, eficiencia energética y residuos electrónicos | **No se midió.** No se consultó ni se calculó el consumo energético ni el PUE de los servicios de nube utilizados. **Acciones de diseño que reducen consumo:** los eventos se envían en lotes de hasta 50 en vez de uno por petición, solo se registran los 12 eventos necesarios, se eliminan a los 90 días y los administradores no generan eventos (8.2.8 y 8.3.3.5). Sin residuos electrónicos propios, porque no hay servidores propios. | ISO 14001 (gestión ambiental) y GHG Protocol. **Sin huella calculada** |
| **Social** | Accesibilidad (UX/UI), equidad y protección del usuario | **Accesibilidad:** interfaz con componentes de Angular Material (teclado y roles ARIA), español e inglés, diseño responsivo, y una evaluación heurística con 5 problemas de usabilidad y diseño inclusivo documentados (6.3.3); **no se hizo** una auditoría formal con WCAG 2.2 ni con lector de pantalla. **Equidad:** el experimento de precio podría tratar distinto a personas de una misma comunidad; se mitiga con la devolución de la diferencia en SafeCoins al cerrarlo (compromiso pendiente, matriz ética). **Protección del usuario:** datos mínimos, texto libre aparte y acceso por roles. **Contribución social:** aprender primeros auxilios mejora la respuesta de la comunidad ante emergencias. | ISO 26000 (responsabilidad social), WCAG 2.2 (accesibilidad web) y ODS 3 (salud y bienestar), 4 (educación de calidad) y 11 (comunidades sostenibles) |

**Lectura de la matriz.** Los cuatro lentes muestran el mismo patrón: el producto tiene bases sólidas de calidad y de protección de datos que se pueden comprobar, y vacíos que el equipo conoce y declara en lugar de cubrirlos con cifras. Los tres compromisos más importantes para antes de abrir el producto al público son: una auditoría de accesibilidad WCAG 2.2, la eliminación automática de los registros de uso a los 90 días y un primer cálculo de costos (la política de privacidad con el aviso de los experimentos se publicó el 30 de noviembre, en los términos 1.1) de la infraestructura cuando se salga de los planes gratuitos.
