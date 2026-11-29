# Manuel Colan Torres

**Ingeniería de datos · Google Cloud · IA aplicada**

Construyo aplicaciones que convierten datos en información que un equipo puede consultar y usar. Me interesa el recorrido completo, desde la captura y el procesamiento hasta la interfaz y el despliegue.

[LinkedIn](https://www.linkedin.com/in/manuel-colan-torres-0b6504174/)

## Meeting Intelligence

Desarrollé una aplicación que graba el audio de reuniones en plataformas como Teams y Google Meet. Usa IA para resumirlas, extraer acuerdos y próximos pasos, y vincularlos con fragmentos de la transcripción. El dashboard organiza las reuniones por proyecto y genera actas.

**[Probar la demo](https://mcolantorres-max.github.io/meeting_intelligence_public/?meeting=demo-1)** · [Abrir el grabador](https://mcolantorres-max.github.io/meeting_intelligence_public/recorder/) · [Ver el código](https://github.com/mcolantorres-max/meeting_intelligence_public) · [Explorar la arquitectura](https://mcolantorres-max.github.io/meeting_intelligence_public/architecture.html)

[![Dashboard de Meeting Intelligence con el resumen de una reunión ficticia, la lista de proyectos y el botón para generar un acta](assets/meeting-intelligence.jpg)](https://mcolantorres-max.github.io/meeting_intelligence_public/?meeting=demo-1)

*La demo usa reuniones ficticias. El grabador de prueba conserva las pistas en la pestaña.*

### Decisiones técnicas

- **Captura y orquestación.** El grabador separa el audio del sistema y el micrófono. Cloud Storage y Eventarc activan un flujo de Workflows que ejecuta el procesamiento en Cloud Run Jobs.
- **Análisis con evidencia.** Speech-to-Text transcribe las pistas y Gemini extrae resultados estructurados. En el dashboard puedes consultar el fragmento que sustenta un acuerdo.
- **Datos y entrega.** BigQuery sirve el historial de reuniones por proyecto. El repositorio incluye pruebas automatizadas y una guía de despliegue reproducible en Google Cloud.
