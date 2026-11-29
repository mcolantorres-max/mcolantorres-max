[![Manuel Colan Torres. Ingeniería de datos, Google Cloud e IA aplicada. La portada muestra el flujo de Meeting Intelligence del audio a los acuerdos con evidencia.](assets/portada-perfil.jpg)](https://mcolantorres-max.github.io/meeting_intelligence_public/?meeting=demo-1)

# Ingeniería de datos e IA aplicada

Diseño y despliego aplicaciones de datos en Google Cloud. Trabajo con Python y SQL para convertir audio, texto y eventos en información que los equipos pueden consultar y verificar.

**[Probar Meeting Intelligence ↗](https://mcolantorres-max.github.io/meeting_intelligence_public/?meeting=demo-1)** · [LinkedIn](https://www.linkedin.com/in/manuel-colan-torres-0b6504174/)

## Meeting Intelligence

Después de una reunión, el reto es recuperar qué se acordó y de dónde salió cada decisión. Desarrollé una aplicación que graba solo el audio de reuniones en plataformas como Teams y Google Meet, lo analiza con IA y organiza los resultados por proyecto para consultar evidencias y generar actas.

[Abrir el grabador](https://mcolantorres-max.github.io/meeting_intelligence_public/recorder/) · [Ver el código](https://github.com/mcolantorres-max/meeting_intelligence_public) · [Explorar la arquitectura](https://mcolantorres-max.github.io/meeting_intelligence_public/architecture.html)

[![Dashboard de Meeting Intelligence con el resumen de una reunión ficticia, la lista de proyectos y el botón para generar un acta](assets/meeting-intelligence.jpg)](https://mcolantorres-max.github.io/meeting_intelligence_public/?meeting=demo-1)

*La demo usa reuniones ficticias. El grabador de prueba conserva las pistas en la pestaña.*

### Decisiones técnicas

- **Captura y orquestación.** El grabador separa el audio del sistema y el micrófono. Cloud Storage y Eventarc activan un flujo de Workflows que ejecuta el procesamiento en Cloud Run Jobs.
- **Análisis con evidencia.** Speech-to-Text transcribe las pistas y Gemini extrae resultados estructurados. En el dashboard puedes consultar el fragmento que sustenta un acuerdo.
- **Datos y entrega.** BigQuery sirve el historial de reuniones por proyecto. El repositorio incluye pruebas automatizadas y una guía de despliegue reproducible en Google Cloud.
