<br>
<br>

<div align="center">
    <img src="../../assets/images/chapter-5/capitulo-5.png" alt="Capitulo 5" />
</div>

<br>
<br>

# 5.2. Landing Page, Services & Applications Implementation.

## 5.2.1. Sprint Backlogs

El desarrollo de SafeStep se organizó en siete Sprints. Los Sprints 1 a 5 se documentan con la misma estructura: Sprint Planning, matriz de líderes y colaboradores (LACX), Sprint Backlog, Development Evidence, Execution Evidence, Services Documentation Evidence, Software Deployment Evidence y Team Collaboration Insights. El Sprint 5 incorpora además el Testing Suite Evidence for Sprint Review, que documenta las suites de pruebas automatizadas. Los Sprints 6 y 7 se documentan de forma narrativa, frente por frente, con una tabla de cifras, una línea de tiempo, los hallazgos y la lista completa de commits.

| Sprint | Fecha del Sprint Planning | Enfoque |
|--------|---------------------------|---------|
| Sprint 1 | 2026-04-05 | Landing Page funcional que presenta la propuesta de valor y facilita el acceso al registro. |
| Sprint 2 | 2026-04-15 | Aplicación frontend Angular con todos los bounded contexts bajo Domain-Driven Design y json-server como fuente de datos de prueba. |
| Sprint 3 | 2026-05-03 | Backend real con Spring Boot, Java, PostgreSQL y documentación OpenAPI; el frontend pasa a consumir los servicios REST. |
| Sprint 4 | 2026-06-16 | Identity and Access Management (registro, inicio de sesión, JWT y rutas protegidas) y pagos con Stripe. |
| Sprint 5 | 2026-10-01 | Pruebas automatizadas (unitarias, de integración y BDD), integración continua con Jenkins y SonarQube, panel de administración, canje de cupones con SafeCoins y despliegue en Render. |
| Sprint 6 | 2026-10-09 al 2026-11-10 | Calidad de código (estilo de Google y SonarQube sin incidencias), imagen Docker publicada desde Jenkins, pruebas de sistema de la aplicación web, aplicación Android, recompensa aplicada en el servidor y planificación y diseño de los experimentos. |
| Sprint 7 | 2026-11-11 al 2026-11-27 | Monitoreo continuo (Prometheus, Grafana y Alertmanager), y los experimentos Q5, Q7 y Q1 en la aplicación web con sus pruebas, datos simulados y análisis. |

Las secciones 5.2.2 a 5.2.7 consolidan, por producto, la evidencia que cada Sprint fue construyendo: la Landing Page (5.2.2), la aplicación web (5.2.3), el acuerdo de servicio (5.2.4), la aplicación móvil (5.2.5), el backend (5.2.6) y la documentación de su API (5.2.7).
