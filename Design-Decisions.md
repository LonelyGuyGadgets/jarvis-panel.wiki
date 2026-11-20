# Design decisions

Each decision lists what we chose, what we rejected, and why.

## A purely visual centre, not a nicer dashboard

**Chose:** a 3D holo-core in the middle with no text, where each element is data as geometry. **Rejected:** a conventional HUD grid with a big health number.

The first version was a styled HUD with a ring and a number. Feedback was that it still read as a tweaked dashboard. We replaced it with a core made of a particle sphere (breathes with CPU), four gyroscope rings with one satellite per subsystem, a ring of beads (one per light), a ring of diamonds (one per speaker), and a tick dial (lit proportion is overall health). The text moved to side panels. See [The holo-core interface](The-Holo-Core-Interface).

## Plain JavaScript, no build step

**Chose:** hand-written ES modules-free scripts loaded by `index.html`, with three.js vendored. **Rejected:** React or another framework plus a bundler.

The panel is one screen. A build step would add tooling, slow the deploy loop (the deploy is a `tar` over SSH), and make it harder for someone to read the code. All decision logic lives in `web/logic.js` as pure functions with Node tests, so the part worth testing is testable without a browser.

## Everything speaks and thinks locally

**Chose:** Piper for speech, Whisper for recognition, Ollama for the butler, all on the home server. **Rejected:** cloud text to speech and a hosted language model.

Privacy (the prompt contains live facts about the house), no running cost, and no dependency on an internet connection for a wall display. The trade is quality: a 3-billion-parameter model is witty but sometimes odd, which `brain.clean()` mitigates by trimming, stripping markdown and converting times.

## The browser can only ask, never tell

**Chose:** fixed phrase keys, allow-listed action names, and server-generated reply text referenced by id. **Rejected:** letting the page send text to speak or commands to run.

Even on a trusted LAN, a page that can POST arbitrary text to a speech engine or arbitrary argv to a shell is a bad idea. See [Security model](Security-Model).

## The AI can talk but cannot act

**Chose:** the language model only produces a sentence. **Rejected:** letting it call tools.

A clever question should not be able to restart a service or turn off the lights. Actions come from buttons (with hold-to-confirm) or from the voice-command parser, which maps recognised speech onto the same small allow-list.

## Speak on changes, stay silent about the existing state

**Chose:** announcements fire when a source's level changes; on page load existing problems stay quiet. **Rejected:** reading out every warning at each reload.

A panel that nags gets switched off. The first look at the world is silent; everything after is a delta.

## Hold-to-confirm instead of confirmation dialogs

**Chose:** press and hold (1.2 s for restarts, 0.45 s for lights) with a filling ring. **Rejected:** modal "Are you sure?" popups.

On a touch kiosk a dialog is another tap you can make by accident. A hold is deliberate, needs no second screen, and still feels fast for lights.

## Govee cloud for lights Home Assistant cannot reach

**Chose:** call Govee's cloud API for older models with no local control, and Home Assistant for everything else. **Rejected:** replacing the lights.

The cloud path is slower and can report a device offline, so the panel shows "Device is offline" on that button and the Ultron show skips offline lights. The API key lives only in the server's git-ignored `secrets.toml`.

## Temperatures as a quiet line in the top bar

**Chose:** one line of room temperatures between the title and the clock, all in plain white. **Rejected:** a boxed Climate panel, then a separate line under the bar, and amber for low batteries.

Each step was a response to the layout feeling uneven. The box fought the symmetry of the grid, the separate line crowded the header, and a coloured reading looked like a fault when it was only a battery. See [The holo-core interface](The-Holo-Core-Interface).

## 24-hour time everywhere

**Chose:** HH:MM on the clock and in every spoken or AI-written time. The server rewrites any "8:40 PM" from the language model into "20:40", and the persona is told to use 24-hour time.

## Whoever is in control answers

**Chose:** the 3-tap remark is generated in the persona and voice of the AI currently in control (a guest, Ultron, or Jarvis), and the toast just says "THINKING...". **Rejected:** always asking Jarvis.

When a guest has taken over, hearing Jarvis would break the illusion. See [The AI butler and guest AIs](The-AI-Butler-and-Guests).

## Owner name is configuration

The AIs address the owner by name. That name is a `[owner]` setting rather than hard-coded, so anyone can run the panel and be greeted properly. See [Configuration reference](Configuration-Reference).
