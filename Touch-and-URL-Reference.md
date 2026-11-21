# Touch, gesture and URL reference

## Taps on the core (the glowing sphere in the middle)

Rapid taps are counted (a 600 ms window between taps; the pattern fires 700 ms after the last tap). The table lives in `logic.js` as `TAP_PATTERNS` and is covered by a test.

| Taps | What happens |
|---|---|
| 3 | **A remark** from whoever is in control (Jarvis, a guest, or Ultron) |
| 4 | **A guest AI** takes over |
| 5 | **Party mode**: the colour themes flash |
| 6 | **The tour**: every AI in turn, then an Ultron fight |
| 7 | **The boot sequence** replays |
| 9 | **Ultron** takes over |
| hold about 1.8 s | **Bring Jarvis back**: ends a guest's stay or Ultron's reign, and cancels a running tour |

Details:

- During an Ultron fight, every tap helps Jarvis; the patterns above are ignored until the fight ends.
- A long-press must be a still finger: moving more than about 12 pixels cancels it.
- Six taps while a guest or Ultron is in control send them away first, then the tour starts.
- A long-press is ignored during the boot sequence and mid-fight.

## Other touch targets

| Tap on | What happens |
|---|---|
| The title | cycles the colour theme (a toast names it) |
| The clock | cycles the font |
| The status word | cycles the button style |
| The speaker icon | mutes or unmutes the voice (remembered per browser) |
| A button | acts, or fills a ring while you hold (see [The holo-core interface](The-Holo-Core-Interface)) |
| Anywhere while idle | wakes the screen (the first touch only wakes) |

## URL parameters

Add these to the panel's address, for testing and demos:

| Parameter | Effect |
|---|---|
| `?guest=edith` (or `friday`, `jocasta`) | start that guest AI |
| `?tour` | clear any saved guest or reign, then run the tour |
| `?ultron` | start an Ultron takeover |
| `?reign` | start as if Ultron already reigns |
| `?idle=5` | go idle after 5 seconds of no touch |
| `?noboot` | skip the boot sequence |
| `?theme=ember` | choose a theme |

Parameters combine, for example `?noboot&guest=friday`.

## HTTP API (server)

| Endpoint | Purpose |
|---|---|
| `GET /api/status` | everything the page draws |
| `POST /api/action/{name}` | run an allow-listed action |
| `GET /api/voice/{key}` | WAV of a fixed phrase |
| `GET /api/voice/reply/{id}` | WAV of a stored AI reply |
| `POST /api/quip` | ask the AI for a remark (optional speaker) |
| `POST /api/command` | a transcribed voice command |
| `POST /api/control` | the panel reports which AI is in control |
| `POST /api/briefing` | speak the status briefing |
| `POST/GET /api/audio-level` | room sound level for the pulsing core |
| `GET /api/guests/scripts`, `GET /api/ultron/scripts` | the fixed scripts for the page |
| `POST /api/ultron/lights` | start or stop the light show |
| `GET /api/art/{speaker}` | album art for the core's tint |
