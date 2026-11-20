# Architecture

```
 Browser (kiosk, any device)                    Server (small Linux box)                       The house
 ---------------------------                    -----------------------                        ---------
 web/app.js     status, buttons, top bar  -->   FastAPI  jarvis/app.py                  -->    Plex, Pi-hole v6
 web/holo.js    3D core (three.js)         poll  |- sources/   nuc, plex, disks,                Home Assistant
 web/fun.js     tap games, guests,         /api  |             pihole, homeassistant,           Govee cloud API
                Ultron, idle clock         /status             govee_cloud                     Bluetooth sensors
 web/sound.js   Web Audio sfx + spoken    <--    |- actions.py  allow-listed commands           systemd, smartctl, snapraid
 web/logic.js   pure, tested logic         WAV   |- voice.py    Piper text to speech
                                                 |- brain.py    Ollama (local LLM)
 Optional tablet mic listener                    |- commands.py Whisper speech to text
 deploy/voice-listener.py  --> /api/command      '- guests.py, ultron.py, ultron_lights.py
                           --> /api/audio-level
```

## The two halves

**The server** (`jarvis/`, Python, FastAPI) gathers data, runs a short list of approved actions, and produces speech. It holds all secrets and all knowledge of the house.

**The panel** (`web/`, plain JavaScript, no build step) is a static page. It polls `/api/status` every couple of seconds, draws the core and the panels, and asks the server for fixed spoken phrases by key. It cannot send arbitrary text to the voice engine or arbitrary commands to the machine.

## Request flow: status

1. The page polls `GET /api/status`.
2. The server reads every source in parallel, each with a deadline; a source that misses its deadline is abandoned rather than waited for, so one slow device never freezes the panel.
3. Slow sources (like disk SMART checks) are wrapped in a cache so they run at most once per TTL (60 s for disks).
4. The whole answer is memoised for about two seconds, so several browsers cost one round of reads.
5. The page compares each source's level (ok / warn / offline) with the last one it saw and plays a sound plus a spoken phrase only on a **change**. If no good answer arrives for ten seconds the page declares the link lost.

## Request flow: a spoken phrase

1. The page decides it wants to say `warn_plex` (or `jv_g_cede_edith`, or any other key).
2. It calls `GET /api/voice/<key>`. The server looks the key up in a fixed table (`voice.phrases()`); unknown keys are refused.
3. The first request synthesises a WAV with Piper and caches it on disk; later requests are instant.
4. The page decodes it with Web Audio and plays it, with an optional treatment for the villains (see [Voice and sound](Voice-and-Sound)).

## Request flow: an AI remark

1. Three taps on the core call `POST /api/quip` with the speaker (`edith`, `friday`, `jocasta`, `ultron`, or nothing for Jarvis).
2. The server builds a prompt from the speaker's persona plus live house facts and asks the local language model for one or two sentences.
3. The reply text is stored under a numeric id and announced in the next status poll, tagged with the speaker's voice.
4. The page asks for `/api/voice/reply/<id>`; the server synthesises that text in the right voice. The browser never supplies the text.

## Request flow: a button press

1. State-changing buttons require a press-and-hold (1.2 s for restarts, 0.45 s for lights); a ring fills while you hold.
2. The page calls `POST /api/action/<name>`. The name must exist in `config.toml` under `[actions.*]` or be an internal action.
3. The runner refuses a state-changing action without an explicit confirm flag, locks exclusive actions so a second press answers "busy", and runs a fixed argument list (no shell).

## Where state lives

- **Server:** status memo, per-source caches, the voice WAV cache on disk, reply texts (in memory), and a rolling AI conversation memory (three turns, three minutes).
- **Browser:** theme, font and button style (localStorage); the current guest AI and an Ultron reign (localStorage, so a reload does not undo them).
- **Nowhere else.** There is no database.
