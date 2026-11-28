# antigravity-voice

Python text-to-speech daemon and CLI utility for Linux with global Hyprland pause/resume keybindings. Streams speech directly to `mpv` without temporary audio files.

## Components

- `escuchar` — Background daemon that tails the latest local `transcript.jsonl` conversation log, strips Markdown/code blocks, splits text into chunks, and streams TTS audio to `mpv`.
- `decir` — Standalone CLI reader for arbitrary text arguments or `stdin`.

## Requirements

```bash
sudo pacman -S curl mpv python
```

*(Uses `mpv`'s `rubberband` audio filter for pitch control.)*

## Installation

Install the scripts to `~/.local/bin/`:

```bash
git clone https://github.com/matiaheduardopozas-cell/antigravity-voice.git
cd antigravity-voice
install -Dm755 decir escuchar ~/.local/bin/
```

## Hyprland Keybindings

Add to `~/.config/hypr/bindings.conf` and run `hyprctl reload`:

```hyprlang
bind = SUPER, End, exec, pkill -SIGUSR1 -f escuchar
bind = SUPER, Page_Down, exec, pkill -SIGUSR2 -f escuchar
```

`SIGUSR1` / `SIGUSR2` forward `SIGSTOP` / `SIGCONT` to the active `mpv` process.

## Usage

- **Live daemon:** Run `escuchar` in a terminal session.
- **Pause / Resume:** `Super + End` / `Super + Page_Down`.
- **Skip current reply:** Press `Ctrl+C` in the `escuchar` terminal (the daemon stays running).
- **Read from CLI or pipe:**
  ```bash
  decir "Build completed."
  cat notes.txt | decir
  ```
