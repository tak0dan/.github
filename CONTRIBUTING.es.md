[English](CONTRIBUTING.md) | [Українська](CONTRIBUTING.uk.md) | [Español](CONTRIBUTING.es.md) | [Français](CONTRIBUTING.fr.md)

# Contribuir a Sunshine OS

Gracias por ayudar. Esto aplica a todos los repositorios de Sunshine OS (la distribución, el sitio, las herramientas, los paquetes y el arte). Un repositorio puede añadir reglas propias más estrictas.

## Principios

1. **Primero las pruebas.** Un cambio sin una prueba que falle antes y pase después no está terminado. Indica qué probaste y qué no.
2. **Compatibilidad.** Cada sol, modo de firmware, sistema de archivos y la actualización de una instalación existente. Los soles basados en Arch deben instalarse **sin conexión**: el instalador usa la red cuando existe y recurre a lo que hay en la imagen cuando no.
3. **Integración.** La distribución es un solo sistema: el instalador, la Starmap, el motor de actualización, el doctor, las instantáneas, los repositorios firmados, el sitio y la documentación deben seguir coherentes tras tu cambio.
4. **Sin valores inventados.** Colores, espaciados, tamaños y tiempos salen de fórmulas o de detección, no de constantes elegidas a ojo.
5. **Estado honesto.** Los documentos, el sitio y las descripciones de los soles dicen qué se probó. Sin probar significa sin probar.

## Flujo de trabajo

1. Haz un fork del repositorio y crea una rama desde `main` (`feature/...`, `fix/...`, `docs/...`).
2. Haz el cambio junto con sus pruebas.
3. Ejecuta la suite del repositorio (consulta su README, normalmente `python3 -m unittest discover -s test` o los scripts de `test/`) con un `HOME` temporal. Las pruebas nunca deben tocar el `/etc` real, discos reales, credenciales ni la cola del usuario.
4. Para cambios del sistema, ejecútalo en QEMU (un disco qcow2, nunca un dispositivo de bloques real) y anota lo que viste.
5. Abre un pull request con la plantilla. Rellena todas las secciones; escribe «n/a» con el motivo donde algo no aplique.
6. Mantén el PR pequeño y enfocado. Responde a los comentarios de revisión con commits, no con rebases de trabajo ya revisado, salvo que se pida.

## Requisitos por área

- **Paquetes:** compila desde el código fuente original del upstream; asume un nombre del upstream solo con el nombre real y una versión inferior (n-1); sin paquetes envoltorio; los metapaquetes (`sunshine-edition-*`, `sunshine-moon-*`) dependen solo de paquetes de Sunshine; cada paquete nuevo tiene **su propio repositorio**; dependencias como «esta versión o superior».
- **Orden de repositorios** en `pacman.conf`: core, extra, multilib, chaotic-aur, sunshine y luego los demás (los ausentes se omiten, el resto mantiene su orden).
- **Soles:** un sol nuevo o modificado actualiza su definición, el gancho del instalador, el paquete de arte, las herramientas (para bases no Arch, el repositorio `sunshine-tools-*` correspondiente), las pruebas y la documentación. Permanece en `available: false` hasta que pase una prueba de instalación.
- **Scripts:** pasan `bash -n` y el linter del repositorio; sin rutas de usuario fijas; detecta, no supongas.
- **Seguridad:** sin secretos, claves, tokens, contraseñas, nombres personales, correos ni fechas en commits, registros, capturas o datos de prueba. Las claves de firma y la publicación corresponden al mantenedor.
- **Arte y texto:** las imágenes siguen la SunshineOS Image License; conserva las licencias y avisos de terceros; mantén sincronizados inglés y ucraniano donde existan ambos.
- **Licencias:** el código es GPL-3.0-or-later; los servicios de red, AGPL-3.0-or-later. Al contribuir aceptas que tu trabajo se publique bajo la licencia del repositorio.

## Mensajes de commit

Consulta `COMMIT_MESSAGE_GUIDELINES.es.md`. Usa tu propia identidad (la dirección noreply de GitHub sirve) y sin firmas de herramientas ni asistentes.

## Revisión

Un mantenedor fusiona cuando: las pruebas pasan (CI donde exista y tu propia ejecución), la lista de verificación está completa, los puntos de compatibilidad e integración están respondidos y el cambio no debilita una garantía existente (instalación sin conexión, reversión, actualizaciones firmadas).

## Preguntas

Abre una GitHub Discussion o una incidencia en el repositorio correspondiente.
