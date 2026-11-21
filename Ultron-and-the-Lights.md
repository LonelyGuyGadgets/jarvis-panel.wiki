# Ultron takeover and the light show

The villain of the piece. It is the most elaborate easter egg and shows how the browser, the server and the real lights cooperate.

## The takeover

Ultron can appear randomly (about a 1-in-300 chance per minute in daytime when everything is healthy, and more often while he already reigns) or on demand with nine taps or `?ultron`.

Each takeover is a **fixed script** from `jarvis/ultron.py`. A script has four parts, each a list of lines spoken by Jarvis (`jv`) or Ultron (`u`):

- **intro**: the warning and Ultron's greeting,
- **mid**: the exchange while the fight is on,
- **jwin**: what is said if Jarvis wins,
- **uwin**: what is said if Ultron wins.

There are **five takeover scripts** and **three rebellion scripts** (used when Ultron already rules and Jarvis tries to take the house back), plus a set of taunts Ultron delivers now and then during a reign. Every line is a fixed phrase in the voice table, so the browser can only ask for them by key.

## The fight: a tug of war

`logic.js` models it as a tug of war (`makeFight`): `control` is Jarvis's share from 0 to 1, starting at 0.2.

- Every tap on the core adds to Jarvis's share.
- Time pushes it up or down depending on how strong Ultron rolled for this fight: half of fights favour Jarvis on their own, half favour Ultron, so tapping can still win an uphill fight (`fightOdds`).
- Random "surges" knock Jarvis back.
- Reaching 1 means Jarvis wins; reaching 0 means Ultron wins.

On screen: a full-screen red takeover with a centred bar, random screen tearing and glitches, lightning bolts that fork and fly sparks, and Ultron's distorted voice. When Jarvis wins there is a victory effect and his line; when Ultron wins the screen surges and he speaks.

## Reigning

When Ultron wins he **reigns** until the next battle: the panel stays red, Jarvis is muted, the screen keeps glitching now and then, and Ultron taunts at random. The reign is saved in the browser, so a reload does not undo it. A rebellion fight can start by itself (the chance is higher during a reign). You can also end a reign by **long-pressing the core**.

While he reigns, his name appears in red, flickering, where a guest's name would be, and the title is hidden.

### Asking for him

Saying "Jarvis, let me talk to Ultron" is not a fight: Jarvis hands over, Ultron arrives, and he reigns without any light show, so the room lights are not touched (red room lights belong only to a real fight). An Ultron you asked for is never challenged by a random rebellion. Ask for another AI or Jarvis and he says a short goodbye and leaves.

### Scripts

The battles are plain text in `jarvis/lines/ultron_normal.txt` (20 scripts) and `jarvis/lines/ultron_rebel.txt` (10 scripts, used when he already reigns). One is picked at random, never the same twice in a row.

## The light show (`jarvis/ultron_lights.py`)

When a takeover starts, the browser asks the server to run the show (`POST /api/ultron/lights`):

1. **Snapshot** every configured light (power, brightness, colour or colour temperature). Home Assistant reports no colour for a light that is off, so the panel remembers the colour each light last showed while lit (learned from its regular status polls) and uses that.
2. **Red and blinking**: all lights go red and blink, Home Assistant lights once a second, Govee cloud lights on a slower beat (the cloud API is rate limited). Lights with no colour, like a smart plug, just blink on and off. Offline lights are skipped.
3. **Restore** when the show stops: every light is put back to how it was, on or off, in its own colour and brightness.

Safety features, because a blinking house is only funny for a while:

- **Failsafe:** the show stops by itself after three minutes.
- **Spaced out, then checked.** Govee bulbs drop a command that arrives right behind another, and Home Assistant shows the state it *asked for* until its next poll of the bulb (about 20-30 seconds later). So the restore sends each light its colour first, waits, then switches off the ones that were off. About 35 seconds later, after Home Assistant has re-read the bulbs, it compares every light with its snapshot and resends anything still wrong, up to three rounds. Govee cloud lights get the same check, since a restore that runs into the rate limit can half-land.
- **Never left red:** lights that were off get their remembered colour before they are switched off, so their next "on" is theirs, not Ultron's. A light whose colour was never seen comes back white (4000 K). A light that really was red before the show comes back red.
- **A new attack during the checks** cancels them and reuses the original snapshot, so the next show still restores the real "before".

## Related files

- `jarvis/ultron.py`: scripts and taunts.
- `jarvis/ultron_lights.py`: the light show and restoration.
- `web/fun.js`: the fight, the effects, reigning and taunts.
- `web/logic.js`: the tug-of-war model and its odds, fully unit tested.
- `web/sound.js`: the Ultron voice treatment (see [Voice and sound](Voice-and-Sound)).
