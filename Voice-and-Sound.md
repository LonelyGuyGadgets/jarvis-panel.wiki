# Voice and sound

## Interface sounds

`web/sound.js` synthesises every effect with the Web Audio API: boot, ok, warning, alarm, tap, surge, victory and more. There are no audio files to ship. Failures are silent by design: no audio hardware, blocked autoplay or a missing voice must never break the panel. The kiosk is launched with `--autoplay-policy=no-user-gesture-required` so sound works without a first tap.

## Spoken alerts

The server speaks with **Piper**, a fast local neural text to speech engine.

- The browser asks for a **fixed key** such as `warn_plex`, `offline_nuc`, `ok_pihole`, `online`, or a greeting like `good_evening`.
- `voice.phrases()` is the whole vocabulary. A key that is not in it is refused, so the page can never make the server speak arbitrary text.
- Each phrase is synthesised once and cached as a WAV on disk. First use costs a second or two; every later play is instant.
- Phrases are spoken only when a source's level **changes**, never for problems that existed at page load.
- Spoken text is deliberately not shown on screen.

## Voices

Each character has its own Piper voice model, set in `config.toml` under `[voice]` and `[voice.models]`. The keys carry a prefix that picks the voice:

| Prefix | Speaker | Voice character |
|---|---|---|
| `jv_` | J.A.R.V.I.S. | a calm British male voice (the default model) |
| `e_` | E.D.I.T.H. | an American female voice, spoken a little faster, played slightly higher |
| `f_` | F.R.I.D.A.Y. | a British female voice, spoken a little slower, played slightly slower |
| `jo_` | JOCASTA | a cool female voice, slightly slowed and lightly distorted with a low layer |
| `u_` | Ultron | the default voice made menacing in the browser (see below) |

Speech pace is tuned on the server with Piper's length scale (`SPEECH_TWEAKS` in `voice.py`), and treatments are applied in the browser (`sound.js`).

## The Ultron voice

Getting Ultron to sound right took the most iteration. The final recipe is a browser treatment on a normal voice: slowed playback, waveshaper clipping for a hard electronic edge, and a second, lower-pitched copy mixed underneath. Along the way we tried a ring modulator, a deeper dedicated model, faster and slower delivery, and a phonetic respelling so the engine pronounces the name with a long drawn vowel. The lesson: pronounce first, then process; and always ask "how does it sound?" after each tweak, because numbers do not tell you.

A server option, `ultron_model`, lets you give him a dedicated deeper model if you prefer.

## Spoken AI replies

The AI's off-the-cuff remarks are not in the fixed table. The server stores the reply text under a numeric id and tags the status update with the speaker's voice prefix. The page requests `reply:<id>:<voice>`, which becomes `GET /api/voice/reply/<id>`; the server synthesises that stored text with the right voice. The voice tag matters for muting: while a guest or Ultron is in control Jarvis is muted, but their own replies are not. See [The AI butler and guest AIs](The-AI-Butler-and-Guests).

## Voice commands (optional)

A small listener (`deploy/voice-listener.py`) runs on the display device, listens on its microphone, cuts out each spoken phrase and posts it to `/api/command`. The server transcribes it locally with Whisper (`small.en`, CPU, int8) and a parser maps it onto a **small fixed set** of existing actions: lights on or off by name, speaker volume and play or pause, pausing Pi-hole, a status question. Anything else goes to the AI butler for a spoken answer. It is deliberately modest, since the author already has a smart speaker for lights.

Voice commands also include:

- **Hand-over:** "Jarvis, let me talk to EDITH" (or FRIDAY, JOCASTA, Ultron, or Jarvis to bring him back). The server records who is in control and the page does the staging. See [The AI butler and guest AIs](The-AI-Butler-and-Guests).
- **Mute:** "Jarvis, mute", "be quiet", "shush", "turn the sound off" and "Jarvis, unmute" / "sound on". Every open panel applies it to itself. Phrases about the room speakers or music ("mute the speakers", "turn the volume down") are left for the speaker commands.
- **Wake word:** "Jarvis", or the name of the AI currently in control. Answers come back in that AI's voice.

## The mute button

The top bar has a small speaker icon. Tap it to mute the voice and sound effects (it turns red with a cross) and tap again to bring them back. The choice is stored per browser, so you can mute a laptop tab without touching the wall display.

## The boot briefing

After the power-up greeting the page asks `POST /api/briefing`. `jarvis/briefing.py` builds a plain-text rundown from live status (problems first, then one short clause per healthy system, or "All systems nominal") and publishes it as a spoken reply in Jarvis's voice. It does not use the LLM, it has a 20 second repeat guard, and it is skipped in tour mode or when no voice is configured.

The listener also posts raw sound levels to `/api/audio-level`, which is what makes the core pulse to the room.

## Setup tips

- Install Piper and download the voice models yourself; point `[voice]` at them.
- If you change the owner name, delete the `voice-cache` folder so the lines are regenerated.
- If a voice sounds wrong, check the length scale and the treatment before swapping models.
