# 🔧 Solución de Problemas — Llama.cpp UI Desktop

Guía detallada para resolver los problemas más comunes al usar la aplicación.

---

## Índice

- [Problemas de instalación de llama.cpp](#problemas-de-instalación-de-llamacpp)
- [Problemas de descarga de modelos](#problemas-de-descarga-de-modelos)
- [Problemas del servidor](#problemas-del-servidor)
- [Problemas de rendimiento](#problemas-de-rendimiento)
- [Problemas de la interfaz](#problemas-de-la-interfaz)
- [Problemas específicos de plataforma](#problemas-específicos-de-plataforma)

---

## Problemas de instalación de llama.cpp

### "llama-server no detectado"

**Síntoma:** En la pestaña Servidor aparece el mensaje ámbar: *"llama-server no detectado. Ve a la sección Modelos para instalarlo automáticamente."*

**Causas y soluciones:**

| Causa | Solución |
|-------|----------|
| Nunca se ha instalado | Ve a **Modelos** y haz clic en **"Instalar automáticamente"** |
| El binario se borró o movió | Reinstala automáticamente o descarga el binario manualmente desde [GitHub releases](https://github.com/ggerganov/llama.cpp/releases) |
| No está en el PATH | Coloca `llama-server.exe` (Windows) o `llama-server` (Linux) en la raíz del proyecto o en la subcarpeta `llama.cpp/` |

### Error en instalación automática (Windows)

**Síntoma:** La instalación muestra "Error de instalación" con un mensaje en rojo.

**Posibles causas:**

1. **Sin conexión a internet** — La app necesita descargar desde GitHub.

2. **PowerShell bloqueado por política de ejecución** — Ejecuta en PowerShell como administrador:
   ```powershell
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   ```

3. **Antivirus bloqueando la descarga** — Agrega una excepción a la carpeta del proyecto.

4. **Faltan permisos de escritura** — Asegúrate de que la carpeta del proyecto no sea de solo lectura.

**Solución alternativa:**
1. Descarga manualmente desde: https://github.com/ggerganov/llama.cpp/releases
2. Elige el archivo `llama-bXXXX-win-vulkan-x64.zip`
3. Extrae `llama-server.exe` en la carpeta `llama.cpp/` o en la raíz del proyecto

### Error en instalación automática (Linux)

**Síntoma:** `Error de instalación` al ejecutar "Instalar automáticamente".

**Posibles causas:**

1. **Falta git:**
   ```bash
   sudo apt install git       # Debian/Ubuntu
   sudo dnf install git       # Fedora
   ```

2. **Faltan herramientas de compilación:**
   ```bash
   # Debian/Ubuntu
   sudo apt install build-essential cmake

   # Fedora
   sudo dnf groupinstall "Development Tools"
   sudo dnf install cmake

   # Arch
   sudo pacman -S base-devel cmake
   ```

3. **Sin permisos de escritura:**
   ```bash
   chmod -R u+w llama.cpp/
   ```

---

## Problemas de descarga de modelos

### "No hay modelos disponibles"

**Síntoma:** La cuadrícula de modelos muestra *"No hay modelos disponibles. No se pudieron cargar los modelos desde Hugging Face"*.

**Causas y soluciones:**

| Causa | Solución |
|-------|----------|
| Sin conexión a internet | Verifica tu conexión. La API de Hugging Face requiere acceso a `huggingface.co` |
| API de Hugging Face caída | Espera unos minutos. Verifica el estado en [huggingface.co](https://huggingface.co) — si la web no carga, la API tampoco funcionará |
| Firewall bloqueando | Agrega una excepción para `huggingface.co` y `cdn-lfs.huggingface.co` |
| Rate limiting | Si has hecho muchas peticiones, Hugging Face puede limitar temporalmente. Espera 5-10 minutos |

### "Sin resultados" al buscar

**Síntoma:** Escribes en la búsqueda y ves *"Sin resultados"*.

**Posibles causas:**

1. **Término de búsqueda muy específico** — Prueba con términos más generales: `llama`, `mistral`, `phi`, `qwen`, `gemma`.

2. **El modelo no tiene archivo `.gguf`** — La app solo muestra modelos que tienen al menos un archivo GGUF en su repositorio. Busca directamente en [Hugging Face](https://huggingface.co/models?search=gguf).

3. **Búsqueda en mayúsculas/minúsculas** — La búsqueda no distingue entre mayúsculas y minúsculas.

### Descarga fallida o interrumpida

**Síntoma:** La descarga se detiene antes de completarse, mostrando un error en rojo.

**Soluciones:**

1. **Reintentar** — Haz clic en el botón **"Reintentar"** que aparece en la tarjeta del modelo.

2. **Verificar espacio en disco** — La app muestra un indicador de espacio. Si la barra está roja, libera espacio o cambia la ruta de descargas.

3. **Descarga manual:**
   - Haz clic en **"Ver en Hugging Face"**
   - Busca el archivo `.gguf` en la pestaña "Files"
   - Descarga directamente desde el navegador y coloca el archivo donde prefieras

4. **Conexión lenta o inestable** — La app usa streaming HTTP. Si tu conexión es inestable, las descargas grandes pueden fallar. Descarga desde el navegador con un gestor de descargas (ej: `wget`, `aria2c`).

### "Espacio insuficiente"

**Síntoma:** El botón de descarga está deshabilitado y muestra *"Espacio insuficiente. Necesitas X GB libres."*

**Soluciones:**

1. **Libera espacio** en el disco actual.
2. **Cambia la ruta de descargas** a otro disco con más espacio (Configuración → Ruta de descarga).
3. **Descarga un modelo más pequeño** (busca Q2, Q3, IQ3).

---

## Problemas del servidor

### El servidor no inicia

**Síntoma:** Haces clic en "Iniciar servidor" pero no arranca. Ves un error rojo en los logs.

**Escenarios comunes:**

#### a) Error: "llama-server no detectado"

→ Ve a Modelos e instala llama.cpp primero.

#### b) Error: "Selecciona un archivo de modelo .gguf primero"

→ Selecciona un archivo de modelo descargado usando el botón 📁.

#### c) Error: `"error loading model: missing tensor"` o similar

→ **El modelo está corrupto o no es compatible.** Borra el archivo y vuelve a descargarlo. Verifica el SHA256 si es posible.

#### d) Error: `"out of memory"` o `"failed to allocate"`

→ **No hay suficiente RAM/VRAM.** Prueba estas soluciones en orden:

1. Reduce **Contexto (ctx-size)**: de 8192 a 2048 o 1024
2. Baja **Capas GPU** (n-gpu-layers) a 0 (solo CPU)
3. Reduce **Batch Size** a 256 o 128
4. Activa **mlock** para evitar swapping
5. Descarga un modelo con **cuantización más baja** (Q3 en vez de Q4, Q2 en vez de Q3)
6. Cierra otras aplicaciones para liberar RAM

#### e) Error: `"cuda error"` o `"vulkan error"`

→ **Problema con el driver de GPU.**

- **NVIDIA:** Actualiza los drivers desde [nvidia.com/drivers](https://www.nvidia.com/drivers)
- **AMD/Intel (Vulkan):** Actualiza los drivers de gráficos
- **Solución temporal:** Configura `--device cpu` en argumentos extra para forzar CPU

### El servidor inicia pero no responde a peticiones

**Síntoma:** El servidor aparece como "activo" pero `curl http://127.0.0.1:8080/health` no responde.

**Soluciones:**

1. **Espera a que cargue:** Modelos grandes (13B+) pueden tardar 20-60 segundos en cargar completamente. Revisa los logs.

2. **Verifica el puerto:** Asegúrate de que no haya otro servicio usando el puerto 8080.

3. **Firewall bloqueando:** En Windows, permite conexiones locales a `llama-server.exe`.

4. **Host incorrecto:** Si configuraste `0.0.0.0`, prueba con `127.0.0.1` también.

### El servidor se detiene solo

**Síntoma:** El servidor arranca pero se detiene a los pocos segundos.

**Causas probables:**

1. **Modelo incompatible con tu hardware** — Revisa los logs para ver el error específico.
2. **Falta de memoria** — El sistema operativo mata el proceso (OOM killer en Linux).
3. **Antivirus** — Algunos antivirus interfieren. Agrega `llama-server.exe` como excepción.

### Logs muestran errores de CUDA / GPU

**Ejemplo de log:**
```
CUDA error: out of memory
ggml_cuda_init: failed to initialize CUDA
```

→ **La GPU no tiene suficiente VRAM.** Reduce `n-gpu-layers` o desactívalas (poner a 0).

---

## Problemas de rendimiento

### El modelo responde muy lento

**Diagnóstico:** La velocidad de generación está por debajo de 5 tokens/segundo.

**Optimizaciones:**

| Ajuste | Recomendación |
|--------|---------------|
| **Threads** | Usa todos los núcleos de CPU (ej: 8 para Ryzen 7, 16 para Ryzen 9) |
| **Capas GPU** | Aumenta hasta que la VRAM esté casi llena |
| **Batch Size** | Sube a 1024 o 2048 |
| **Flash Attention** | Actívalo si tu GPU lo soporta (NVIDIA 30xx+) |
| **Contexto** | Reduce si no necesitas contexto largo |
| **Cont Batching** | Actívalo (`--cont-batching`) para mejor throughput |
| **Cache K/V** | Usa `--cache-type-k q8_0 --cache-type-v q8_0` para ahorrar memoria |

### El modelo usa demasiada RAM

**Para reducir uso de RAM:**

1. Baja el tamaño de contexto (`ctx-size`)
2. Usa cuantización de caché: `--cache-type-k q4_0 --cache-type-v q4_0`
3. No uses `mlock` si tienes poca RAM
4. Elige cuantizaciones más agresivas: Q3_K_M, IQ3_M, Q2_K

### El uso de CPU es muy bajo

Si ves que la CPU no llega al 100% con modelos solo-CPU:

- Aumenta **Threads** hasta el número de núcleos físicos
- Asegúrate de tener suficiente RAM (el swapping al disco reduce drásticamente el rendimiento)
- Activa **Batch Size** más alto

---

## Problemas de la interfaz

### La app se ve mal o los colores no cargan

**Solución:** 
```bash
npm run build:renderer
npm start
```

### La barra lateral no responde

- Intenta colapsar y expandir la barra con el botón `<` / `>`
- Reinicia la aplicación

### La app se congela al descargar

La descarga ocurre en el proceso principal. Si es muy grande, puede parecer que se congela pero sigue en segundo plano. Revisa la barra de progreso.

### Cambios de tema o idioma no se guardan

Los ajustes se guardan en `localStorage` del navegador. Si no persisten:
- No uses modo incógnito/privado
- Verifica que Electron tenga permisos de escritura en su perfil de usuario

---

## Problemas específicos de plataforma

### Windows

| Problema | Solución |
|----------|----------|
| `VCRUNTIME140.dll` no encontrado | Instala [Visual C++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe) |
| La app no abre | Ejecuta como administrador una vez |
| Windows Defender bloquea | Agrega la carpeta del proyecto como excepción |
| Error `powershell` no reconocido | Asegúrate de que PowerShell esté en el PATH |

### Linux

| Problema | Solución |
|----------|----------|
| `error while loading shared libraries: libcublas.so` | Instala CUDA toolkit: `sudo apt install nvidia-cuda-toolkit` |
| No detecta GPU | Instala drivers NVIDIA propietarios, no Nouveau |
| `Permission denied` al ejecutar AppImage | `chmod +x "Llama.cpp UI Desktop-0.1.0.AppImage"` |
| `libfuse.so.2` no encontrado | `sudo apt install libfuse2` (para AppImage en Ubuntu 22.04+) |

---

## Obtener ayuda adicional

Si ningún paso resuelve tu problema:

1. **Revisa los logs del servidor** en la pestaña Servidor — contienen información detallada del error
2. **Ejecuta llama-server manualmente** desde terminal para ver errores que la app podría no capturar:
   ```bash
   # Windows
   .\llama.cpp\llama-server.exe -m "ruta\al\modelo.gguf" --port 8080

   # Linux
   ./llama.cpp/llama-server -m "ruta/al/modelo.gguf" --port 8080
   ```
3. **Verifica la documentación oficial de llama.cpp:** https://github.com/ggerganov/llama.cpp

---

> **Volver a la [Guía principal](README.md)**
