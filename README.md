# Friday Personal AI

A local Windows assistant with a Chrome interface, Ollama chat, voice input and speech,
website shortcuts, private notes, and a media studio for stylized PNG images and silent WebM videos.

## Requirements

- Windows with Python 3 available as `python`
- Google Chrome
- Ollama available as `ollama`
- Windows speech recognition and an installed speech voice for voice features

## Start

1. Install Ollama from https://ollama.com/download/windows
2. Run `setup-friday.cmd` to download Llama 3.2.
3. Run `start-friday.cmd` to open Friday in Chrome.

Friday runs at http://127.0.0.1:8765. Type a message or use Listen.
Choose Create image or video to open Media Studio. Studio uses procedural canvas
illustration with local AI scene planning. Videos are silent WebM files.
Notes are saved locally in friday-notes.txt and excluded from Git.

## Files

- friday.py runs the local web app and connects to Ollama.
- friday_sites.py opens website shortcuts in Chrome.
- friday_media.py plans scene type and colors.
- friday_speech.py and friday-speak.ps1 provide Windows speech.
- friday-listen.ps1 handles Windows speech recognition.
- friday-studio.html contains the drawing and recording interface.
