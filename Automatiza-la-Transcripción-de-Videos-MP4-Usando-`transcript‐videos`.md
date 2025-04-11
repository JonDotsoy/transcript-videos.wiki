La transcripción automática de videos es una tarea cada vez más requerida, especialmente en entornos educativos, de documentación o análisis audiovisual. En este artículo presentaremos una forma eficiente y sencilla de transcribir múltiples archivos de video en formato `.mp4` utilizando la herramienta [transcript-videos](https://github.com/JonDotsoy/transcript-videos), integrándola con un script automatizado que recorre múltiples directorios.

## 🧰 Requisitos previos

Antes de comenzar, asegúrese de tener los siguientes elementos instalados en su entorno local:

- [Git](https://git-scm.com/)
- [ffmpeg](https://ffmpeg.org/) (instalable vía Homebrew con `brew install ffmpeg`)
- [Make](https://www.gnu.org/software/make/)
- [Python](https://www.python.org/)
- Clonado del repositorio [`transcript-videos`](https://github.com/JonDotsoy/transcript-videos)

```bash
git clone https://github.com/JonDotsoy/transcript-videos.git
```

## 📂 Estructura del entorno de trabajo

La siguiente estructura de carpetas será creada automáticamente por el script:

```
./audios/         # Contendrá los audios extraídos de los videos .mp4
./transcripts/    # Contendrá las transcripciones generadas
./reports/        # Reportes de ejecución por fecha y hora
```

## 🖥️ El Script Automatizado

A continuación se presenta un script `bash` que permite recorrer múltiples directorios con archivos `.mp4`, extraer el audio de cada uno, y generar sus respectivas transcripciones utilizando la herramienta `transcript-videos`.

```bash
#!/bin/sh

set -e

dirs=(
    "/ruta/a/videos1"
    "/ruta/a/videos2"
)

files=()
for dir in "${dirs[@]}"; do
    if [ -d "$dir" ]; then
        for file in "$dir"/*; do
            if [ -f "$file" ]; then
                files+=("$file")
            fi
        done
    fi
done

transcriptsFolder="./transcripts"
audiosFolder="./audios"
reports="./reports"
NOW=$(date +"%Y-%m-%d %T")
execution_report="${reports}/execution_report_${NOW%.*}.txt"

mkdir -p "$transcriptsFolder"
mkdir -p "$audiosFolder"
mkdir -p "$reports"

echo "Execution started at: $NOW" > "$execution_report"
echo "" >> "$execution_report"

for file in "${files[@]}"; do
    filename=$(basename "$file")
    MP4_FILE="${file}"
    AUDIO_FILE="${audiosFolder}/${filename%.*}.wav"
    TRANSCRIPT_FILE="${transcriptsFolder}/${filename%.*}.txt"

    if [ -f "$TRANSCRIPT_FILE" ]; then
        echo "Transcript already exists for $filename. Skipping..."
        continue
    fi

    echo "Processing file: $MP4_FILE"
    echo "Audio file: $AUDIO_FILE"
    echo "Transcript file: $TRANSCRIPT_FILE"

    sh -c "cd ./transcript &&  make transcript-mp4 MP4_FILE=\"${MP4_FILE}\" AUDIO_FILE=\"${AUDIO_FILE}\" TRANSCRIPT_FILE=\"${TRANSCRIPT_FILE}\""

    echo "Generate transcript for '$filename'" >> "$execution_report"
    echo "Audio file: $AUDIO_FILE" >> "$execution_report"
    echo "Transcript file: $TRANSCRIPT_FILE" >> "$execution_report"
    echo "" >> "$execution_report"
done
```

## ✅ Cómo usar el script

### 1. Define los directorios

Modifique la siguiente sección del script para incluir los directorios donde se encuentran sus archivos `.mp4`:

```bash
dirs=(
    "/ruta/a/videos1"
    "/ruta/a/videos2"
)
```

Puede añadir tantos directorios como desee.

### 2. Ejecuta el script

Coloque el script en la raíz del proyecto, asegúrese de tener permisos de ejecución y luego ejecútelo:

```bash
chmod +x transcribir.sh
./transcribir.sh
```

El script recorrerá cada directorio, detectará los archivos `.mp4`, y para cada uno:

1. Extraerá el audio en formato `.wav` usando `ffmpeg`.
2. Generará una transcripción en texto plano mediante `make transcript-mp4`.
3. Guardará un informe detallado de la ejecución con la fecha y hora exacta.

## 📌 Ventajas de este enfoque

- **Automatización total**: Ideal para lotes grandes de archivos.
- **Trazabilidad**: Cada ejecución queda registrada en un archivo de reporte.
- **Evita duplicados**: Si una transcripción ya existe, el archivo será ignorado.
- **Modularidad**: Puede adaptarse fácilmente a nuevos directorios o formatos de audio.

## 📝 Conclusión

Este flujo de trabajo es una solución poderosa para quienes necesitan convertir de manera rápida y organizada videos a texto. Combinando la herramienta `transcript-videos` con un script shell, se logra una automatización efectiva, escalable y clara.

Esta metodología es ideal para investigadores, documentalistas, creadores de contenido y desarrolladores que buscan una solución reproducible para procesar archivos de video localmente.

## ⚠️ Limitaciones y Consideraciones

Aunque esta solución es robusta y práctica, es importante considerar algunas limitaciones técnicas antes de adoptarla en producción:

- **Compatibilidad limitada**: Actualmente solo procesa archivos de video en formato `.mp4`. Archivos en otros formatos deben ser convertidos previamente.
- **Dependencias múltiples**: Requiere instalar herramientas como `ffmpeg`, `make`, `Python` y clonar el proyecto `transcript-videos`, lo que puede resultar tedioso en entornos no controlados.
- **Uso de GPU**: La velocidad y eficiencia de la transcripción dependen significativamente de la capacidad de procesamiento, especialmente si se utiliza `Whisper` en modo GPU.
- **Limitaciones del modelo Whisper**:
  - No infiere contenido visual del video, solo procesa el audio.
  - No identifica a los hablantes, solo transcribe el texto continuo que se detecta.
  - La calidad de la transcripción depende del modelo Whisper utilizado (tiny, base, medium, large, etc).

## ⭐ Ventajas destacadas

A pesar de las limitaciones, esta solución ofrece características superiores:

- **Ideal para videos largos**: Probado exitosamente en videos de hasta 1 hora y 30 minutos.
- **Multilinguaje**: Capaz de detectar y transcribir múltiples idiomas dentro de un mismo video (por ejemplo, español e inglés).
- **Alta tolerancia al ruido**: Ha demostrado un desempeño destacado en ambientes con interferencia sonora, gracias a la arquitectura de Whisper.
- **Mayor precisión**: Supera la calidad de herramientas tradicionales de dictado por voz (`speech-to-text`), como las ofrecidas por navegadores web o plataformas como Google Meet.
