# 🦙 Guía de Usuario — Llama.cpp UI Desktop

**Versión:** 0.1.0  
**Stack:** Electron + React + TypeScript + Tailwind CSS  
**Propósito:** Interfaz gráfica multiplataforma para gestionar modelos GGUF y orquestar el servidor de llama.cpp.

---

## 📑 Tabla de Contenidos

1. [¿Qué es Llama.cpp UI Desktop?](#1-qué-es-llamacpp-ui-desktop)
2. [Requisitos del Sistema](#2-requisitos-del-sistema)
3. [Instalación de la Aplicación](#3-instalación-de-la-aplicación)
   - [Windows](#-windows)
   - [Linux](#-linux)
   - [Compilar desde el código fuente](#-compilar-desde-el-código-fuente)
4. [Primer Inicio](#4-primer-inicio)
5. [Navegación por la Interfaz](#5-navegación-por-la-interfaz)
   - [Barra lateral](#barra-lateral)
   - [Barra superior](#barra-superior)
6. [Sección: Modelos](#6-sección-modelos)
   - [Instalación de llama.cpp](#61-instalación-de-llamacpp)
   - [Explorar y descargar modelos GGUF](#62-explorar-y-descargar-modelos-gguf)
   - [Gestión de descargas](#63-gestión-de-descargas)
7. [Sección: Servidor](#7-sección-servidor)
   - [Configuración del servidor](#71-configuración-del-servidor)
   - [Parámetros de rendimiento](#72-parámetros-de-rendimiento)
   - [Parámetros de muestreo](#73-parámetros-de-muestreo)
   - [Argumentos extra y avanzados](#74-argumentos-extra-y-avanzados)
   - [Iniciar, detener y reiniciar](#75-iniciar-detener-y-reiniciar)
   - [Monitor de logs](#76-monitor-de-logs)
8. [Sección: Configuración](#8-sección-configuración)
   - [Temas](#81-temas)
   - [Idioma](#82-idioma)
   - [Ruta de descargas](#83-ruta-de-descargas)
   - [Espacio en disco](#84-espacio-en-disco)
9. [Ejemplos de Uso](#9-ejemplos-de-uso)
   - [Ejemplo 1: Descargar y ejecutar un modelo pequeño](#ejemplo-1-descargar-y-ejecutar-un-modelo-pequeño)
   - [Ejemplo 2: Servidor con configuración avanzada](#ejemplo-2-servidor-con-configuración-avanzada)
   - [Ejemplo 3: Ejecutar con varias GPUs](#ejemplo-3-ejecutar-con-varias-gpus)
10. [Solución de Problemas](#10-solución-de-problemas)
11. [Preguntas Frecuentes (FAQ)](#11-preguntas-frecuentes-faq)
12. [Atajos y Referencia Rápida](#12-atajos-y-referencia-rápida)

---

## 1. ¿Qué es Llama.cpp UI Desktop?

**Llama.cpp UI Desktop** es una aplicación de escritorio que te permite:

- 🔍 **Explorar y descargar modelos GGUF** desde Hugging Face sin salir de la app
- ⚙️ **Instalar automáticamente llama.cpp** con un solo clic
- 🚀 **Iniciar un servidor HTTP local** compatible con la API de OpenAI
- 🎛️ **Configurar todos los parámetros** del servidor (GPU, CPU, muestreo, etc.)
- 🎨 **Personalizar la interfaz** con temas oscuro, claro y Tokyo Night
- 🌐 **Usar en español o inglés**

Está inspirada en herramientas como **LM Studio**, pero es de código abierto y funciona completamente en local, sin necesidad de conexión a internet (excepto para descargar modelos).

### ¿Qué es un modelo GGUF?

GGUF (GPT-Generated Unified Format) es el formato estándar de modelos cuantizados para **llama.cpp**. La cuantización reduce el tamaño y los requisitos de memoria del modelo a cambio de una pequeña pérdida de precisión. Los niveles de cuantización más comunes son:

| Nivel   | Calidad | Tamaño (aprox.)  | RAM recomendada |
|---------|---------|-------------------|-----------------|
| **Q8**  | Excelente | ~1 GB por cada 1B parámetros | Alta |
| **Q6**  | Muy buena | ~0.8 GB por cada 1B parámetros | Media-Alta |
| **Q5**  | Buena | ~0.7 GB por cada 1B parámetros | Media |
| **Q4**  | Aceptable | ~0.55 GB por cada 1B parámetros | Baja |
| **Q3**  | Regular | ~0.45 GB por cada 1B parámetros | Muy baja |
| **Q2**  | Baja | ~0.35 GB por cada 1B parámetros | Mínima |

> 💡 **Consejo:** Q4_K_M es el punto dulce más popular: buena calidad con requisitos modestos de memoria. Los tamaños indicados son aproximados y varían según la arquitectura del modelo y el vocabulario.

---

## 2. Requisitos del Sistema

### Mínimos
- **Sistema operativo:** Windows 10/11 (64-bit) o Linux (64-bit)
- **RAM:** 8 GB
- **Espacio en disco:** 2 GB para la app + espacio para modelos (típicamente 1-15 GB por modelo)
- **Procesador:** CPU con soporte AVX2 (Intel Haswell 2013+ / AMD Excavator 2015+)

### Recomendados
- **RAM:** 16 GB o más
- **GPU:** NVIDIA con soporte CUDA (para aceleración por GPU) o AMD/Vulkan
- **Espacio en disco:** 50+ GB para varios modelos

---

## 3. Instalación de la Aplicación

### 🪟 Windows

1. Ejecuta el instalador `Llama.cpp UI Desktop Setup 0.1.0.exe`
2. Sigue los pasos del asistente de instalación
3. Se creará un acceso directo en el escritorio
4. Abre la aplicación desde el acceso directo

> Alternativa: ejecuta `run-windows.bat` desde la carpeta del proyecto para compilar e iniciar automáticamente.

### 🐧 Linux

#### Opción A: AppImage (recomendado)
```bash
chmod +x "Llama.cpp UI Desktop-0.1.0.AppImage"
./"Llama.cpp UI Desktop-0.1.0.AppImage"
```

#### Opción B: Desde el código fuente
```bash
git clone https://github.com/DOCK-PI3/LLAMACPP_UIDesktop.git
cd LLAMACPP_UIDesktop
npm install
npm run build
npm start
```

### 🔨 Compilar desde el código fuente

```bash
# Requisitos previos: Node.js 18+, npm
git clone https://github.com/DOCK-PI3/LLAMACPP_UIDesktop.git
cd LLAMACPP_UIDesktop
npm install          # Instalar dependencias
npm run build        # Compilar TypeScript + Vite
npm start            # Iniciar la aplicación

# Desarrollo con hot reload
npm run dev
```

---

## 4. Primer Inicio

Al abrir la aplicación por primera vez, verás la pantalla de **Modelos** con las siguientes secciones:

```
┌──────────────────────────────────────────────────────────┐
│ 🦙 Llama.cpp UI                               GGUF  v0.1.0 │
├──────────┬───────────────────────────────────────────────┤
│          │                                               │
│ Modelos  │  ⚠ llama.cpp no está instalado                │
│ Servidor │  ┌─────────────────────────────────────────┐  │
│ Config.  │  │ Instrucciones de instalación...          │  │
│          │  │ [Instalar automáticamente] [Descarga manual] │
│          │  └─────────────────────────────────────────┘  │
│          │                                               │
│          │  📦 Modelos GGUF                              │
│          │  🔍 Buscar modelos...                         │
│          │  ┌──────┐ ┌──────┐ ┌──────┐                 │
│          │  │Modelo│ │Modelo│ │Modelo│                  │
│          │  └──────┘ └──────┘ └──────┘                 │
│          │                                               │
└──────────┴───────────────────────────────────────────────┘
```

**Pasos recomendados la primera vez:**

1. **Instala llama.cpp** haciendo clic en "Instalar automáticamente"
2. **Busca un modelo** (ej: "llama", "mistral", "phi")
3. **Descarga el modelo** que se ajuste a tu hardware
4. **Ve a la pestaña Servidor** y configura el servidor
5. **¡Inicia el servidor** y comienza a usar tus modelos!

---

## 5. Navegación por la Interfaz

### Barra lateral

La barra lateral contiene tres secciones principales:

| Botón | Función |
|-------|---------|
| **📦 Modelos** | Explorar, buscar y descargar modelos GGUF de Hugging Face |
| **🖥️ Servidor** | Configurar, iniciar y monitorizar el servidor llama.cpp |
| **⚙️ Configuración** | Personalizar tema, idioma y rutas de descarga |

Puedes **colapsar la barra lateral** haciendo clic en el botón `<` / `>` para ganar más espacio de trabajo.

### Barra superior

Muestra:
- **Indicador de estado:** Un punto verde pulsante con "Sistema listo"
- **Etiqueta GGUF:** Identifica el tipo de modelos con los que trabaja la app
- **Versión:** v0.1.0 (abajo en la barra lateral)

---

## 6. Sección: Modelos

### 6.1 Instalación de llama.cpp

Antes de ejecutar cualquier modelo, necesitas el binario `llama-server`. La aplicación lo detecta automáticamente al iniciar.

#### Estados posibles:

| Estado | Icono | Significado |
|--------|-------|-------------|
| **Verificando...** | 🔄 Animación de carga | Buscando llama.cpp en tu sistema |
| **Instalado ✓** | ✅ Verde | El binario está listo para usar |
| **No instalado ⚠** | 🛡️ Ámbar | Necesitas instalar llama.cpp |
| **Instalando...** | ⏳ Barra de progreso | Descargando e instalando |
| **¡Completado!** | 🎉 Verde + confeti | Instalación exitosa |
| **Error ❌** | ⚠️ Rojo | Falló la instalación |

#### Instalación automática (recomendado):

1. Haz clic en **"Instalar automáticamente"**
2. La app descarga la última versión de llama.cpp desde GitHub
3. En Windows descarga el binario `win-vulkan-x64.zip`
4. En Linux clona y compila el repositorio con `make`
5. Una vez completado, verás la confirmación verde

#### Instalación manual:

1. Haz clic en **"Descarga manual"**
2. Se abrirá la página de releases de llama.cpp en GitHub
3. Descarga el binario para tu plataforma
4. Colócalo en la carpeta del proyecto o en tu `PATH`

### 6.2 Explorar y descargar modelos GGUF

La app se conecta a la API de Hugging Face para mostrarte modelos GGUF disponibles.

#### Buscar modelos:

1. Usa la barra de búsqueda en la parte superior
2. Puedes buscar por:
   - **Nombre del modelo:** `mistral`, `llama`, `phi`
   - **Repositorio:** `TheBloke`, `bartowski`
   - **Términos combinados:** `llama 3 8B`

```
┌─────────────────────────────────────────────────────────┐
│ 🔍  mistral                                              │
├─────────────────────────────────────────────────────────┤
│ 12 modelos para "mistral"                                │
│                                                          │
│ ┌──────────────────┐ ┌──────────────────┐ ┌───────────┐ │
│ │ Mistral-7B-Instruct│ │ Mistral Nemo     │ │ Mixtral   │ │
│ │ TheBloke          │ │ bartowski        │ │ TheBloke  │ │
│ │ 💾 4.1 GB  Q4_K_M │ │ 💾 5.2 GB Q5_K_M │ │ 💾 24 GB  │ │
│ │ [Descargar]       │ │ [Descargar]      │ │ [Descargar]│ │
│ └──────────────────┘ └──────────────────┘ └───────────┘ │
└─────────────────────────────────────────────────────────┘
```

#### Tarjeta de cada modelo:

Cada tarjeta muestra:
- **Nombre del modelo** (truncado si es muy largo)
- **Repositorio/autor** (ej: TheBloke, bartowski)
- **Nivel de cuantización** (Q4, Q5, Q8, etc.) como insignia de color
- **Tamaño del archivo** (GB/MB)
- **SHA256** (8 primeros caracteres para verificar integridad)

#### Indicador de espacio en disco:

Antes de descargar, la app verifica si hay espacio suficiente. Si no hay espacio, el botón se deshabilita y muestra un mensaje de advertencia.

### 6.3 Gestión de descargas

- **Progreso en vivo:** La barra de progreso se actualiza en tiempo real
- **Descargado:** Muestra confirmación verde con botón para abrir carpeta
- **Error:** Muestra el mensaje de error y botón para reintentar
- **Múltiples descargas:** Puedes descargar varios modelos a la vez
- **Estadísticas:** En la barra superior verás el contador de descargas completadas y activas

```
┌──────────────────────────────────────────────────────────┐
│ 📦 2 descargados   🔄 1 activo         Ver en Hugging Face │
│                                                          │
│ 💾 C:\Users\...\Downloads                                │
│ ████████████░░░░░░░░░░  45.2 GB libres de 237 GB         │
└──────────────────────────────────────────────────────────┘
```

---

## 7. Sección: Servidor

Aquí configuras, inicias y monitorizas el servidor HTTP local de llama.cpp. El servidor expone una **API compatible con OpenAI** en `http://localhost:8080/v1/`.

### 7.1 Configuración del servidor

La configuración se divide en 4 secciones:

#### 🔹 Modelo y Red

| Parámetro | Descripción | Valor por defecto |
|-----------|-------------|-------------------|
| **Archivo .gguf** | Ruta al modelo descargado | — (obligatorio) |
| **Host** | Dirección de escucha | `127.0.0.1` (solo local) |
| **Puerto** | Puerto HTTP del servidor | `8080` |

Para seleccionar el modelo:
1. Haz clic en el botón 📁 junto al campo de ruta
2. Navega hasta tu archivo `.gguf`
3. También puedes pegar la ruta directamente

> ⚠️ **Importante:** Si pones `0.0.0.0` como host, el servidor aceptará conexiones de cualquier IP de tu red. Úsalo con precaución.

### 7.2 Parámetros de Rendimiento

| Parámetro | Descripción | Rango | Valor por defecto |
|-----------|-------------|-------|-------------------|
| **Contexto (ctx-size)** | Tamaño máximo de tokens de contexto. Más contexto = prompts más largos pero más RAM/VRAM | 512 – 32768 | 2048 |
| **Threads** | Hilos de CPU para inferencia. Iguala tus núcleos lógicos | 1 – 64 | 4 |
| **Capas GPU (n-gpu-layers)** | Capas ejecutadas en GPU. `0` = solo CPU. `999` = máximo offloading | 0 – 200 | 0 |
| **Batch Size** | Tamaño de lote de procesamiento. Más grande = mejor throughput pero más memoria | 1 – 4096 | 512 |

#### ¿Cuántas capas GPU debo usar?

- **Sin GPU:** Dejar en `0`
- **GPU ≤ 4 GB VRAM:** Prueba con `10-20` capas para modelos de 7B
- **GPU 6-8 GB VRAM:** `20-35` capas para modelos de 7B
- **GPU 12+ GB VRAM:** `35-50` o `999` (offloading total) para modelos de 7B-13B

> 💡 El número exacto de capas depende del modelo. La app permite hasta 200 para modelos muy grandes.

### 7.3 Parámetros de Muestreo

Controlan cómo el modelo elige el siguiente token. Afectan la creatividad y coherencia de las respuestas.

| Parámetro | Descripción | Rango | Valor por defecto |
|-----------|-------------|-------|-------------------|
| **Temperature** | Aleatoriedad. `0` = determinista, `>1` = más creativo | 0 – 2 | 0.7 |
| **Top-K** | Limita a los K tokens más probables. `0` = sin límite | 0 – 200 | 40 |
| **Top-P** | Filtra tokens del núcleo acumulativo. `1.0` = todos | 0 – 1 | 0.95 |
| **Min-P** | Probabilidad mínima relativa al token más probable | 0 – 1 | 0.05 |
| **Rep. Penalty** | Penaliza repetición de tokens. `1.0` = sin penalización | 0.5 – 2 | 1.1 |

#### Recetas de muestreo recomendadas:

| Estilo | Temperature | Top-K | Top-P | Min-P | Rep. Penalty |
|--------|-------------|-------|-------|-------|--------------|
| **Preciso / código** | 0.1 – 0.3 | 1 | 0.1 | 0.05 | 1.0 |
| **Equilibrado** | 0.7 | 40 | 0.95 | 0.05 | 1.1 |
| **Creativo / historias** | 1.0 – 1.3 | 60 | 0.95 | 0.02 | 1.05 |
| **Chat conversacional** | 0.6 – 0.8 | 40 | 0.9 | 0.05 | 1.1 |

### 7.4 Argumentos Extra y Avanzados

En la sección **Avanzado**, encontrarás toggles para:

| Parámetro | Descripción |
|-----------|-------------|
| **Flash Attention** | Acelera la inferencia en GPUs compatibles (NVIDIA 30xx+) |
| **mlock** | Bloquea el modelo en RAM para evitar swapping al disco |
| **No MMAP** | Deshabilita carga mapeada en memoria (útil si hay problemas) |

#### Selector de parámetros adicionales:

Haz clic en **"+ Parámetros adicionales"** para desplegar un catálogo de flags agrupados por categoría:

- **Rendimiento:** Cont Batching, No Warmup, Mul Mat Q, Device, Tensor Split
- **Memoria:** Cache K/V, No KV Offload, Memory F32
- **Muestreo avanzado:** Repeat Last N, Samplers, XTC, DynaTemp, DRY
- **Red:** Metrics, Slots, Log Format, Chat Template
- **Avanzado:** RoPE Scaling, Embeddings, Reranking, No Context Shift

Al hacer clic en cualquier parámetro, se añade automáticamente al campo de **argumentos extra**. También puedes escribir argumentos manualmente, por ejemplo:

```
--cont-batching --cache-type-k q8_0 --cache-type-v q8_0
```

### 7.5 Iniciar, Detener y Reiniciar

#### ▶️ Iniciar servidor

1. Asegúrate de que `llama-server` esté detectado (verde en Modelos)
2. Selecciona un archivo `.gguf`
3. Configura los parámetros a tu gusto
4. Haz clic en **"Iniciar servidor"**

El botón mostrará "Iniciando..." con un spinner mientras carga el modelo.

#### ⏹️ Detener servidor

1. Haz clic en **"Detener"**
2. Aparecerá un diálogo de confirmación mostrando el puerto afectado
3. Confirma para detener

#### 🔄 Reiniciar servidor

Útil cuando cambias parámetros que no se pueden modificar en caliente. El botón "Reiniciar" detiene y vuelve a iniciar automáticamente.

### 7.6 Monitor de Logs

En la columna derecha verás:

```
┌─────────────────────────────────┐
│ 📋 Logs                    [Limpiar] │
├─────────────────────────────────┤
│ >>> Inicializando modelo...     │
│ >>> Cargando pesos del modelo...│
│ >>> Modelo cargado en 3.2s     │
│ >>> Servidor escuchando en      │
│ >>> http://127.0.0.1:8080       │
│ >>>                              │
└─────────────────────────────────┘
```

- Los logs se colorean automáticamente: **rojo** para errores, **ámbar** para advertencias, **verde** para info de llama.cpp
- Auto-scroll al último mensaje
- Botón **"Limpiar"** para reiniciar los logs

#### Estado del servidor:

Muestra el icono y texto del estado actual. Cuando está activo, un indicador verde pulsante rodea el icono y se muestra el puerto.

---

## 8. Sección: Configuración

### 8.1 Temas

Elige entre 3 temas visuales:

| Tema | Descripción | Ideal para |
|------|-------------|------------|
| 🌙 **Oscuro** | Fondo negro/zinc con acentos verdes | Uso nocturno, ahorro de batería OLED |
| 🌟 **Tokyo Night** | Fondo azul oscuro con acentos cian | Estilo moderno, sesiones largas |
| ☀️ **Claro** | Fondo blanco/gris claro | Entornos muy iluminados |

El tema se aplica instantáneamente y se guarda automáticamente.

### 8.2 Idioma

Disponible en:
- 🇪🇸 **Español**
- 🇺🇸 **English**

Cambiar el idioma actualiza toda la interfaz sin necesidad de reiniciar.

### 8.3 Ruta de Descargas

1. Haz clic en **"Seleccionar carpeta"**
2. Elige la carpeta donde guardar los modelos descargados
3. Los modelos se organizan en subcarpetas: `CarpetaDescargas/NombreModelo/archivo.gguf`

Si no configuras una ruta, se usa la carpeta de descargas por defecto del sistema.

### 8.4 Espacio en Disco

La aplicación muestra en tiempo real:
- **Barra de espacio:** Verde (>25%), ámbar (10-25%), rojo (<10%)
- **Texto:** "XX GB libres de YY GB"
- **Actualización automática** al cambiar la ruta de descargas

---

## 9. Ejemplos de Uso

### Ejemplo 1: Descargar y ejecutar un modelo pequeño

**Objetivo:** Ejecutar un modelo ligero para chat simple con solo CPU.

1. Abre la app → pestaña **Modelos**
2. Si `llama.cpp` no está instalado, haz clic en "Instalar automáticamente"
3. En la búsqueda escribe: **`phi-3-mini`**
4. Busca la versión **Q4_K_M** (~2 GB)
5. Haz clic en **"Descargar"** y espera a que termine
6. Ve a la pestaña **Servidor**
7. En "Archivo .gguf", selecciona el modelo descargado
8. Configura:
   - **Contexto:** `2048`
   - **Threads:** `8` (ajusta según tu CPU)
   - **Capas GPU:** `0` (solo CPU)
   - **Temperature:** `0.7`
9. Haz clic en **"Iniciar servidor"**
10. Abre `http://127.0.0.1:8080` en tu navegador o conéctate vía API

```bash
# Probar el servidor con curl
curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "local-model",
    "messages": [{"role": "user", "content": "Hola, ¿cómo estás?"}]
  }'
```

### Ejemplo 2: Servidor con configuración avanzada

**Objetivo:** Máximo rendimiento con GPU NVIDIA, Flash Attention y muestreo preciso.

1. En **Servidor**, configura:

```
┌─────────────────────────────────────┐
│ Modelo y Red                         │
│  Archivo .gguf: mistral-7b.Q4_K_M.gguf │
│  Host: 127.0.0.1                     │
│  Puerto: 8080                        │
├─────────────────────────────────────┤
│ Rendimiento                          │
│  Contexto: 8192                      │
│  Threads: 16                         │
│  Capas GPU: 35                       │
│  Batch Size: 1024                    │
├─────────────────────────────────────┤
│ Muestreo                             │
│  Temperature: 0.3                    │
│  Top-K: 1                            │
│  Top-P: 0.1                          │
│  Min-P: 0.05                         │
│  Rep. Penalty: 1.0                   │
├─────────────────────────────────────┤
│ Avanzado                             │
│  Flash Attention: ✓                  │
│  mlock: ✓                            │
│                                      │
│ Argumentos extra:                    │
│  --cache-type-k q8_0 --cache-type-v q8_0 │
└─────────────────────────────────────┘
```

2. Inicia el servidor y verifica en logs: `"flash_attn=1"`
3. El servidor estará optimizado para tareas de código y razonamiento

### Ejemplo 3: Ejecutar con varias GPUs

**Objetivo:** Distribuir un modelo grande entre 2 GPUs.

1. En **Servidor**, configura:
   - **Capas GPU:** `999` (máximo offloading)
   - **Puerto:** `8080`
2. En **argumentos extra** añade:
   ```
   --tensor-split 0.5,0.5
   ```
   Esto divide los tensores 50/50 entre las dos GPUs.

   Para divisiones asimétricas (GPU 0 más potente):
   ```
   --tensor-split 0.65,0.35
   ```

---

## 10. Solución de Problemas

> Consulta también la [guía detallada de solución de problemas](solucion-de-problemas.md).

| Problema | Causa probable | Solución |
|----------|---------------|----------|
| **"llama-server no detectado"** | Binario no instalado | Ve a Modelos → "Instalar automáticamente" |
| **"Selecciona un archivo .gguf"** | No elegiste modelo | Selecciona un modelo descargado en el selector |
| **El servidor no inicia** | Modelo incompatible o falta RAM | Revisa los logs; prueba con un modelo más pequeño |
| **Error de espacio en disco** | No hay espacio suficiente | Cambia ruta de descargas a un disco con más espacio |
| **Descarga muy lenta** | Red congestionada o Hugging Face lento | Prueba en otro momento o descarga manual desde HF |
| **Modelo no aparece al buscar** | El modelo no tiene archivo .gguf | Busca en Hugging Face directamente por repositorios con GGUF |
| **La app se ve rara** | CSS corrupto | Reinicia la app; si persiste, ejecuta `npm run build` de nuevo |
| **Error de compilación en Linux** | Faltan dependencias | Instala build-essential: `sudo apt install build-essential` |

---

## 11. Preguntas Frecuentes (FAQ)

### ¿Puedo usar modelos que no sean GGUF?
No. La aplicación solo funciona con el formato **GGUF** (cuantizado) de llama.cpp. Si tienes un modelo en otro formato (safetensors, PyTorch), debes convertirlo primero a GGUF usando las herramientas de llama.cpp.

### ¿Qué modelos son compatibles?
Cualquier modelo en formato GGUF. Los más populares son:
- **Llama** (2, 3, 3.1) de Meta
- **Mistral** (7B, Mixtral 8x7B)
- **Phi** (2, 3-mini) de Microsoft
- **Gemma** (2B, 7B) de Google
- **Qwen** (2.5) de Alibaba
- **DeepSeek** (Coder, Chat)

### ¿Puedo exponer el servidor a internet?
Técnicamente sí (cambiando host a `0.0.0.0`), pero **no se recomienda** por seguridad. El servidor no tiene autenticación. Úsalo solo en red local o con un proxy inverso que añada autenticación.

### ¿Qué endpoint expone el servidor?
La API es **compatible con OpenAI** en el puerto configurado:
- `POST /v1/chat/completions` — Chat conversacional
- `POST /v1/completions` — Completado de texto
- `POST /v1/embeddings` — Si está habilitado (`--embeddings`)
- `GET /health` — Verificar disponibilidad

### ¿Cómo conecto aplicaciones al servidor?
Cualquier app que soporte OpenAI API puede usar tu servidor local. Ejemplos:

**Python (openai):**
```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8080/v1", api_key="not-needed")
response = client.chat.completions.create(
    model="local-model",
    messages=[{"role": "user", "content": "Hola!"}]
)
print(response.choices[0].message.content)
```

**Continue.dev / Cody / Aider:**
Configura el provider como "OpenAI compatible" y apunta a `http://127.0.0.1:8080/v1`.

### ¿Guarda mis datos en algún sitio?
No. Todo se ejecuta **100% en local** en tu máquina. Los modelos se descargan en la carpeta que configures y las inferencias se procesan en tu CPU/GPU.

### ¿Cómo actualizo llama.cpp?
Vuelve a ejecutar "Instalar automáticamente" desde la sección Modelos. La app descargará la última versión disponible en GitHub.

---

## 12. Atajos y Referencia Rápida

### Comandos npm

| Comando | Descripción |
|---------|-------------|
| `npm run dev` | Iniciar en modo desarrollo con hot reload |
| `npm run build` | Compilar TypeScript (main) + Vite (renderer) |
| `npm run start` | Ejecutar la app compilada con Electron |
| `npm run dist` | Build completo + empaquetar instalador para Windows (.exe) |

### Comando rápido Windows

Ejecuta `run-windows.bat` desde la raíz del proyecto para hacer `install → build → start` en un solo paso.

### Flags comunes de llama-server

| Flag | Descripción | Ejemplo |
|------|-------------|---------|
| `-m` | Ruta al modelo GGUF | `-m ./models/mistral.gguf` |
| `--port` | Puerto HTTP | `--port 8080` |
| `--host` | Dirección de escucha | `--host 0.0.0.0` |
| `--n-gpu-layers` | Capas en GPU | `--n-gpu-layers 35` |
| `--threads` | Hilos de CPU | `--threads 8` |
| `--ctx-size` | Tamaño de contexto | `--ctx-size 4096` |
| `--temp` | Temperature | `--temp 0.7` |
| `--flash-attn` | Flash Attention | `--flash-attn` |

### Estructura de archivos del proyecto

```
LLAMACPP_UIDesktop/
├── src/
│   ├── main/main.ts          # Proceso principal Electron
│   ├── main/preload.ts       # API segura para renderer
│   ├── renderer/             # Frontend React
│   │   ├── App.tsx           # Layout principal y navegación
│   │   ├── components/
│   │   │   ├── LlamaCppInstallHelper.tsx  # Instalador de llama.cpp
│   │   │   ├── LlamaServerControl.tsx     # Panel de servidor
│   │   │   ├── ModelDownloadManager.tsx   # Gestor de descargas
│   │   │   └── SettingsPage.tsx           # Configuración
│   │   ├── state/
│   │   │   ├── downloadStore.ts  # Estado de descargas (Zustand)
│   │   │   └── settingsStore.ts  # Configuración (Zustand)
│   │   └── i18n.tsx              # Traducciones ES/EN
│   ├── services/
│   │   └── llamaServerManager.ts # Orquestador del proceso llama-server
│   └── shared/
│       └── llamaCppInstaller.ts   # Detección e instalación de binarios
├── assets/
│   ├── install-llamacpp-win.ps1   # Script de instalación Windows
│   └── install-llamacpp-linux.sh  # Script de instalación Linux
├── package.json
└── README.md
```

---

## 🚀 ¡Y eso es todo!

Ya estás listo para usar **Llama.cpp UI Desktop**. Recuerda:

- 📦 **Descarga modelos** que se ajusten a tu RAM/VRAM
- 🎛️ **Experimenta con los parámetros** de muestreo para encontrar el estilo que prefieras
- 🖥️ **Monitoriza los logs** para entender el rendimiento de tu hardware
- 💾 **Vigila el espacio en disco** antes de descargar modelos grandes

---

> **Documentación relacionada:**
> - [Guía de solución de problemas](solucion-de-problemas.md) — Soluciones detalladas a errores comunes
> - [Referencia de parámetros del servidor](parametros-servidor.md) — Todos los flags de llama-server explicados
> - [Repositorio del proyecto](https://github.com/DOCK-PI3/LLAMACPP_UIDesktop)
> - [llama.cpp en GitHub](https://github.com/ggerganov/llama.cpp)
> - [Hugging Face — Modelos GGUF](https://huggingface.co/models?search=gguf)

---

*Llama.cpp UI Desktop v0.1.0 — Construido con Electron + React + TypeScript + Tailwind CSS*
