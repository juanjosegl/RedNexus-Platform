# Recorrido del sistema en video (29/11/2026)

**Video (2:17, con subtítulos):** [ver en Google Drive](https://drive.google.com/file/d/1x8Xvd2Ns4LulYrJe2G-TBpsos-SnN8IM/view?usp=drivesdk) · [descargar el MP4 del repositorio](RedNexus-recorrido.mp4)

Se grabó con la demo local, usando las imágenes firmadas de `main` y la IA real. Los modelos corrían en un nodo de IA con GPU: Ollama (`qwen2.5:3b` y `paraphrase-multilingual`) y Open WebUI con el asistente RAG, en el PC de un integrante (NVIDIA RTX 4050). La app corría en el Mac del líder y llegaba al nodo por una red privada (Tailscale). Las notas de voz se transcribieron con whisper.cpp.

Todos los usuarios son sintéticos (`*.demo@rednexus.dev`). La usuaria nueva, "Sara Muñoz", se crea en el mismo video. La nota de voz es una voz sintética de macOS que la página recibe como si fuera el micrófono; la grabación en el navegador, la subida y la transcripción son las reales.

## Qué muestra

| Momento | Captura | Qué se ve |
| --- | --- | --- |
| Portada | `01-portada-login.png` | Inicio de sesión |
| Registro | `02-registro.png` | Registro con la autorización de tratamiento de datos (Ley 1581) |
| Inicio | `03-inicio.png` | Estadísticas públicas de la red y cómo funciona |
| Solicitud por texto | `04-nueva-solicitud-texto.png`, `05-solicitud-pendiente.png` | La estudiante escribe su duda; queda pendiente mientras la IA trabaja |
| Emparejamiento | `06-solicitud-candidatos.png` | Área, temas y nivel; 3 compañeros con afinidad y la explicación del LLM |
| Nota de voz | `07-nota-de-voz-grabando.png` a `09-nota-de-voz-transcribiendo.png` | Grabación en el navegador, escucha previa y transcripción en curso |
| Voz transcrita | `10-nota-de-voz-candidatos.png` | Texto transcrito por Whisper («consultas con JOIN en SQL»), clasificación y candidatos |
| Ayudar | `11-ayudar-por-responder.png`, `12-ayudar-confirmar.png`, `13-ayudar-aceptada.png` | El compañero propuesto confirma y ve el correo de la estudiante |
| Calificación | `14-solicitud-aceptada.png`, `15-solicitud-calificada.png` | La estudiante ve el contacto del ayudante y lo califica con 5 estrellas |
| Asistente | `16-asistente-respuestas.png` | Asistente de soporte con RAG: responde y cita las fuentes de la base de conocimiento |
| PQRS | `17-pqrs-radicada.png` | Sugerencia radicada con su número (`PQRS-…`) |
| Perfil | `18-perfil.png` | Perfil con descargar y eliminar mis datos |
| Tema oscuro | `19-inicio-tema-oscuro.png` | El mismo inicio en tema oscuro |
| API | `20-swagger.png` | Swagger (OpenAPI) de la API |
| Celular | `21-celular-inicio.png`, `22-celular-ayuda.png` | Vista en un celular de 390 px |

## Capturas

| | |
| --- | --- |
| ![Inicio](03-inicio.png) | ![Candidatos de la IA](06-solicitud-candidatos.png) |
| ![Nota de voz transcrita](10-nota-de-voz-candidatos.png) | ![El compañero acepta](13-ayudar-aceptada.png) |
| ![Calificación](15-solicitud-calificada.png) | ![Asistente RAG](16-asistente-respuestas.png) |
| ![PQRS](17-pqrs-radicada.png) | ![Tema oscuro](19-inicio-tema-oscuro.png) |
