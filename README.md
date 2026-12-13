# Generador de imágenes en Google Colab

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/IsraGer15/ia-studio-colab-public/blob/main/ia_studio_colab.ipynb)

Este repositorio contiene [`ia_studio_colab.ipynb`](./ia_studio_colab.ipynb), un cuaderno de Google Colab pensado para generar ilustraciones anime, retratos y pruebas visuales en una GPU L4 o A100 con interfaz web en Gradio.

Por defecto carga `pluseen/wai-illustrious-v170-diffusers` (basado en SDXL) directo en CUDA, sin `safety_checker` que devuelva pantallas negras por falsos positivos. También permite cambiar en caliente a SDXL Base 1.0, FLUX.1 o cualquier otro repositorio en formato `diffusers` desde la misma interfaz.

## Qué hace el cuaderno

- Genera imágenes desde texto (`txt2img`) o a partir de una imagen base (`img2img`) compartiendo el mismo modelo en VRAM.
- Carga archivos LoRA (`.safetensors`) desde Google Drive (`MyDrive/IA_Studio/loras`, y también detecta `MyDrive/IA_Imagenes/loras` si ya tenías archivos ahí) o desde Hugging Face (`usuario/repo` o `usuario/repo:archivo.safetensors`).
- Guarda cada resultado en `MyDrive/IA_Studio/outputs_imagenes` como `.png` (con los metadatos en UTF-8 dentro de la imagen) junto a un archivo `.json` con el prompt, la seed, los pasos y el modelo usado.
- Reutiliza las carpetas existentes en Google Drive en vez de crear duplicados en cada sesión.
- Descarga el caché de modelos en el SSD temporal de Colab (`/content/hf_cache`) para evitar errores de lectura `SafetensorError` sobre Drive.

## Cómo usarlo

1. Abre [`ia_studio_colab.ipynb`](./ia_studio_colab.ipynb) en Google Colab con el botón de arriba o subiendo el archivo.
2. Ve a **Entorno de ejecución > Cambiar tipo de entorno de ejecución** y elige **GPU L4** (para SDXL y WAI-Illustrious va sobrada) o **A100** (recomendada si vas a probar FLUX.1).
3. Dale a **Entorno de ejecución > Ejecutar todas** y acepta el permiso de Google Drive cuando lo pida la Celda 1.
4. Espera un par de minutos a que termine la Celda 5 y abre el enlace `https://....gradio.live`.

Cada vez que inicies una sesión nueva (por ejemplo al día siguiente), vuelve a darle a **Ejecutar todas**. Si solo detuviste la Celda 5 dentro de la misma sesión, puedes volver a ejecutar únicamente esa celda.

## Modelos incluidos

| Modelo | Arquitectura | Token de Hugging Face | Notas |
| :--- | :--- | :---: | :--- |
| `pluseen/wai-illustrious-v170-diffusers` | SDXL (predeterminado) | No | ~6.8 GB, corre directo en GPU L4 |
| `stabilityai/stable-diffusion-xl-base-1.0` | SDXL | No | ~6.8 GB, compatible con LoRAs SDXL |
| `black-forest-labs/FLUX.1-schnell` | FLUX (4 pasos) | Sí | ~22 GB, mejor en A100 |
| `black-forest-labs/FLUX.1-dev` | FLUX (28 pasos) | Sí | ~22 GB, mejor en A100 |

Si quieres cargar otro modelo de Hugging Face que esté en formato `diffusers` (con `model_index.json`), elige **Personalizado** en la Celda 3 o en la pestaña **Modelo y VRAM** y pega el nombre `usuario/repositorio`.

## Seguridad y contraseñas

- **Proteger el enlace de Gradio (`GRADIO_AUTH`):** la URL `*.gradio.live` es pública mientras Colab esté encendido. Si quieres ponerle usuario y contraseña, agrega un secreto llamado `GRADIO_AUTH` en **Secretos de Colab** con el formato `usuario:clave` (o escríbelo en la Celda 5 sin guardar el cuaderno con tu clave). Si el formato está mal escrito, la celda se detiene en vez de abrir el enlace sin contraseña.
- **Token de Hugging Face (`HF_TOKEN`):** solo hace falta para FLUX.1 o repositorios privados. Guárdalo en **Secretos de Colab** con el nombre `HF_TOKEN` para no dejarlo escrito en el código.

## Apagar Colab al terminar

Google Colab solo consume unidades de cómputo mientras la GPU está encendida; no cobra por imagen generada. Cuando termines de trabajar, ve a **Entorno de ejecución > Desconectar y eliminar entorno de ejecución**. Al hacerlo se borra el caché temporal de descarga, pero tus imágenes y LoRAs siguen guardados en `MyDrive/IA_Studio`.

## Licencias

El código de este cuaderno se distribuye bajo la licencia [MIT](./LICENSE). Cada modelo que descargues desde Hugging Face mantiene su propia licencia y condiciones de uso (por ejemplo, CreativeML OpenRAIL++-M para SDXL Base, Apache 2.0 para FLUX.1-schnell y licencia no comercial para FLUX.1-dev). El uso del cuaderno también está sujeto a los Términos de Servicio de Google Colab.
