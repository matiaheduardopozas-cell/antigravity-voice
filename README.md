# Antigravity Voice Assistant (TTS Daemon & OS Integration)

Este proyecto permite darle voz en tiempo real a tus interacciones con el asistente de inteligencia artificial de Google (Antigravity/Gemini) en tu entorno de desarrollo Linux. Además, incluye herramientas para leer archivos de texto arbitrarios en voz alta y control global por teclado para pausar y reanudar la voz desde cualquier ventana.

## 🛠️ Arquitectura del Sistema

El funcionamiento se basa en un flujo reactivo y desacoplado de baja demanda de recursos:

```mermaid
graph TD
    A[Chat de Antigravity/Gemini] -->|Guarda historial| B(transcript.jsonl local)
    C[Script Daemon: escuchar] -->|Monitorea en tiempo real| B
    C -->|Detecta respuesta del modelo| D{Limpieza de Markdown}
    D -->|Omitir código, links, HTML| E[Divisor de Texto < 150 car.]
    E -->|Streaming por trozos| F[Google Translate TTS API]
    F -->|Audio Stream via stdin| G[MPV Player]
    H[Teclado Global: Hyprland] -->|Super + Fin / Super + Av Pág| C
    C -->|Señales Unix SIGSTOP / SIGCONT| G
```

1. **El Chat:** Cada mensaje enviado y recibido en la interfaz de chat del editor se escribe localmente en un archivo de historial JSON Lines (`transcript.jsonl`).
2. **El Lector (`escuchar`):** Un script en segundo plano monitorea el archivo. Al detectar una respuesta completada del modelo (`MODEL`), limpia los formatos pesados (código, enlaces) y procesa el texto.
3. **El Motor de Voz:** Utiliza la API de traducción de Google para obtener audio de alta calidad de forma gratuita e instantánea, transmitiendo el audio directamente a `mpv` sin escribir archivos temporales en el disco duro.
4. **Atajos Globales:** Usando el gestor de ventanas (Hyprland), se mapean atajos de teclado globales que envían señales del sistema (`SIGUSR1` y `SIGUSR2`) al script de Python para pausar y reanudar el reproductor `mpv` nativamente usando `SIGSTOP` y `SIGCONT`.

---

## 📦 Requisitos Previos

Asegúrate de tener instalados los siguientes paquetes en tu sistema Arch Linux:

```bash
sudo pacman -S curl mpv python
```
*(Opcional)* Si deseas usar el control de tono refinado, el script utiliza el filtro de audio `rubberband` de `mpv`.

---

## 🚀 Instalación y Configuración

### 1. Guardar los Scripts en tu PATH local
Para poder ejecutar los comandos desde cualquier carpeta de tu terminal, guarda los scripts en tu carpeta de binarios local (`~/.local/bin/`).

#### Script 1: `decir` (Utilidad para leer textos o archivos)
Crea el archivo `~/.local/bin/decir` con el siguiente contenido:

```python
#!/usr/bin/env python3
import sys
import urllib.request
import urllib.parse
import subprocess

# Configuración de velocidad y tono
PLAYBACK_SPEED = 1.38
VOICE_LOCALE = 'es'
VOICE_PITCH = 0.85  # Tono más grave (masculino)

def split_text(text, max_chars=150):
    words = text.split()
    chunks = []
    current_chunk = []
    current_len = 0
    for word in words:
        if current_len + len(word) + 1 > max_chars:
            chunks.append(" ".join(current_chunk))
            current_chunk = [word]
            current_len = len(word)
        else:
            current_chunk.append(word)
            current_len += len(word) + 1
    if current_chunk:
        chunks.append(" ".join(current_chunk))
    return chunks

def speak(text):
    if not text.strip():
        return
    
    chunks = split_text(text)
    for chunk in chunks:
        url = f"https://translate.google.com/translate_tts?ie=UTF-8&tl={VOICE_LOCALE}&client=tw-ob&q=" + urllib.parse.quote(chunk)
        headers = {'User-Agent': 'Mozilla/5.0'}
        req = urllib.request.Request(url, headers=headers)
        try:
            with urllib.request.urlopen(req) as response:
                audio_data = response.read()
                process = subprocess.Popen(
                    ['mpv', f'--speed={PLAYBACK_SPEED}', f'--af=rubberband=pitch-scale={VOICE_PITCH}', '--no-video', '--really-quiet', '-'],
                    stdin=subprocess.PIPE
                )
                process.communicate(input=audio_data)
        except Exception as e:
            print(f"Error: {e}", file=sys.stderr)

if __name__ == '__main__':
    if len(sys.argv) > 1:
        text = " ".join(sys.argv[1:])
    else:
        text = sys.stdin.read()
    speak(text)
```

#### Script 2: `escuchar` (Daemon de lectura en tiempo real)
Crea el archivo `~/.local/bin/escuchar` con el siguiente contenido:

