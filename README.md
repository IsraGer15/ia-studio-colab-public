# 🎨 IA Studio Pro — Creación de Anime, Ilustración y Retrato Realista en Google Colab

[![MIT License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)
[![Google Colab Pro](https://img.shields.io/badge/Google_Colab_Pro-L4_24GB_%7C_A100-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/IsraGer15/ia-studio-colab-public/blob/main/ia_studio_colab.ipynb)
[![Mistral Nemo 12B](https://img.shields.io/badge/Chat_LLM-Mistral_Nemo_12B_4--bit-6366F1?style=for-the-badge)](https://huggingface.co/mistralai/Mistral-Nemo-Instruct-2407)
[![WAI-Illustrious SDXL](https://img.shields.io/badge/Im%C3%A1genes-WAI--Illustrious_SDXL-8B5CF6?style=for-the-badge)](https://huggingface.co/pluseen/wai-illustrious-v170-diffusers)
[![Gradio 5](https://img.shields.io/badge/Interfaz-Gradio_5-FF7C00?style=for-the-badge)](https://www.gradio.app/)

Suite unificada para **Google Colab Pro / Pro+** orientada a la **creación de anime, ilustración y retrato realista sin bloqueos por falsos positivos**. Combina un **Chat LLM con rol de Dibujante Profesional** (`Mistral Nemo 12B` en 4-bit NF4) junto con el motor visual **`pluseen/wai-illustrious-v170-diffusers`** (SDXL) bajo una interfaz web moderna en **Gradio 5**, con gestión inteligente de VRAM y persistencia automática en **Google Drive**.

---

## ✨ Flujo Principal: De Idea en Español a Ilustración o Retrato

El cuaderno [`ia_studio_colab.ipynb`](./ia_studio_colab.ipynb) está diseñado para que no tengas que redactar prompts técnicos complejos manualmente:

1. **💬 Chat con rol de Dibujante Profesional (`Mistral Nemo 12B`)**  
   Describe tu escena en español (por ejemplo, una pose de acción anime o un retrato realista con luz natural). El asistente aplica un **System Prompt especializado de 8 capas técnicas** para personas, estilo anime y vida real:
   - **1. Estructura corporal, proporciones y mecánica articular** (proporciones cabeza-cuerpo, eje esquelético y centro de gravedad).
   - **2. Cabeza, rostro y cuello** (inclinación craneal y alineación de mirada).
   - **3. Manos y dedos** (orientación de palma, posición de los 5 dedos y agarre real).
   - **4. Lógica de la ropa y construcción textil** (orden de capas, cierres y caída natural de pliegues).
   - **5. Lógica física de objetos e interacción** (escala, contacto y fondo limpio).
   - **6. Estilo técnico, trazo y control de bordes** (lineart/cel-shading para anime o textura natural de piel para retrato realista).
   - **7. Composición, cámara, iluminación y color** (lente, profundidad de campo, luz principal, *rim light* y paleta).
   - **8. Modo fotograma por fotograma** (cuando describes movimiento o secuencias).
2. **📤 Conexión directa con 1 clic**  
   Pulsa el botón **`"📤 Enviar último Prompt a Texto a Imagen"`** en la pestaña de chat para transferir automáticamente el `Positive Prompt` y el `Negative Prompt` generados a la pestaña de generación visual.
3. **🎨 Render sin falsos positivos (`pluseen/wai-illustrious-v170-diffusers`)**  
   Genera en modo **Texto a Imagen (`txt2img`)** o **Imagen a Imagen (`img2img`)** sin `safety_checker` bloqueador por falsos positivos en anatomía artística, con soporte para **LoRAs** desde Google Drive o Hugging Face y guardado automático de cada `.png` junto a sus metadatos `.json`.

---

## 🚦 Inicio Rápido en 3 Pasos

1. **Selecciona la GPU en Google Colab:**  
   Abre [`ia_studio_colab.ipynb`](./ia_studio_colab.ipynb) en [Google Colab](https://colab.research.google.com/), ve a **Entorno de ejecución → Cambiar tipo de entorno de ejecución** y elige **GPU L4 (24 GB)** *(recomendada para ejecutar `Mistral Nemo 12B` + `wai-illustrious` de forma simultánea)* o **A100**.
2. **Ejecuta todas las celdas:**  
   Haz clic en **Entorno de ejecución → Ejecutar todas** y concede permiso cuando la **Celda 1** solicite conectar tu Google Drive *(se creará o reutilizará sin duplicados `MyDrive/IA_Studio` con las carpetas `outputs_imagenes`, `loras` y `chats_guardados`)*.
3. **Abre la interfaz web:**  
   Espera de 2 a 4 minutos a que finalice la **Celda 6** y entra al enlace `https://....gradio.live` impreso en pantalla.

> 💡 **Consejo:** En el chat dispones de los botones rápidos **`"✨ Ejemplo Anime / Ilustración"`** y **`"📸 Ejemplo Persona Real"`**, además de presets de System Prompt (*Programación*, *Escritura Creativa*, *Auditoría Defensiva* y *Asistente General*).

---

## 🛑 Cómo apagar Colab al terminar

- **Solo consumes unidades de cómputo / GPU mientras la sesión está encendida** (no existe límite por imagen generada ni por mensaje enviado).
- Al terminar tu sesión, ve siempre a **Entorno de ejecución → Desconectar y eliminar entorno de ejecución** para detener el gasto de GPU de inmediato.
- Tus **imágenes (`.png` + `.json`), LoRAs y chats exportados** quedan guardados de forma persistente en tu Google Drive (`MyDrive/IA_Studio`).

---

## 🔐 Seguridad y Privacidad

- **Acceso protegido al enlace público (`GRADIO_AUTH`):**  
  Gradio genera una URL temporal `*.gradio.live`. En la **Celda 6** (o desde **Secretos de Colab** bajo el nombre `GRADIO_AUTH`), puedes establecer `"usuario:clave"` para exigir usuario y contraseña antes de mostrar la interfaz web *(si el formato es inválido, el cuaderno detendrá el lanzamiento por seguridad en lugar de abrirlo sin clave)*.
- **Tokens seguros con Secretos de Colab (`HF_TOKEN`):**  
  Si utilizas modelos con acceso restringido en Hugging Face (`Llama 3.1` o `FLUX.1`), guarda tu token *Read* en **Secretos de Colab** bajo el nombre `HF_TOKEN`. El cuaderno lo lee en tiempo de ejecución desde `google.colab.userdata` sin escribir credenciales ni tokens dentro del código fuente.
- **Caché en SSD local sin exponer credenciales:**  
  Por defecto (`USAR_CACHE_EN_DRIVE = False`), los pesos de los modelos se descargan en el SSD efímero local de la máquina virtual (`/content/hf_cache`), evitando exponer archivos de caché o tokens en carpetas compartidas de Drive y previniendo errores de lectura FUSE (`SafetensorError: header too large`).

---

## 📊 Modelos Predeterminados y Opcionales

| Categoría | Modelo | Estado | Token HF | Precisión / VRAM aprox. |
| :--- | :--- | :---: | :---: | :--- |
| Chat Dibujante / Rol | `mistralai/Mistral-Nemo-Instruct-2407` | ✅ Predeterminado | No | 4-bit NF4 (~8.0 GB) / `bf16` |
| Chat General | `Qwen/Qwen2.5-14B-Instruct` | Opcional | No | 4-bit NF4 (~9.5 GB) / `bf16` |
| Programación | `Qwen/Qwen2.5-Coder-14B-Instruct` | Opcional | No | 4-bit NF4 (~9.5 GB) / `bf16` |
| Chat Rápido y Ligero | `Qwen/Qwen2.5-7B-Instruct` | Opcional | No | 4-bit NF4 (~5.5 GB) / `bf16` |
| Conversación | `meta-llama/Llama-3.1-8B-Instruct` | Opcional | Sí | 4-bit NF4 (~6.0 GB) / `bf16` |
| Anime / Ilustración (SDXL) | `pluseen/wai-illustrious-v170-diffusers` | ✅ Predeterminado | No | `fp16` (~6.8 GB) |
| SDXL Base | `stabilityai/stable-diffusion-xl-base-1.0` | Opcional | No | `fp16` (~6.8 GB) |
| Imagen Rápida (4 pasos) | `black-forest-labs/FLUX.1-schnell` | Opcional | Sí | `bf16` (~22 GB, A100 recomendada / L4 con offload) |
| Imagen Máxima Calidad | `black-forest-labs/FLUX.1-dev` | Opcional | Sí | `bf16` (~22 GB, A100 recomendada / L4 con offload) |

> **Auto-gestión de VRAM:** En GPUs de 24 GB (como **NVIDIA L4**), el gestor mantiene cargados simultáneamente el **Chat en 4-bit** y **SDXL (`wai-illustrious` o `SDXL Base`)**. Si cambias a **FLUX.1** o a un LLM en precisión completa (`bf16`/`fp16`), libera memoria automáticamente para evitar errores `OutOfMemory`.

---

## 📜 Licencias y Uso Responsable

- **Código del cuaderno:** Distribuido bajo la licencia **[MIT](./LICENSE)** (`Copyright (c) 2026 IsraGerX`).
- **Modelos de terceros:** Cada modelo descargado desde Hugging Face conserva su **licencia original** establecida por sus respectivos autores, la cual debes revisar y aceptar antes de usarlos:
  - `Mistral Nemo 12B`, `Qwen 2.5 7B` y `FLUX.1-schnell`: **Apache 2.0** *(verifica las variantes `Qwen 2.5 14B` / `Coder` y el repositorio `pluseen/wai-illustrious-v170-diffusers` en Hugging Face para sus términos específicos)*.
  - `Stable Diffusion XL Base 1.0`: **CreativeML Open RAIL++-M**.
  - `Llama 3.1 8B Instruct`: **Llama 3.1 Community License**.
  - `FLUX.1-dev`: **FLUX.1 [dev] Non-Commercial License**.
- **Uso responsable y Google Colab:** Este proyecto está destinado a la creación artística, ilustración, retrato y experimentación creativa legítima. Todo usuario es responsable de respetar la legislación vigente, los derechos de terceros, las licencias individuales de cada modelo y los **Términos de Servicio de Google Colab**.
