# Verificación de referencias

Cada DOI se comprobó contra los metadatos oficiales de Crossref (`https://api.crossref.org/works/<DOI>`)
y el resumen contra OpenAlex/arXiv. Fecha de verificación: 26/11/2026.

| # | DOI | Autores | Año | Título | Revista | Vol. (n.º) | Páginas | ¿Coincide? |
|---|---|---|---|---|---|---|---|---|
| 1 | [10.1109/ACCESS.2023.3305687](https://doi.org/10.1109/ACCESS.2023.3305687) | V. Velepucha, P. Flores | 2023 | A Survey on Microservices Architecture: Principles, Patterns and Migration Challenges | IEEE Access | 11 | 88339–88358 | ✅ |
| 2 | [10.1109/TSE.2023.3287297](https://doi.org/10.1109/TSE.2023.3287297) | Y. Abgaz, A. McCarren, P. Elger, D. Solan, N. Lapuz, M. Bivol, G. Jackson, M. Yilmaz, J. Buckley, P. Clarke | 2023 | Decomposition of Monolith Applications Into Microservices Architectures: A Systematic Review | IEEE Trans. Softw. Eng. | 49 (8) | 4213–4242 | ✅ |
| 3 | [10.1016/j.jss.2021.111061](https://doi.org/10.1016/j.jss.2021.111061) | M. Waseem, P. Liang, M. Shahin, A. Di Salle, G. Márquez | 2021 | Design, monitoring, and testing of microservices systems: The practitioners' perspective | J. Syst. Softw. | 182 | art. 111061 | ✅ |

## Fuente oficial del caso

| Fuente | Fecha | Comprobado |
|---|---|---|
| S. Liu, "Airbnb at Scale: From Monolith to Microservices", InfoQ (QCon Plus, mayo 2022) — <https://www.infoq.com/presentations/airbnb-scalability-transition/> | Publicado el 07/04/2023 (`datePublished` de la página) | ✅ Cifras citadas (400+ servicios, 1000+ despliegues/día, 2–3 años, 11→1 llamadas) están en la transcripción |

## Qué usé de cada una

- **[Velepucha 2023]:** revisión de principios, patrones, ventajas y desventajas de monolito vs. microservicios, y retos de migración.
- **[Abgaz 2023]:** revisión sistemática de 35 estudios; propone el marco M2MDF con las fases de descomposición y concluye que la descomposición sigue siendo inmadura y con poco soporte de herramientas.
- **[Waseem 2021]:** estudio con 106 encuestas y 6 entrevistas a profesionales; la complejidad de los sistemas de microservicios es el principal reto en diseño, monitoreo y pruebas.

> Antes de entregar: abre cada enlace DOI en el navegador y confirma tú mismo los datos.