```python
#!/usr/bin/env python3
import os
import sys
import glob
import time
import json
import urllib.request
import urllib.parse
import subprocess
import re
import signal

# Ajustes de voz
PLAYBACK_SPEED = 1.45
VOICE_LOCALE = 'es'
VOICE_PITCH = 0.85

active_process = None

# Manejador de señal global para PAUSAR la lectura (SIGUSR1 -> SIGSTOP)
def sigusr1_handler(signum, frame):
    global active_process
    if active_process:
        print("\n[Lectura pausada vía atajo global]")
        try:
            active_process.send_signal(signal.SIGSTOP)
        except Exception as e:
            print(f"Error al pausar: {e}", file=sys.stderr)

# Manejador de señal global para REANUDAR la lectura (SIGUSR2 -> SIGCONT)
def sigusr2_handler(signum, frame):
    global active_process
    if active_process:
        print("\n[Lectura reanudada vía atajo global]")
        try:
            active_process.send_signal(signal.SIGCONT)
        except Exception as e:
            print(f"Error al reanudar: {e}", file=sys.stderr)

def split_text(text, max_chars=150):
    words = text.split()
    chunks = []
    current_chunk = []
    current_len = 0
    for word in words:
        if current_len + len(word) + 1 > max_chars:
            chunks.append(" ".join(current_chunk))
            current_chunk = [word]
            current_len = len(word)
        else:
            current_chunk.append(word)
            current_len += len(word) + 1
    if current_chunk:
        chunks.append(" ".join(current_chunk))
    return chunks

def speak(text):
    global active_process
    if not text.strip():
        return
    
    chunks = split_text(text)
    try:
        for chunk in chunks:
            url = f"https://translate.google.com/translate_tts?ie=UTF-8&tl={VOICE_LOCALE}&client=tw-ob&q=" + urllib.parse.quote(chunk)
            headers = {'User-Agent': 'Mozilla/5.0'}
            req = urllib.request.Request(url, headers=headers)
            try:
                with urllib.request.urlopen(req) as response:
                    audio_data = response.read()
                    active_process = subprocess.Popen(
                        ['mpv', f'--speed={PLAYBACK_SPEED}', f'--af=rubberband=pitch-scale={VOICE_PITCH}', '--no-video', '--really-quiet', '-'],
                        stdin=subprocess.PIPE
                    )
                    active_process.communicate(input=audio_data)
                    active_process = None
            except Exception as e:
                print(f"Error al reproducir fragmento: {e}", file=sys.stderr)
    except KeyboardInterrupt:
        print("\n[Lectura interrumpida por el usuario]")
        if active_process:
            try:
                active_process.terminate()
                active_process.wait(timeout=1)
            except Exception:
                pass
            active_process = None

def clean_markdown(text):
    text = re.sub(r'```[\s\S]*?```', '[Bloque de código omitido]', text)
    text = re.sub(r'`([^`]+)`', r'\1', text)
    text = re.sub(r'\[([^\]]+)\]\([^)]+\)', r'\1', text)
    text = re.sub(r'#+\s+', '', text)
    text = re.sub(r'[*_]', '', text)
    text = re.sub(r'<[^>]+>', '', text)
    return text

def get_latest_log():
    # Ruta donde la IDE guarda los logs de conversación de Antigravity
    home = os.path.expanduser('~')
    logs_pattern = os.path.join(home, ".gemini/antigravity/brain/*/.system_generated/logs/transcript.jsonl")
    files = glob.glob(logs_pattern)
    if not files:
        return None
    return max(files, key=os.path.getmtime)

def main():
    signal.signal(signal.SIGUSR1, sigusr1_handler)
    signal.signal(signal.SIGUSR2, sigusr2_handler)
    
    print("=" * 60)
    print(" SISTEMA DE VOZ AUTOMÁTICA PARA ANTIGRAVITY ".center(60, "="))
    print("=" * 60)
    current_log = get_latest_log()
    if not current_log:
        while not current_log:
            time.sleep(2)
            current_log = get_latest_log()
            
    f = open(current_log, 'r', encoding='utf-8')
    f.seek(0, os.SEEK_END)
    last_check_time = time.time()
    
    try:
        while True:
            if time.time() - last_check_time > 4:
                last_check_time = time.time()
                latest_log = get_latest_log()
                if latest_log and latest_log != current_log:
                    f.close()
                    current_log = latest_log
                    f = open(current_log, 'r', encoding='utf-8')
                    f.seek(0, os.SEEK_END)
            
            line = f.readline()
            if not line:
                time.sleep(0.5)
                continue
                
            try:
                data = json.loads(line)
                if (data.get("source") == "MODEL" and 
                    data.get("type") == "PLANNER_RESPONSE" and 
                    data.get("status") == "DONE"):
                    content = data.get("content")
                    if content:
                        clean_text = clean_markdown(content)
                        speak(clean_text)
            except Exception:
                pass
    except KeyboardInterrupt:
        f.close()

if __name__ == '__main__':
    main()
```

No olvides darles permisos de ejecución:
```bash
chmod +x ~/.local/bin/decir ~/.local/bin/escuchar
```

---

### 2. Configurar atajos en Hyprland
Abre tu archivo de atajos de Hyprland (típicamente `~/.config/hypr/bindings.conf`) y añade estas dos líneas al final:

```hyprlang
# Atajos globales para pausar y reanudar la voz de Antigravity (Super + Fin / Super + Av Pág)
bind = SUPER, End, exec, pkill -SIGUSR1 -f escuchar
bind = SUPER, Page_Down, exec, pkill -SIGUSR2 -f escuchar
```

Recarga la configuración de Hyprland con:
```bash
hyprctl reload
```

---

## 📖 Instrucciones de Uso

* **Para conversar con la IA con voz activa:**
  Abre una terminal y ejecuta `escuchar`. Minimiza esa terminal y úsame normalmente en el chat. 
* **Para pausar el audio temporalmente:** Presiona `Super + Fin`.
* **Para continuar escuchando:** Presiona `Super + Av Pág`.
* **Para saltar la respuesta actual por completo:** Ve a la terminal de `escuchar` y presiona `Ctrl + C` (el script no se cerrará).
* **Para leer cualquier archivo de texto (resúmenes, manuales, etc.):**
  ```bash
  cat manual.txt | decir
  ```
