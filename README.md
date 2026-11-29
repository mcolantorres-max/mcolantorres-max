# Manuel Colan Torres

**Experto Cloud en Alicorp**

Soy ingeniero de Sistemas e Informática. Trabajo con distintas áreas en arquitectura de datos, infraestructura y operación de soluciones en Google Cloud.

<picture>
  <source media="(prefers-reduced-motion: no-preference)" srcset="./assets/mapa-practica.gif" type="image/gif">
  <img src="./assets/mapa-practica.png" width="960" alt="Mapa de práctica en Google Cloud con las ramas Datos, Plataforma y Operación.">
</picture>

[Datos](#datos) · [Plataforma](#plataforma) · [Operación](#operación) · [Formación](#formación-y-certificaciones) · [Proyectos personales](#proyectos-personales) · [LinkedIn](https://www.linkedin.com/in/manuel-colan-torres-0b6504174/)

## Cómo trabajo en Google Cloud

### Datos

Diseño y evaluación de arquitecturas y flujos de procesamiento de datos en GCP.

### Plataforma

Infraestructura cloud y evaluación de la viabilidad técnica de integrar sistemas.

### Operación

FinOps para entender y optimizar costos. DataOps para automatizar la entrega y operación de flujos de datos.

<details>
<summary>Tecnologías y ejemplos de uso</summary>

Estos ejemplos se pueden consultar en mi proyecto personal Meeting Intelligence.

- **Datos.** Python y SQL para procesar información, Cloud Storage para almacenar archivos y BigQuery para consultar resultados.
- **Servicios.** Cloud Run, Eventarc y Workflows para procesar eventos y coordinar etapas en Meeting Intelligence.
- **IA aplicada.** Speech-to-Text y Gemini en Vertex AI para convertir grabaciones en transcripciones y resultados estructurados.
- **Entrega.** Git y GitHub Actions para control de versiones y pruebas del proyecto público.

</details>

## Formación y certificaciones

- **Associate Cloud Engineer** · Google Cloud.
- **Máster en Programación Avanzada en Python para Big Data, Hacking y Machine Learning** · EIP International Business School.
- **Insignias de Google Cloud** en CI/CD y desarrollo de agentes con Agent Development Kit (ADK).

## Proyectos personales

### Meeting Intelligence

Aplicación que graba el audio del sistema y el micrófono en pistas separadas. Usa IA para extraer acuerdos y próximos pasos con evidencia de la transcripción. El dashboard organiza reuniones por proyecto y permite generar actas.

**[Probar la demo](https://mcolantorres-max.github.io/meeting_intelligence_public/?meeting=demo-1)** · [Abrir el grabador](https://mcolantorres-max.github.io/meeting_intelligence_public/recorder/) · [Explorar la arquitectura](https://mcolantorres-max.github.io/meeting_intelligence_public/architecture.html) · [Ver el código](https://github.com/mcolantorres-max/meeting_intelligence_public)

[![Dashboard de Meeting Intelligence con la reunión ficticia Priorización del piloto](assets/meeting-intelligence.jpg)](https://mcolantorres-max.github.io/meeting_intelligence_public/?meeting=demo-1)

*La demo usa reuniones ficticias. El grabador de prueba conserva las pistas en la pestaña.*

<details>
<summary>Decisiones técnicas del proyecto</summary>

- **Captura y orquestación.** Eventarc y Workflows coordinan las etapas de procesamiento en Cloud Run Jobs.
- **Análisis con evidencia.** Speech-to-Text transcribe cada pista y Gemini extrae resultados que apuntan a fragmentos de la transcripción.
- **Datos y entrega.** BigQuery sirve el historial por proyecto. El repositorio documenta un despliegue reproducible en Google Cloud y mantiene un [historial público de pruebas](https://github.com/mcolantorres-max/meeting_intelligence_public/actions/workflows/tests.yml).

</details>
