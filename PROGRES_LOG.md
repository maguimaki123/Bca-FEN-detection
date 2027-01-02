# BITACORA

## Avance 1: Alcance del Proyecto y Configuración del Entorno
- **Enfoque de investigación:** Se definió el proyecto como una iniciativa de investigación aplicada (no comercial) orientada al mapeo de inundaciones en Barranca, Perú, provocadas por el Fenómeno El Niño Costero.
- **Cuenta de GitHub:** (`github.com/maguimaki123`).
- **Herramientas locales:** Se instaló y preparó Visual Studio Code (VS Code) como entorno local de desarrollo.

## Avance 2: Creación del Repositorio y Clonación Local
- **Repositorio creado:** Se creó el repositorio público `Bca-FEN-detection` con un `README.md` inicial y licencia MIT.
- **Conexión con Git:** Se clonó el repositorio localmente en VS Code y se verificó la conexión con la rama `main`.

## Avance 3: Documentación nivel CSC (`README.md`)
- **Primer borrador y tono académico:** Se estructuró el planteamiento del problema, objetivos de investigación y metodología primero en español, y luego se pulió y tradujo a inglés académico.
- **Formato profesional:** Se añadieron *badges* (etiquetas) de estado y tecnología (`Status`, `Python 3.x`, `PyTorch`, `Sentinel-2`, `MIT License`), una tabla de metodología y evaluación (línea base NDWI, segmentación U-Net, métricas IoU/Dice/F1-Score) y una hoja de ruta de 4 fases.
- **Primer Commit y Push:** Se publicó el `README.md` actualizado en GitHub desde el panel de control de código fuente (*Source Control*) de VS Code.

## Avance 4: Arquitectura del Proyecto y Exploración en Copernicus (AOI)
- **Estructura de carpetas:** Se crearon las carpetas `data/`, `notebooks/`, `src/` y `app/` usando archivos `.gitkeep` para que Git rastree los directorios vacíos.
- **Higiene del repositorio:** Se agregó el archivo `.gitignore` (`data/*` y `!data/.gitkeep`) para evitar subir imágenes satelitales pesadas a GitHub.
- **Configuración de Copernicus:** Se completó el registro en Copernicus Data Space Ecosystem y se inició la exploración de imágenes **Sentinel-2 L2A** sobre Barranca.
- **Aporte geográfico local:** Se identificó la cuenca del río **Fortaleza** (Paramonga) junto con las cuencas de **Pativilca** y **Supe**.
- **Mosaico (*Tile*) identificado:** Se ubicó el tile **`T18LTN`**, que cubre las tres cuencas de la provincia.
- **Candidatas pre-evento (temporada seca):** Se encontraron las fechas `2025-10-21` y `2025-09-16` en el tile `T18LTN`.
- **Estrategia de cómputo:** Se eligió **Google Colab** para programar en Python y aprovechar su GPU gratuita cuando toque entrenar el modelo U-Net.

## Próximos pasos (Hacia el Avance 5)
- [ ] Confirmar las fechas definitivas pre-evento (temporada seca) y post-evento (lluvias intensas/crecida) sobre el tile `T18LTN`.
- [ ] Actualizar el `README.md` para incluir explícitamente la cuenca del río **Fortaleza**.
- [ ] Crear el cuaderno `01_sentinel2_exploration.ipynb` en Google Colab y escribir el primer código en Python.