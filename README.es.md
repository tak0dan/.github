[English](README.md) · [Українська](README.uk.md) · [Español](README.es.md) · [Français](README.fr.md)

# Archivos de la comunidad

Plantilla predeterminada de pull request, guía de contribución, pautas para los mensajes de commit y plantillas de issues para cada repositorio de Sunshine OS que no tenga las suyas. GitHub las aplica automáticamente a los repositorios de esta cuenta.

| Archivo | Qué es |
| --- | --- |
| `.github/PULL_REQUEST_TEMPLATE.md` | la plantilla de pull request: descripción, tipo de cambio, pruebas (obligatorias), compatibilidad, integración, empaquetado, estado honesto |
| `.github/ISSUE_TEMPLATE/bug.yml`, `feature.yml` | formularios de issues |
| `CONTRIBUTING.md` | la política de pull requests: primero las pruebas, compatibilidad (cada Sun, modo de firmware, sistema de archivos, actualizaciones; las Suns basadas en Arch se instalan sin conexión), integración, sin valores inventados, estado honesto; requisitos por área; revisión |
| `COMMIT_MESSAGE_GUIDELINES.md` | cómo escribir un mensaje de commit; tu propia identidad, sin firmas de herramientas ni asistentes |

Una persona mantenedora fusiona cuando las pruebas pasan, la lista está completa y el cambio no debilita una garantía existente (instalación sin conexión, reversión, actualizaciones firmadas). Un repositorio puede añadir reglas propias más estrictas.

Traducciones (English, Українська, Español, Français): `CONTRIBUTING` y `COMMIT_MESSAGE_GUIDELINES` tienen versiones `.uk.md`, `.es.md` y `.fr.md`; la plantilla de pull request y los formularios de issues son multilingües en un solo archivo. Los términos de producto Sun y Moon se quedan en inglés en todos los idiomas.
