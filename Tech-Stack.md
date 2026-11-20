# Tech stack: what we used

## Server

| Piece | Used for | Notes |
|---|---|---|
| Python 3 | everything on the server | |
| [FastAPI](https://fastapi.tiangolo.com/) + [Uvicorn](https://www.uvicorn.org/) | HTTP API and static file serving | one small app, `jarvis/app.py` |
| [httpx](https://www.python-httpx.org/) | talking to Pi-hole, Home Assistant, Govee, Plex | |
| [psutil](https://github.com/giampaolo/psutil) | CPU, memory and temperature of the host | |
| [Piper](https://github.com/rhasspy/piper) (`piper-tts`) | local text to speech | several voices, one per character |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) | local speech to text for voice commands | `small.en`, CPU, int8 |
| [Ollama](https://ollama.com/) | local language model for the AI butler | `qwen2.5:3b-instruct` |
| [bleak](https://github.com/hbldh/bleak) | Bluetooth Low Energy | reads Govee H5075 temperature sensors |
| pytest | tests | |

## Panel

| Piece | Used for |
|---|---|
| Plain HTML, CSS and JavaScript | the whole interface, no bundler, no framework |
| [three.js](https://threejs.org/) (MIT) | the 3D holo-core, vendored in `web/vendor/` |
| Web Audio API | synthesised interface sounds, and playing the spoken WAVs with distortion for the villains |
| Canvas | Ultron's lightning and arcs; measuring text to centre the guest name |
| localStorage | remembering theme, font, button style, the current guest and Ultron's reign |
| Fonts (open licence, vendored as woff2) | Chakra Petch (default), Orbitron, Rajdhani, Exo 2, Share Tech Mono |
| Node's built-in test runner | `web/logic.test.js` |

## Services and devices it talks to

- **Plex Media Server**: active streams.
- **Pi-hole v6**: blocked counts, and a timed pause of blocking.
- **Home Assistant**: state of lights and speakers; turning lights on and off; media volume and play/pause.
- **Govee Cloud API**: older Govee lights that have no local network control.
- **Govee H5075 sensors**: room temperature and humidity, read straight from their Bluetooth advertisements.
- **systemd, smartctl, snapraid**: restart services and read disk health, through a narrow sudoers rule.
- **Chrome** in `--kiosk` mode on Wayland: the display.

## Development tools

- **Claude Code** wrote and tested the code in pair-programming sessions. See [How it was built](How-It-Was-Built).
- **Playwright** drove a real browser to check layouts, gestures and animations before anything went to the hardware.
- Git for history, and a deploy script that tars the project to the server over SSH.

## Licences to be aware of

- three.js is MIT. The fonts are open fonts; keep their notices if you redistribute.
- Piper voice models are **not** included; each has its own licence. Download them yourself.
- Marvel character names are used for fan-made personas only.
