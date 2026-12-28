# 📀 YouTube to MP3

A small converter that runs on your own computer, with a 3D turntable, chrome speakers and a dancing equaliser.

Paste a link, press **Convert to MP3**, and the file downloads.

> Only download audio you own or have permission to save. YouTube's Terms of Service generally don't allow downloading.

## Contents

- [Before you start](#before-you-start)
- [macOS 13 and newer](#-macos-13-and-newer)
- [macOS 12 Monterey](#-macos-12-monterey)
- [macOS 11 and older](#-macos-11-and-older)
- [Linux](#-linux)
- [Windows](#-windows)
- [Troubleshooting](#troubleshooting)

## Before you start

1. Download this repository (**Code → Download ZIP**) and unzip it.
2. Check that `server.py` and `youtube-to-mp3.html` are in the same folder.
3. Open a terminal in that folder. On macOS or Linux, type `cd ` (with a space), drag the folder onto the terminal window and press Enter.

To find your macOS version, open the Apple menu and choose **About This Mac**.

Don't open the HTML file directly. Always start `server.py`, which opens the page at <http://127.0.0.1:8765>.

## 🍎 macOS 13 and newer

Install [uv](https://docs.astral.sh/uv/) once. It fetches Python for you.

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Then start the converter:

```bash
~/.local/bin/uv run --python 3.13 --with "yt-dlp[default]" --with deno --with imageio-ffmpeg server.py
```

## 🍎 macOS 12 Monterey

Try the **macOS 13 and newer** steps first. uv [doesn't officially support macOS 12](https://docs.astral.sh/uv/reference/policies/platforms/), though it can work. If it fails (for example with a `realpath` error), use the **macOS 11 and older** steps.

## 🍎 macOS 11 and older

These steps are for macOS 10.13 to 11 (and macOS 12 if uv fails). Recent versions of the tools may not run on older Macs.

1. Install **Python 3.13** using the macOS installer from [python.org](https://www.python.org/downloads/macos/).
2. Quit Terminal, reopen it and go back to the project folder.
3. Set up once:

```bash
python3.13 -m venv .venv
.venv/bin/python -m pip install -U pip
.venv/bin/python -m pip install -U "yt-dlp[default]" deno imageio-ffmpeg
```

4. Start the converter:

```bash
source .venv/bin/activate
python server.py
```

## 🐧 Linux

Install uv once:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Start the converter:

```bash
~/.local/bin/uv run --python 3.13 --with "yt-dlp[default]" --with deno --with imageio-ffmpeg server.py
```

## 🪟 Windows

Open the project folder in File Explorer, type `powershell` in the address bar and press Enter.

Install uv once:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Start the converter:

```powershell
& "$HOME\.local\bin\uv.exe" run --python 3.13 --with "yt-dlp[default]" --with deno --with imageio-ffmpeg server.py
```

## Stopping it

Press **Ctrl+C** in the terminal.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| `The page needs to be reloaded` or conversions suddenly fail | Get the latest tools. With uv, add `--refresh` straight after `run`. With `.venv`, run the `pip install -U` line again. |
| `Address already in use` | The converter is already running in another terminal. Close that one. |
| The page is plain, with no 3D scene | Check your internet connection. The 3D library loads from the web. |
| `No such file or directory: server.py` | You're in the wrong folder. See [Before you start](#before-you-start). |

## Built with

[yt-dlp](https://github.com/yt-dlp/yt-dlp) · [FFmpeg](https://ffmpeg.org/) · [Deno](https://deno.com/) · [three.js](https://threejs.org/)
