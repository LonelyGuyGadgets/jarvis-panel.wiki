# How it was built

The whole panel was built in a single day of pair-programming between the owner and **Claude Code**. The owner described what they wanted and reacted to what they saw; Claude wrote the code, the tests and the deploy scripts, checked layouts in a real browser, and shipped to the hardware. This page is the honest timeline and the working method.

## Method

- **Test first.** Every behaviour change started with a failing test, then the smallest code to pass it. See [Testing and TDD](Testing-and-TDD).
- **Look at it for real.** Layouts, gestures and animations were verified in a browser driven by Playwright, using a mock-data dev server, before touching the real display.
- **Small deploys.** `deploy/deploy.sh` ships the project to the server in seconds, and the display reloads with one command. Most changes were deployed and seen within minutes.
- **The owner steers by eye and by ear.** Many decisions (spacing, voice character, which name sits where) were made by looking and listening, then adjusting.

## Timeline

### 1. The foundation (morning)

- Configuration and an allow-listed **action runner**.
- A **status model** with sources for the host, Plex and disks, a parallel reader with per-source deadlines, caching for slow reads, and the HTTP API.
- **Pi-hole v6** and **Home Assistant** sources, including a timed Pi-hole pause.
- A first HUD page with hold-to-confirm buttons, deploy files (systemd unit, sudoers rule, kiosk launcher), and a review pass that fixed false positives in the disk check, an implausible temperature sensor, and the link-lost behaviour.

### 2. Making it look like a film (midday)

- Larger type, grouped controls, lit light buttons, then a health ring, then the decision to make the centre **purely visual**.
- The **3D holo-core** (three.js): particle sphere, gyroscope rings with satellites, light and speaker rings, a health dial.
- Ten colour themes, six fonts, several button styles, with tap targets to cycle them. The defaults became glass buttons, Chakra Petch and the "mono" theme.

### 3. Sound and voice (afternoon)

- **Synthesised interface sounds** with Web Audio (no audio files) and **spoken alerts** using a local Piper voice.
- **Voice commands** (tablet microphone, local Whisper, an allow-listed parser).
- The rule that the panel stays silent about problems that already exist at load.

### 4. The fun layer

- A **local AI personality** (Ollama), now-playing with album-tinted core, an audio-reactive core, and an **idle clock** screensaver.
- **Ultron**: a takeover with a tap-to-help tug of war, a distorted voice, glitch effects, five takeover and three rebellion scripts, taunts, and a 50/50 chance he wins and reigns. Hours of voice tuning went into getting the delivery right. See [Ultron takeover and the light show](Ultron-and-the-Lights).
- **Guest AIs**: E.D.I.T.H., F.R.I.D.A.Y. and JOCASTA, each with a voice, colour, script and quips; a tour mode to demo them.
- The Ultron takeover reaches the **real lights**, blinking them red then restoring them.

### 5. Smart-home reach (evening)

- **Govee cloud** lights for models without local control; the Couch Lamp plug and TV Lights.
- **Room climate** from Bluetooth sensors, first as a panel, then a line, finally in the top bar.
- Speaker controls that appear only while a speaker is playing.

### 6. Polish rounds

A long run of small, owner-driven refinements, each deployed and looked at:

- Balanced, centred button rows (10 buttons become 5 plus 5, never 8 plus 2) and smaller bottom buttons clear of the core's tick marks.
- A single, never-wrapping top bar; the guest AI's name sized to the width of the NUC box and centred between the screen top and that box.
- 24-hour time everywhere; labels renamed; temperatures always white.
- Lights return to their previous on/off state and colour after Ultron, verified against the bulbs and retried.
- Bottom buttons sorted alphabetically within each group.
- The 3-tap remark answered by whichever AI is in control.
- **Long-press the core** to send a guest or Ultron away and bring Jarvis back; **six taps** to start the tour.
- The owner's name made a setting so the project could be shared.

### 7. Sharing it

The project was prepared for publication: a sanitised copy with placeholder addresses and device ids, a README, an MIT licence, a single clean commit, and this wiki.

## What it cost to build

About 4,100 lines of code and 247 automated tests in one day. The tests are what made the fast pace safe: each polish round could change layout or behaviour while 210 Python and 37 JavaScript tests confirmed nothing else moved.
