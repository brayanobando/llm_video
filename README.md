# 🧠 llm_video — Un LLM desde cero sobre la historia de la IA

Modelo de lenguaje tipo GPT de **12,5 millones de parámetros**, creado y entrenado **desde cero** en español con
artículos de Wikipedia sobre la historia de la inteligencia artificial. Incluye el modelo base, un **asistente
afinado con preguntas y respuestas (SFT)** y un **chat en el navegador** hecho con Streamlit.

Todo el proceso (datos, tokenizer, Transformer, entrenamiento, evaluación, afinado y chat) está en este repositorio,
y los modelos ya entrenados vienen incluidos: puedes **descargar, instalar y conversar** sin entrenar nada.

## 🎬 Videos del proyecto

[![Parte 1 en YouTube](https://img.shields.io/badge/YouTube-Parte%201-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/wbKedkeBdBo)
[![Parte 2 en YouTube](https://img.shields.io/badge/YouTube-Parte%202-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/KVmzaYk_X1w)

**«Creando un LLM desde cero — Universidad del Putumayo»**

| Parte | Enlace |
|---|---|
| ▶️ Parte 1 | <https://youtu.be/wbKedkeBdBo> |
| ▶️ Parte 2 | <https://youtu.be/KVmzaYk_X1w> |

En los videos se construye este LLM paso a paso, desde la carpeta vacía hasta el chat.

## 🤗 Modelo en Hugging Face

El asistente y el modelo base también están publicados en **<https://huggingface.co/brayan270/LLMHISTORIADELAIA>**,
con un chat de terminal (`chat.py`) para probarlos sin clonar este repositorio.

---

## Contenido

1. [Qué incluye](#-qué-incluye)
2. [Requisitos](#-requisitos)
3. [Cómo descargarlo](#-cómo-descargarlo)
4. [Cómo instalarlo](#-cómo-instalarlo)
5. [Cómo usar el chat](#-cómo-usar-el-chat)
6. [Otros usos desde la terminal](#-otros-usos-desde-la-terminal)
7. [Entrenar desde cero](#-entrenar-desde-cero)
8. [Resultados obtenidos](#-resultados-obtenidos)
9. [Arquitectura del modelo](#-arquitectura-del-modelo)
10. [Estructura del proyecto](#-estructura-del-proyecto)
11. [Qué no se incluye](#-qué-no-se-incluye)
12. [Problemas comunes](#-problemas-comunes)
13. [Créditos](#-créditos)

---

## 📦 Qué incluye

| Parte | Archivo o carpeta |
|---|---|
| Código de todo el proceso | `scripts/`, `src/`, `app.py` |
| 164 artículos de Wikipedia ya descargados | `data/raw/wikipedia/` |
| Corpus limpio, tokenizer y datos de entrenamiento | `data/clean/`, `data/tokenizer/`, `data/train/` |
| 2.070 pares de preguntas y respuestas | `data/sft/qa.jsonl` |
| **Modelo base** entrenado | `checkpoints/model.safetensors` |
| **Asistente** afinado (SFT) | `checkpoints/sft/best_sft.pt` |
| Métricas y curvas de entrenamiento | `checkpoints/metricas.json`, `checkpoints/curvas_entrenamiento.png` |

El repositorio pesa unos **150 MB**.

---

## 🧰 Requisitos

| | Para usar el chat | Para entrenar desde cero |
|---|---|---|
| Sistema operativo | Windows 10/11, Linux o macOS | Igual |
| Python | 3.10 o más reciente, de 64 bits | Igual |
| Tarjeta gráfica | No hace falta (funciona en CPU) | NVIDIA con CUDA recomendada (se usó una GTX 1650 Ti de 4 GB) |
| Memoria RAM | 8 GB | 8 GB o más |
| Espacio en disco | ~1,5 GB (PyTorch para CPU) | ~4 GB (PyTorch con CUDA ocupa unos 3 GB) |
| Internet | Solo para descargar e instalar | También para volver a descargar los artículos (opcional) |

### Programas que debes instalar

1. **Python**: descárgalo de <https://www.python.org/downloads/>. En Windows, durante la instalación
   **marca la casilla «Add python.exe to PATH»**. Compruébalo en una terminal nueva:
   ```powershell
   python --version
   ```
2. **Git** (opcional, para clonar): <https://git-scm.com/downloads>. Sin Git puedes bajar el ZIP.
   ```powershell
   git --version
   ```
3. **Controlador de NVIDIA** (solo si tienes tarjeta NVIDIA y quieres usarla): <https://www.nvidia.com/Download/index.aspx>.
   Compruébalo con:
   ```powershell
   nvidia-smi
   ```
4. **Un navegador** (Chrome, Edge o Firefox) para abrir el chat.

Las librerías de Python (PyTorch, tokenizers, Streamlit, etc.) se instalan en el paso de instalación.

---

## ⬇️ Cómo descargarlo

### Opción A: con Git

```powershell
git clone https://github.com/brayanobando/llm_video.git
cd llm_video
```

### Opción B: como ZIP (sin Git)

1. En esta página, pulsa el botón verde **Code → Download ZIP**.
2. Descomprime el archivo (queda una carpeta `llm_video-main`).
3. Abre esa carpeta, haz **clic derecho en un espacio vacío → «Abrir en Terminal»** (en Windows 11),
   o abre PowerShell y entra con `cd "ruta\de\la\carpeta\llm_video-main"`.

> Todos los comandos siguientes se ejecutan **dentro de la carpeta del proyecto**.

---

## ⚙️ Cómo instalarlo

### Windows (PowerShell)

```powershell
# 1. Crear el entorno virtual (una carpeta aislada con sus propias librerías)
python -m venv .venv

# 2. Activarlo (verás "(.venv)" al inicio de la línea)
& ".\.venv\Scripts\Activate.ps1"

# 3. Actualizar pip
python -m pip install --upgrade pip

# 4. Instalar PyTorch: elige UNA de las dos líneas
pip install torch --index-url https://download.pytorch.org/whl/cu126   # con tarjeta NVIDIA
pip install torch --index-url https://download.pytorch.org/whl/cpu     # solo CPU

# 5. Instalar el resto de librerías
pip install -r requirements.txt
```

> 💡 **Si el proyecto está dentro de OneDrive**, es mejor crear el entorno fuera de esa carpeta para que OneDrive
> no intente sincronizar miles de archivos:
> ```powershell
> python -m venv "$env:USERPROFILE\venvs\llm_video"
> & "$env:USERPROFILE\venvs\llm_video\Scripts\Activate.ps1"
> ```

### Linux / macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install torch                 # Linux: incluye CUDA. macOS: CPU / Apple Silicon
pip install -r requirements.txt
```

### Comprobar la instalación

```powershell
python -c "import torch; print('PyTorch', torch.__version__, '| GPU:', torch.cuda.is_available())"
```

- `GPU: True` → PyTorch ve tu tarjeta NVIDIA.
- `GPU: False` → se usará la CPU. El chat funciona igual; entrenar será mucho más lento.

> Cada vez que abras una terminal nueva, **activa el entorno** (paso 2) antes de usar el proyecto.

---

## 💬 Cómo usar el chat

Con el entorno activo y dentro de la carpeta del proyecto:

```powershell
streamlit run app.py
```

Se abre el navegador en **<http://localhost:8501>**. Si no se abre solo, copia esa dirección en el navegador.

- En la barra lateral eliges el modelo:
  - **Asistente afinado (SFT)**: responde preguntas.
  - **Modelo base**: solo continúa el texto que escribes.
- También puedes ajustar la creatividad (temperatura), el largo de la respuesta, el top-k, el control de repeticiones y
  la opción **«Corregir mayúsculas y tildes»**, que normaliza la pregunta antes de enviarla al modelo.
- Para cerrar el chat, vuelve a la terminal y pulsa **Ctrl + C**.

Preguntas de ejemplo:

```text
¿Qué es la prueba de Turing?
¿Qué es un perceptrón?
¿Qué es la atención en un Transformer?
¿Qué son las alucinaciones de la IA?
quien fue alan turing
```

> Es un modelo **muy pequeño** entrenado con poco texto: sirve para aprender cómo funciona un LLM por dentro, no como
> fuente de información. Puede inventar datos.

---

## 🖥️ Otros usos desde la terminal

```powershell
# Generar texto con el modelo base (continúa la frase)
python src\generate.py --ckpt checkpoints\model.safetensors --prompt "Alan Turing fue" --n 3

# Modo interactivo: escribir varias frases seguidas
python src\generate.py --ckpt checkpoints\model.safetensors --interactivo

# Medir pérdida, perplejidad y acierto en train / valid / test (reescribe checkpoints\metricas.json)
python src\eval.py --ckpt checkpoints\model.safetensors

# Probar qué tan bien responde el asistente cuando la pregunta se escribe de otra forma
python scripts\probar_robustez.py --ckpt checkpoints\sft\best_sft.pt
```

En Linux/macOS cambia `\` por `/` en las rutas.

---

## 🏋️ Entrenar desde cero

> ⚠️ Volver a entrenar **sobrescribe** los modelos de `checkpoints/`. Si quieres conservar los incluidos, copia esa
> carpeta antes de empezar.

Los datos ya vienen procesados, así que puedes empezar en cualquier paso. Para repetir todo el proceso:

| # | Paso | Comando | Tiempo aprox. (GTX 1650 Ti) |
|---|---|---|---|
| 1 | Descargar los 164 artículos de `configs/wikipedia_titulos.txt` | `python scripts\download_wikipedia.py --delay 2` | 5–10 min |
| 2 | Limpiar el texto y armar el corpus | `python scripts\prepare_data.py` | segundos |
| 3 | Entrenar el tokenizer BPE (16.000 piezas) | `python scripts\train_tokenizer.py` | segundos |
| 4 | Convertir el texto en bloques de números (train / valid / test) | `python scripts\make_sequences.py` | segundos |
| 5 | Revisar el modelo (cuenta parámetros y hace un paso de prueba, sin entrenar) | `python scripts\check_model.py` | segundos |
| 6 | **Preentrenar** el modelo | `python src\train.py --device cuda --config configs\llm_13m.yaml --amp fp16` | ~37 min |
| 7 | Evaluar y dibujar las curvas | `python src\eval.py --ckpt checkpoints\best.pt checkpoints\last.pt` | 1 min |
| 8 | Crear las preguntas y respuestas para el asistente | `python scripts\make_sft_data.py` | segundos |
| 9 | **Afinar** el asistente (SFT) | `python src\sft.py --base checkpoints\best.pt --data data\sft\qa.jsonl` | ~27 min |
| 10 | Medir la robustez del asistente | `python scripts\probar_robustez.py --ckpt checkpoints\sft\best_sft.pt` | 1–2 min |
| 11 | Abrir el chat | `streamlit run app.py` | — |

Notas:

- **Paso 1:** los artículos ya están en `data/raw/wikipedia/`, y el script salta los que existen. Usa `--force` para
  volver a bajarlos todos.
- **Paso 6 sin tarjeta NVIDIA:** usa `--device cpu` y quita `--amp fp16`. Funciona, pero tarda varias horas.
- **Paso 6, continuar un entrenamiento cortado:** añade `--resume checkpoints\last.pt`.
- **Poca memoria en la GPU** (`CUDA out of memory`): añade `--batch_size 8`.
- **Paso 9 sin `best.pt`:** puedes afinar desde los pesos incluidos con `--base checkpoints\model.safetensors`.
- El entrenamiento se detiene solo si la validación deja de mejorar durante 8 evaluaciones seguidas (*early stopping*).

---

## 📊 Resultados obtenidos

### Datos

| Etapa | Resultado |
|---|---|
| Corpus | 164 artículos de Wikipedia (2,73 MB) + 2 documentos propios = 166 documentos |
| Limpieza | 2.822.540 → 2.530.559 caracteres; 396.843 palabras; 7.021 párrafos |
| Tokenizer | BPE de 16.000 piezas; 1,31 tokens por palabra |
| Secuencias | 519.266 tokens en bloques de 256: 1.826 train, 101 valid, 101 test |

### Preentrenamiento

- Mejor validación: **pérdida 5,1513 (perplejidad 172,65)** en el paso 1350 (época 12).
- Se detuvo por *early stopping* en el paso 1750 (30,5 min) y luego se continuó hasta la época 20 (~6,3 min más).

| Conjunto (`best.pt`) | Pérdida | Perplejidad | Acierto top-1 | Acierto top-5 |
|---|---|---|---|---|
| Train | 3,7031 | 40,57 | 30,18 % | 53,92 % |
| Valid | 5,1513 | 172,65 | 19,55 % | 39,65 % |
| **Test** | **5,0781** | **160,47** | **19,83 %** | **39,73 %** |

![Curvas de entrenamiento](checkpoints/curvas_entrenamiento.png)

### Asistente (SFT)

- 2.070 pares de pregunta-respuesta: 500 de Wikipedia, 96 de la cronología, 119 escritos a mano y 1.355 variantes
  (paráfrasis y formas informales).
- 30 épocas (~117 pasos cada una): pérdida de validación de 2,2894 a **0,0081** (mejor en la época 28), en 26,6 min.

### Robustez: la misma pregunta escrita de 5 formas (12 preguntas)

| Forma de escribir | Sin normalizador | Con normalizador |
|---|---|---|
| Original | 12/12 | 12/12 |
| Sin signos | 12/12 | 12/12 |
| minúsculas sin tildes | 12/12 | 12/12 |
| MAYÚSCULAS | 2/12 | 12/12 |
| Con otras palabras | 10/12 | 10/12 |
| **Total** | **48/60 (80 %)** | **58/60 (97 %)** |

---

## 🏗️ Arquitectura del modelo

Transformer solo-decodificador (estilo GPT), definido en `configs/llm_13m.yaml` y `src/models/`:

| Parámetro | Valor |
|---|---|
| Parámetros totales | **12.518.400** |
| Vocabulario | 16.000 piezas (BPE) |
| Contexto | 256 tokens |
| Dimensión del modelo (`d_model`) | 320 |
| Cabezas de atención | 5 (64 dimensiones cada una) |
| Bloques Transformer | 6 |
| MLP oculto | 1.280 neuronas |
| Posiciones | sinusoidales |
| Normalización | Pre-norm (LayerNorm antes de cada subcapa) |
| Pesos compartidos | Embedding y capa de salida (*tied weights*) |
| Dropout | 0,1 |
| Optimizador | AdamW, lr 6e-4 → 6e-5 (coseno), 100 pasos de calentamiento |
| Precisión | fp16 mixta (AMP) en GPU |

También se incluye `configs/llm_77m.yaml`, una variante más grande para quien tenga una GPU con más memoria.

---

## 🗂️ Estructura del proyecto

```text
llm_video/
├── app.py                     # Chat en el navegador (Streamlit)
├── requirements.txt           # Librerías de Python
├── .streamlit/config.toml     # Colores y tipografía del chat
├── configs/
│   ├── llm_13m.yaml           # Tamaño del modelo y ajustes de entrenamiento
│   ├── llm_77m.yaml           # Variante más grande
│   └── wikipedia_titulos.txt  # Los 164 artículos que se descargan
├── scripts/
│   ├── download_wikipedia.py  # 1. Descargar artículos
│   ├── prepare_data.py        # 2. Limpiar el texto
│   ├── train_tokenizer.py     # 3. Crear el vocabulario
│   ├── make_sequences.py      # 4. Texto → números
│   ├── check_model.py         # 5. Revisar el modelo
│   ├── make_sft_data.py       # 8. Preguntas y respuestas
│   └── probar_robustez.py     # 10. Prueba de robustez
├── src/
│   ├── models/
│   │   ├── attention.py       # Atención causal multi-cabeza
│   │   └── transformer.py     # Bloques Transformer y MiniGPT
│   ├── train.py               # 6. Preentrenamiento
│   ├── eval.py                # 7. Métricas y curvas
│   ├── generate.py            # Generar texto
│   ├── sft.py                 # 9. Afinado supervisado
│   └── normalizar.py          # Corrige mayúsculas, tildes y signos de la pregunta
├── data/
│   ├── raw/                   # Artículos y documentos originales
│   ├── clean/                 # Corpus limpio y estadísticas
│   ├── tokenizer/             # tokenizer.json, vocab.json, merges.txt
│   ├── train/                 # train.npy, valid.npy, test.npy
│   └── sft/                   # qa.jsonl y qa_manual.jsonl
└── checkpoints/
    ├── model.safetensors      # Modelo base (pesos)
    ├── config.json            # Configuración del modelo base
    ├── historial.csv          # Pérdida en cada evaluación
    ├── metricas.json          # Métricas finales
    ├── curvas_entrenamiento.png
    └── sft/
        ├── best_sft.pt        # Asistente afinado (lo usa el chat)
        ├── model.safetensors  # Los mismos pesos del asistente
        ├── config.json
        └── sft_historial.csv
```

---

## 🚫 Qué no se incluye

GitHub no acepta archivos de más de 100 MB, así que **`checkpoints/best.pt` y `checkpoints/last.pt`** (150 MB cada uno)
no están en el repositorio. Guardan los pesos **y** el estado del optimizador, que solo se necesita para continuar un
entrenamiento.

- **Los pesos del mejor modelo sí están**, en `checkpoints/model.safetensors`. El chat lo usa automáticamente cuando
  no encuentra `best.pt`, y todos los scripts de uso aceptan `--ckpt checkpoints\model.safetensors`.
- Para tener `best.pt` y `last.pt` (por ejemplo, para usar `--resume`), vuelve a ejecutar el paso 6.
- El entorno virtual (`.venv/`) tampoco se sube: cada persona lo crea al instalar.

---

## 🛠️ Problemas comunes

| Problema | Solución |
|---|---|
| `la ejecución de scripts está deshabilitada en este sistema` al activar el entorno | Ejecuta una vez `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, responde `S` y vuelve a activar. |
| El comando de activación da error y la ruta tiene espacios (por ejemplo `HP PAVILION`) | Pon la ruta entre comillas y antepón `&`: `& "$env:USERPROFILE\venvs\llm_video\Scripts\Activate.ps1"` |
| `python` no se reconoce | Reinstala Python marcando **«Add python.exe to PATH»**, o usa `py` en lugar de `python`. |
| `ModuleNotFoundError: No module named 'torch'` (u otra librería) | El entorno no está activo o falta instalar. Actívalo y repite los pasos 4 y 5 de la instalación. |
| `streamlit` no se reconoce | Activa el entorno, o usa `python -m streamlit run app.py`. |
| `torch.cuda.is_available()` da `False` aunque tienes NVIDIA | Instalaste la versión para CPU. Ejecuta `pip uninstall torch` y vuelve a instalar con la línea `cu126`. Actualiza el controlador si sigue igual. |
| `CUDA out of memory` al entrenar | Añade `--batch_size 8` y cierra otros programas que usen la GPU. |
| En el chat aparece `NotFoundError: ... removeChild` o la respuesta sale al segundo intento | Es el **traductor de Chrome** modificando la página. El chat ya se marca como español, pero si Chrome ofrece traducir, elige **«Mostrar original»** y **«No traducir nunca este sitio»**. |
| `Port 8501 is already in use` | Ya hay un chat abierto. Ciérralo con Ctrl + C o usa otro puerto: `streamlit run app.py --server.port 8502`. |
| `HTTP 429` al descargar de Wikipedia | Wikipedia limitó las peticiones. Espera un minuto y repite con `--delay 3`; los artículos ya bajados se saltan. |

---

## 🙌 Créditos

- **Textos:** artículos de [Wikipedia en español](https://es.wikipedia.org/), disponibles bajo la licencia
  [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.es). El corpus de `data/` es una obra derivada y
  se comparte bajo la misma licencia.
- **Herramientas:** [PyTorch](https://pytorch.org/), [Hugging Face Tokenizers](https://github.com/huggingface/tokenizers),
  [safetensors](https://github.com/huggingface/safetensors), [Streamlit](https://streamlit.io/), NumPy y Matplotlib.
- **Videos:** parte 1 <https://youtu.be/wbKedkeBdBo> · parte 2 <https://youtu.be/KVmzaYk_X1w>

Proyecto académico de Inteligencia Artificial, Ingeniería de Sistemas, por **Brayan Obando** ([brayanobando](https://github.com/brayanobando)).
