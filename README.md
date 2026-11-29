![Manuel Colan Torres, Experto Cloud en Alicorp. Certificación Associate Cloud Engineer de Google Cloud y máster de EIP International Business School.](assets/portada-profesional.jpg)

# Manuel Colan Torres

**Experto Cloud en Alicorp**

Soy ingeniero de Sistemas e Informática con experiencia en ingeniería de datos. En Alicorp trabajo de forma transversal con distintas áreas para diseñar, evaluar y operar soluciones en Google Cloud.

[LinkedIn](https://www.linkedin.com/in/manuel-colan-torres-0b6504174/)

## Áreas de trabajo

- **Arquitectura e ingeniería de datos.** Diseño de arquitecturas y flujos de procesamiento de datos en GCP.
- **Infraestructura e integraciones.** Evaluación de servicios cloud y de la viabilidad técnica de integrar sistemas.
- **FinOps.** Análisis y optimización de costos en la nube.
- **DataOps.** Automatización de la entrega y operación de flujos de datos.

## Formación y certificaciones

- **Máster en Programación Avanzada en Python para Big Data, Hacking y Machine Learning** · EIP International Business School.
- **Associate Cloud Engineer** · Google Cloud.
- **Insignias de Google Cloud** en implementación de pipelines de CI/CD y desarrollo de agentes con Agent Development Kit (ADK).

## Servicios y herramientas

| Área | Tecnologías |
| --- | --- |
| Datos | BigQuery, Cloud Storage, Python y SQL |
| Servicios y orquestación | Cloud Run, Eventarc y Workflows |
| Automatización de entregas | Git y GitHub Actions |
| IA aplicada | Vertex AI (Gemini) y Speech-to-Text |

## Proyectos personales

### Meeting Intelligence

Aplicación que graba solo el audio de reuniones en plataformas como Teams y Google Meet. Usa IA para extraer acuerdos y próximos pasos con evidencia de la transcripción. El dashboard permite consultar reuniones por proyecto y generar actas.

**[Probar la demo](https://mcolantorres-max.github.io/meeting_intelligence_public/?meeting=demo-1)** · [Abrir el grabador](https://mcolantorres-max.github.io/meeting_intelligence_public/recorder/) · [Ver el código](https://github.com/mcolantorres-max/meeting_intelligence_public) · [Explorar la arquitectura](https://mcolantorres-max.github.io/meeting_intelligence_public/architecture.html)

[![Dashboard de Meeting Intelligence con el resumen de una reunión ficticia, la lista de proyectos y el botón para generar un acta](assets/meeting-intelligence.jpg)](https://mcolantorres-max.github.io/meeting_intelligence_public/?meeting=demo-1)

*La demo usa reuniones ficticias. El grabador de prueba conserva las pistas en la pestaña.*

<details>
<summary>Decisiones técnicas del proyecto</summary>

- **Captura y orquestación.** El grabador separa el audio del sistema y el micrófono. Cloud Storage y Eventarc activan un flujo de Workflows que ejecuta el procesamiento en Cloud Run Jobs.
- **Análisis con evidencia.** Speech-to-Text transcribe las pistas y Gemini extrae resultados estructurados. En el dashboard puedes consultar el fragmento que sustenta un acuerdo.
- **Datos y entrega.** BigQuery sirve el historial de reuniones por proyecto. El repositorio incluye pruebas automatizadas y una guía de despliegue reproducible en Google Cloud.

</details>
