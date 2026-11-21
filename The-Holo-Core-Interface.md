# The holo-core interface

## Layout

A three-column grid sized roughly `0.73 : 1.6 : 0.73`:

- **Left:** NUC (CPU, RAM, temperature, with bars), Plex (server, streams), Disks (pool, parity, free space).
- **Centre:** the 3D holo-core, with a ring of tick marks around it.
- **Right:** Pi-hole (blocked today, block rate, blocking on or off), Lights (how many are on, and every lit one named), Audio (active speakers).
- **Top bar, one line that never wraps:** the title ("L.A.B. // ONLINE" in the author's setup), room temperatures spread between title and clock, then a 24-hour clock.
- **Bottom:** centred rows of buttons, split into evenly sized lines (the row-balancing logic lives in `logic.js`, `balancedRows`). System buttons first, then lights, then speaker controls that only appear while a speaker is playing. Each group is in alphabetical order.

Boxes are sized to their contents. Anything that is healthy stays calm; a source that is warning or offline changes its colour and the core reacts.

## What the core means

Every part of the core is data as geometry (`web/holo.js`):

| Element | Meaning |
|---|---|
| Particle sphere | breathes with the host's CPU; a scan band sweeps over it |
| Four gyroscope rings | one satellite each: host (octahedron), Plex (tetrahedron), disks (cube), Pi-hole (icosahedron). Orbit speed is activity, colour is state, and trouble makes the satellite swell and pulse |
| Outer tilted ring | one bead per light, glowing when the light is on |
| Second tilted ring | one diamond per speaker; pulses while playing, size follows volume |
| Flat tick dial | the lit proportion is overall health, with a scanner tick sweeping it (see [Reading the tick ring](#reading-the-tick-ring)) |
| Shockwave rings | amber or red pulses leaving the core when something is wrong |

You can drag to spin it; it eases back. While a track plays, the core takes the colour of the album art; with the tablet's microphone listener it pulses to the room's sound.

## Reading the tick ring

The ring of 60 tick marks around the core is an overall health gauge, like a battery bar.

- **How full it is:** every monitored source counts as 1 when healthy, one half when warning, and 0 when offline. Sources that are not configured are left out. The lit share of the ring is the average. With six sources, one in warning lights about 58 of the 60 ticks. The calculation is `health_percent` in `jarvis/status.py`, and the lit count is rounded (`setHealthRing` in `app.js`, the same maths in `holo.js`). Lost link drops it to zero.
- **Colour:** the lit ticks take the core's colour: cyan when healthy, amber for attention, red for critical, or a guest AI's colour during a takeover. The word under the core (SYSTEMS NOMINAL, ATTENTION, CRITICAL) follows the same colour.
- **The sweep:** one extra tick travels round the ring all the time. It is only a scanner animation and carries no meaning.
- **Long ticks:** every fifth tick is slightly longer so the ring reads like a clock face.
- **The arc:** a thin circular arc inside the ring fills to the same percentage.
- **Known warnings count:** a source that stays in warning, such as a disk array with a failing parity disk, keeps the ring a little short of full until it is fixed.

The 3D version (`holo.js`) and a flat SVG version (`app.js`) draw the same gauge; the flat one is what you see when WebGL is unavailable.

## Colour as state

Cyan is healthy, amber is a warning, red is trouble or lost link (`logic.js`: `coreColor`, `stateClass`). If the server has not answered for ten seconds the whole panel goes into a link-lost state instead of showing stale data as fine.

## Themes, fonts, button styles

- **Ten colour themes:** mono, cyan, matrix, violet, ice, magenta, ocean, lime, ember, rose.
- **Six fonts:** Chakra Petch (the default), the system font, Orbitron, Rajdhani, Share Tech Mono, Exo 2.
- **Six button styles:** glass, pill, box, chamfer, bracket, solid. The author settled on glass buttons, Chakra Petch and the mono theme.
- Tap the **title** to cycle the theme, the **clock** to cycle the font, and the status word to cycle the button style. A small toast names the new setting. Choices are saved in the browser.

## Buttons

- Restart-type buttons need a **1.2 second hold**; lights, Pi-hole pause and speaker controls need a **0.45 second hold**; harmless buttons (like a disk check) act on a tap. A ring fills while you hold.
- The Pi-hole button reads "Pause Pihole" and flips to "Enable Pihole" while blocking is paused.
- Light buttons are lit while the light is on. Several lamps can be grouped under one button.
- A button that is mid-hold is never interrupted by a refresh.

## Guest AI header

While a guest AI is in control, the title is replaced by that AI's name (for example F.R.I.D.A.Y.), sized so its width matches the NUC box and centred horizontally over it and vertically between the top of the screen and the box. The font size is computed from the measured text width and the position from the text's actual ink bounds, so it looks centred rather than merely boxed centred. The whole page also takes that AI's colour.

## Idle mode

After two minutes without a touch the panels slide away, the core takes the stage with ripples and a slow dolly, and a large clock and date appear. A touch wakes it; the first touch only wakes the screen and is not treated as a button press. `?idle=5` shortens the delay for testing.

## Responsive behaviour

The layout reflows for narrow screens (button rows drop to two columns), but the design target is a wide tablet or a wall display.
