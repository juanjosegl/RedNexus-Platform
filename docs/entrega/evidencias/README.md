# Evidencias de la entrega (24/11/2026)

**Recorrido en video del 29/11/2026** (2:17, con subtítulos, y 22 capturas): [recorrido/](recorrido) · [video en Google Drive](https://drive.google.com/file/d/1x8Xvd2Ns4LulYrJe2G-TBpsos-SnN8IM/view?usp=drivesdk)

Capturas y salidas tomadas con la demo local (imágenes de `main`, IA real) y de las páginas públicas de GitHub. Los usuarios son sintéticos (`*.demo@rednexus.dev`).

| Archivo | Qué muestra |
| --- | --- |
| `app-01-login.png`, `app-02-registro.png` | Inicio de sesión y registro con la autorización de datos (Ley 1581) |
| `app-03-inicio.png` | Inicio con las estadísticas públicas |
| `app-04-nueva-solicitud.png` | Formulario de solicitud por texto o nota de voz |
| `app-05-solicitud-texto.png` | Solicitud aceptada: clasificación, 3 candidatos con puntaje y explicación, contacto y calificación |
| `app-06-solicitud-voz.png` | Solicitud creada con nota de voz y transcrita con whisper.cpp |
| `app-07-bandeja-ayudar.png` | Bandeja del colaborador (Ayudar) |
| `app-08-mis-solicitudes.png` | Historial de solicitudes |
| `app-09-pqrs.png` | PQRS radicada |
| `app-10-perfil-mis-datos.png` | Perfil con descargar y eliminar mis datos |
| `app-11-movil-solicitud.png` | Vista en celular (390 px) |
| `app-12-asistente-ayuda.png` | Asistente de soporte con RAG y sus fuentes |
| `gh-01-imagen-backend.png` | Workflow *Imagen* (buildx, Trivy, SBOM, Cosign) |
| `gh-02-gitops-kind.png` | Workflow *GitOps (kind)* en `main` |
| `gh-03-ci-backend.png`, `gh-04-ci-platform.png` | CI en `main` |
| `gh-05-tablero.png` | Tablero del proyecto en GitHub |
| `gh-06-prs-backend.png` | Pull requests fusionados del backend |
| `gh-07-paquetes-ghcr.png` | Paquete de la imagen en GHCR |
| `mlflow-01-experimentos.png`, `mlflow-02-modelo-registrado.png`, `mlflow-03-version-1.png` | Experimentos y Model Registry de MLflow |
| `seguridad/cosign-verify-*.txt` / `.json` | Salida de `cosign verify` de las dos imágenes |
| `seguridad/trivy-*-resumen.json`, `trivy-backend-altas.md`, `trivy-frontend.txt` | Escaneo de Trivy del 24/11/2026 |
