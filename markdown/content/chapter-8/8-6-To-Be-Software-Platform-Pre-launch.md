# 8.6. To-Be Software Platform Pre-launch

Esta sección prepara el lanzamiento de la plataforma «To-Be», es decir, SafeStep con los experimentos incorporados: un video que presenta el producto a quien llegue por primera vez y una matriz que resume el sistema desde cuatro lentes (global, económico, ambiental y social).

## 8.6.1. About-the-Product Intro Video

| Elemento | Información |
| --- | --- |
| Título | Video About-the-Product - SafeStep |
| Duración | 7:40 minutos |
| Público objetivo | Estudiantes, comunidades vecinales, brigadistas y usuarios interesados en primeros auxilios |
| URL publicado en YouTube | <a href="https://youtu.be/YlQcjqJU7ko">https://youtu.be/YlQcjqJU7ko</a> |
| URL publicado en Microsoft Stream | <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u202315165_upc_edu_pe/IQAHdIbJiOywRZgck14ta4UsAcVItcjMUbz4GL6lP3_yqe0?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=MBRI2m">https://upcedupe-my.sharepoint.com/:v:/g/personal/u202315165_upc_edu_pe/</a> |

<div align="center">
    <img src="../../assets/images/chapter-5/about-the-product-tb2.png" width="700">
    <p><i><b>Fuente</b>: Elaboración propia. Screenshot representativo del Video About-the-Product.</i></p>
</div>

## 8.6.2. Resumen usando Gees Framework

**Matriz de resumen del sistema informático (Framework GEES).** Resume SafeStep con las cuatro lentes del curso. Cada hallazgo se puede comprobar en el informe o en el código; donde no se midió algo, la fila lo dice, en lugar de inventar una cifra.

| Lente GEES | Indicador / Criterio clave | Hallazgo / Estado del sistema | Estándar internacional de referencia |
| --- | --- | --- | --- |
| **Global** | Interoperabilidad, soberanía de datos y cadena de suministro tecnológica | **Interoperabilidad:** API REST con 76 operaciones documentadas con OpenAPI (3 nuevas de los experimentos), consumida por la aplicación web y la aplicación Android sin acoplarse a su implementación (5.2.6). **Datos:** contraseñas con BCrypt, sesión con JWT, y en los experimentos una clave seudónima con sal en lugar del nombre o el correo (8.3.3.5); el almacén de datos está en un servicio de nube de terceros en el extranjero, por lo que la transferencia transfronteriza se rige por la Ley N.° 29733. **Cadena de suministro:** dependencias de Maven y npm analizadas con SonarQube, imagen de contenedor publicada en Docker Hub (7.2); **no hay** inventario de componentes (SBOM) ni firma de imágenes. | ISO/IEC 27001 (seguridad de la información) e ISO/IEC 27701 (privacidad). **Alineación parcial, sin certificación** |
| **Economic** | Costo total de propiedad (TCO), eficiencia operativa y retorno | **Costo:** el producto se ejecuta en planes gratuitos (Render, GitHub Pages y Docker Hub) y con herramientas de código abierto o con versión gratuita (Jenkins, SonarQube, Prometheus y Grafana), por lo que el costo es principalmente de horas de trabajo; el plan gratuito de Render suspende la API tras unos 15 minutos sin tráfico (7.4). **Eficiencia operativa:** el pipeline automatiza Checkstyle (0 observaciones), 296 pruebas con 93.9 % de cobertura y análisis de calidad (7.1 y 8.3.3.5). **Retorno:** los experimentos buscan que cada cambio de monedas y cupones se decida con evidencia; su retorno **no se ha medido** todavía (8.4). | ISO/IEC 25010 (calidad del software) y marcos de gestión financiera de TI. **Sin cálculo de TCO ni ROI** |
| **Environmental** | Huella de carbono, eficiencia energética y residuos electrónicos | **No se midió.** No se consultó ni se calculó el consumo energético ni el PUE de los servicios de nube utilizados. **Acciones de diseño que reducen consumo:** los eventos se envían en lotes de hasta 50 en vez de uno por petición, solo se registran los 12 eventos necesarios, se eliminan a los 90 días y los administradores no generan eventos (8.2.5 y 8.3.3.5). Sin residuos electrónicos propios, porque no hay servidores propios. | ISO 14001 (gestión ambiental) y GHG Protocol. **Sin huella calculada** |
| **Social** | Accesibilidad (UX/UI), equidad y protección del usuario | **Accesibilidad:** interfaz con componentes de Angular Material (teclado y roles ARIA), español e inglés, diseño responsivo, y una evaluación heurística con 5 problemas de usabilidad y diseño inclusivo documentados (6.3.3); **no se hizo** una auditoría formal con WCAG 2.2 ni con lector de pantalla. **Equidad:** el experimento de precio podría tratar distinto a personas de una misma comunidad; se mitiga con la devolución de la diferencia en SafeCoins al cerrarlo (compromiso pendiente, matriz ética). **Protección del usuario:** datos mínimos, texto libre aparte y acceso por roles. **Contribución social:** aprender primeros auxilios mejora la respuesta de la comunidad ante emergencias. | ISO 26000 (responsabilidad social), WCAG 2.2 (accesibilidad web) y ODS 3 (salud y bienestar), 4 (educación de calidad) y 11 (comunidades sostenibles) |

**Lectura de la matriz.** Los cuatro lentes muestran el mismo patrón: el producto tiene bases sólidas de calidad y de protección de datos que se pueden comprobar, y vacíos que el equipo conoce y declara en lugar de cubrirlos con cifras. Los tres compromisos más importantes para antes de abrir el producto al público son: una auditoría de accesibilidad WCAG 2.2, la eliminación automática de los registros de uso a los 90 días y un primer cálculo de costos (la política de privacidad con el aviso de los experimentos se publicó el 30 de noviembre, en los términos 1.1) de la infraestructura cuando se salga de los planes gratuitos.
