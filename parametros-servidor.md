# 🎛️ Referencia de Parámetros del Servidor — Llama.cpp UI Desktop

Referencia completa de todos los parámetros disponibles para configurar el servidor `llama-server`.

---

## Índice

- [Parámetros básicos (UI principal)](#parámetros-básicos-ui-principal)
- [Parámetros adicionales (selector de tags)](#parámetros-adicionales-selector-de-tags)
  - [Rendimiento](#-rendimiento)
  - [Memoria](#-memoria)
  - [Muestreo avanzado](#-muestreo-avanzado)
  - [Red y Servidor](#-red-y-servidor)
  - [Avanzado](#-avanzado)
- [Argumentos personalizados](#argumentos-personalizados)
- [Ejemplos de configuraciones completas](#ejemplos-de-configuraciones-completas)

---

## Parámetros básicos (UI principal)

Estos parámetros se configuran directamente desde la interfaz con sliders, campos de texto y toggles.

### Modelo y Red

| Parámetro | Flag CLI | Tipo | Rango | Valor por defecto | Descripción |
|-----------|----------|------|-------|-------------------|-------------|
| Archivo .gguf | `-m` | Ruta de archivo | — | — | Ruta al modelo GGUF. **Requerido** |
| Host | `--host` | Texto | — | `127.0.0.1` | Dirección IP de escucha. `0.0.0.0` para todas las interfaces |
| Puerto | `--port` | Número | 1 – 65535 | `8080` | Puerto HTTP del servidor |

### Rendimiento

| Parámetro | Flag CLI | Tipo | Rango | Valor por defecto | Descripción |
|-----------|----------|------|-------|-------------------|-------------|
| Contexto | `--ctx-size` | Número | 512 – 32768 | 2048 | Tokens máximos de contexto. 2x RAM por cada duplicación |
| Threads | `--threads` | Número | 1 – 64 | 4 | Hilos de CPU para inferencia |
| Capas GPU | `--n-gpu-layers` | Número | 0 – 200 | 0 | Capas a ejecutar en GPU. `0` = solo CPU. `999` = todas las posibles |
| Batch Size | `--batch-size` | Número | 1 – 4096 | 512 | Tokens procesados por lote. Más = más rápido pero más memoria |

### Muestreo

| Parámetro | Flag CLI | Tipo | Rango | Valor por defecto | Descripción |
|-----------|----------|------|-------|-------------------|-------------|
| Temperature | `--temp` | Decimal | 0 – 2 | 0.7 | Aleatoriedad de la salida |
| Top-K | `--top-k` | Número | 0 – 200 | 40 | Tokens más probables a considerar |
| Top-P | `--top-p` | Decimal | 0 – 1 | 0.95 | Núcleo de probabilidad acumulativa |
| Min-P | `--min-p` | Decimal | 0 – 1 | 0.05 | Probabilidad mínima relativa |
| Rep. Penalty | `--repeat-penalty` | Decimal | 0.5 – 2 | 1.1 | Penalización por repetición |

### Avanzado (toggles)

| Parámetro | Flag CLI | Valor por defecto | Descripción |
|-----------|----------|-------------------|-------------|
| Flash Attention | `--flash-attn` | Desactivado | Acelera inferencia en GPUs NVIDIA 30xx+, AMD RDNA3+ |
| mlock | `--mlock` | Desactivado | Bloquea el modelo en RAM física |
| No MMAP | `--no-mmap` | Desactivado | Deshabilita memory-mapped loading |

---

## Parámetros adicionales (selector de tags)

Estos parámetros se añaden haciendo clic en **"+ Parámetros adicionales"** desde el panel del servidor.

### ⚡ Rendimiento

| Flag | Descripción | ¿Requiere valor? | Valor de ejemplo |
|------|-------------|:---:|------------------|
| `--cont-batching` | Procesamiento por lotes continuo para mejor throughput en múltiples peticiones | No | — |
| `--no-warmup` | Omite el calentamiento inicial (reduce tiempo de arranque) | No | — |
| `--mul-mat-q` | Precisión de multiplicación matricial: `2`, `4`, `6`, `8` | Sí | `4` |
| `--device` | Dispositivo de inferencia: `cuda`, `metal`, `vulkan`, `cpu` | Sí | `cuda` |
| `--tensor-split` | División de tensores entre GPUs. Ej: `0.5,0.5` para 2 GPUs | Sí | `0.66,0.34` |

#### Notas de uso:

- **`--device`**: Normalmente no necesario; llama.cpp auto-detecta. Útil para forzar modo CPU si la GPU da problemas.
- **`--tensor-split`**: Solo relevante con múltiples GPUs. La suma debe ser `1.0`.
- **`--mul-mat-q`**: Valores más bajos = más rápido pero potencialmente menos preciso. `4` es un buen balance.

### 🧠 Memoria

| Flag | Descripción | ¿Requiere valor? | Valor de ejemplo |
|------|-------------|:---:|------------------|
| `--cache-type-k` | Tipo de caché KV para claves: `f16`, `q8_0`, `q4_0` | Sí | `q8_0` |
| `--cache-type-v` | Tipo de caché KV para valores: `f16`, `q8_0`, `q4_0` | Sí | `q8_0` |
| `--no-kv-offload` | Mantiene la caché KV en RAM del sistema, no en VRAM | No | — |
| `--memory-f32` | Usa FP32 para los pesos del modelo en memoria (más preciso, más RAM) | No | — |

#### Notas de uso:

- **Caché K/V cuantizada**: `q8_0` reduce el uso de memoria para caché ~2x. `q4_0` lo reduce ~4x con impacto mínimo en calidad.
- **`--no-kv-offload`**: Útil si la VRAM está justa; la caché se queda en RAM del sistema.

### 🎲 Muestreo avanzado

| Flag | Descripción | ¿Requiere valor? | Valor de ejemplo |
|------|-------------|:---:|------------------|
| `--repeat-last-n` | Últimos N tokens a considerar para la penalización de repetición | Sí | `64` |
| `--samplers` | Secuencia de samplers: `top_k`, `top_p`, `min_p`, `temp`, `xtc`, `dry` | Sí | `top_k,top_p,min_p,temp` |
| `--xtc-probability` | Probabilidad de XTC (Exclude Top Choices) | Sí | `0.5` |
| `--xtc-threshold` | Umbral de probabilidad para XTC | Sí | `0.1` |
| `--dynatemp-range` | Rango de temperatura dinámica | Sí | `0.5` |
| `--dynatemp-exponent` | Exponente para DynaTemp | Sí | `1.0` |
| `--dry-multiplier` | Multiplicador DRY (Don't Repeat Yourself) | Sí | `0.8` |
| `--dry-base` | Base de penalización DRY | Sí | `1.75` |
| `--dry-allowed-length` | Longitud máxima antes de activar DRY | Sí | `2` |
| `--dry-penalty-last-n` | Últimos N tokens donde aplicar DRY | Sí | `-1` |

#### Notas de uso:

- **XTC**: Útil para reducir tokens demasiado obvios/predecibles. Valores típicos: `--xtc-probability 0.5 --xtc-threshold 0.1`.
- **DynaTemp**: Ajusta dinámicamente la temperatura según la entropía del contexto. Mejora la coherencia sin sacrificar creatividad.
- **DRY**: Penaliza secuencias repetitivas de tokens. Complementa a `--repeat-penalty`.

### 🌐 Red y Servidor

| Flag | Descripción | ¿Requiere valor? | Valor de ejemplo |
|------|-------------|:---:|------------------|
| `--metrics` | Habilita el endpoint `/metrics` para monitorización | No | — |
| `--slots` | Habilita el endpoint `/slots` para ver slots activos | No | — |
| `--log-format` | Formato de logs: `text` o `json` | Sí | `json` |
| `--chat-template` | Plantilla de chat personalizada (formato Jinja) | Sí | — |
| `--slot-save-path` | Ruta donde guardar el estado de los slots | Sí | `/ruta/` |

#### Notas de uso:

- **`--chat-template`**: Normalmente el modelo trae su propia plantilla. Solo necesario si usas un modelo sin plantilla o quieres personalizarla.
- **`--log-format json`**: Útil si quieres procesar los logs con herramientas externas.

### 🔬 Avanzado

| Flag | Descripción | ¿Requiere valor? | Valor de ejemplo |
|------|-------------|:---:|------------------|
| `--rope-scaling` | Tipo de escalado RoPE: `linear`, `yarn` | Sí | `yarn` |
| `--rope-freq-base` | Frecuencia base de RoPE | Sí | `1000000` |
| `--rope-freq-scale` | Escala de frecuencia RoPE | Sí | `1.0` |
| `--yarn-orig-ctx` | Contexto original para YaRN (al entrenar el modelo) | Sí | `4096` |
| `--embeddings` | Habilita el endpoint `/v1/embeddings` | No | — |
| `--reranking` | Habilita el modo de reranking | No | — |
| `--no-context-shift` | Deshabilita el desplazamiento de contexto automático | No | — |
| `--log-disable` | Deshabilita completamente el logging | No | — |

#### Notas de uso:

- **RoPE Scaling**: Permite extender el contexto más allá del tamaño original. `--rope-scaling yarn --rope-freq-scale 2.0 --yarn-orig-ctx 4096` duplica el contexto efectivo a 8192 tokens en modelos entrenados con contexto 4K.
- **`--embeddings`**: Habilita el endpoint `/v1/embeddings` para obtener vectores de embedding. Compatible con la API de OpenAI.
- **`--reranking`**: Modo especial para reordenar documentos por relevancia.

---

## Argumentos personalizados

El campo **"Argumentos extra"** te permite escribir cualquier flag manualmente, separado por espacios.

### Sintaxis:

```
--flag-sin-valor --flag-con-valor 42 --flag-con-string "valor con espacios"
```

### Ejemplos reales:

**Optimización para GPU NVIDIA con poca VRAM (4 GB):**
```
--cache-type-k q4_0 --cache-type-v q4_0 --no-kv-offload
```

**Servidor para producción con monitorización:**
```
--cont-batching --metrics --slots --log-format json
```

**Modelo con contexto extendido (8K a partir de 4K original):**
```
--rope-scaling yarn --rope-freq-scale 2.0 --yarn-orig-ctx 4096
```

**Múltiples GPUs con división asimétrica:**
```
--tensor-split 0.65,0.35
```

---

## Ejemplos de configuraciones completas

### 🖥️ Configuración: CPU económica (8 GB RAM)

```
Archivo .gguf:    phi-2.Q4_K_M.gguf (1.6 GB)
Host:             127.0.0.1
Puerto:           8080
Contexto:         1024
Threads:          4
Capas GPU:        0
Batch Size:       256
Temperature:      0.7
Top-K:            40
Top-P:            0.95
Flash Attention:  Desactivado
mlock:            Activado
Argumentos extra: --no-mmap
```

### 🎮 Configuración: Gaming PC con GPU NVIDIA 8 GB VRAM

```
Archivo .gguf:    Mistral-7B-Instruct-v0.2-Q4_K_M.gguf (~4.1 GB)
Host:             127.0.0.1
Puerto:           8080
Contexto:         8192
Threads:          8
Capas GPU:        35
Batch Size:       1024
Temperature:      0.7
Top-K:            40
Top-P:            0.95
Flash Attention:  Activado
mlock:            Activado
Argumentos extra: --cont-batching --cache-type-k q8_0 --cache-type-v q8_0
```

### 🚀 Configuración: Workstation con 2x GPU (24 GB VRAM c/u)

```
Archivo .gguf:    Mixtral-8x7B-Instruct-v0.1-Q4_K_M.gguf (~24 GB)
Host:             0.0.0.0
Puerto:           8080
Contexto:         32768
Threads:          32
Capas GPU:        999
Batch Size:       2048
Temperature:      0.6
Top-K:            40
Top-P:            0.9
Flash Attention:  Activado
mlock:            Activado
Argumentos extra: --tensor-split 0.5,0.5 --cont-batching
                  --cache-type-k q8_0 --cache-type-v q8_0
                  --metrics --slots
```

---

> **Volver a la [Guía principal](README.md) | [Solución de problemas](solucion-de-problemas.md)**
