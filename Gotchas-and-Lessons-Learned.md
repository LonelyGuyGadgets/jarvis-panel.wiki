# Gotchas and lessons learned

Things that bit us, so they do not bite you.

## Display and kiosk

- **Autoplay.** Browsers block sound until a gesture. The kiosk needs `--autoplay-policy=no-user-gesture-required`, or the first spoken alert is lost.
- **Wayland.** Chrome over SSH needs `--ozone-platform=wayland` plus the right `XDG_RUNTIME_DIR` and `WAYLAND_DISPLAY`, and no stray `DISPLAY`.
- **A saved state can hide a feature.** A guest AI or an Ultron reign is stored in the browser so a reload does not undo it. That is correct, but it once made the tour appear not to run because a saved guest was still active. The tour now clears saved state and waits for the boot screen to finish.
- **First touch wakes the screen.** In idle mode the first touch must not also press whatever is under the finger.

## Layout

- **Centre by ink, not by box.** Text boxes include space above and below the glyphs, so a name that is mathematically centred looks off. We measure the real ink bounds with a canvas and offset the text by the difference (and wait for web fonts to load first).
- **Row balancing beats row filling.** Ten buttons with eight per row gave 8 plus 2. Splitting into the fewest rows and spreading evenly gives 5 plus 5.
- **One line, never wrap.** A crowded top bar breaks easily; give the middle item a flexible, clipped width and keep fixed items from shrinking.
- **A ring needs breathing room.** Buttons that touch the core's tick marks look cluttered; we capped the core's height and shrank the buttons rather than overlapping.

## Voice

- **Pronounce first, then process.** Ultron's name needed a phonetic respelling before any effect would sound right.
- **Judge by ear.** Voice effects that look reasonable as numbers can sound wrong. Ask "how does it sound?" after each change.
- **Cache keys matter.** Phrases are cached by key. If you change a spoken line or the owner name, delete the cache so it is regenerated.
- **Language models love 12-hour times.** Tell the model to use 24-hour time and also rewrite its output; do both.
- **Mute rules need the speaker.** Muting Jarvis during a guest stay must not also mute the guest's own AI replies, which is why replies carry their voice in their key.

## Lights

- **Do not leave the house red.** Snapshot before the show, restore afterwards, and set a hard failsafe.
- **Home Assistant's state is what it asked for, not what the bulb did.** Our first restore sent "white" then "off" back to back; Home Assistant showed every light off, and its next poll 23 seconds later found them all still on. Space commands out, then verify against the bulbs after the next poll and retry.
- **Cloud lights are different.** Govee's cloud is slower, rate limited and may say a device is offline. Blink them on a slower beat and skip offline ones.
- **Lights that were off should end off**, but with a sensible colour so the next "on" is not red.

## Data

- **Do not announce what already exists.** Speak on changes only; the first look after page load is silent.
- **Reject implausible readings.** A bogus temperature sensor value and a SMART line that looked like a failure both needed explicit handling.
- **Deadlines on everything.** A source that hangs must not freeze the whole status.

## Process

- **Write the test that fails first**, including for layout helpers.
- **Look at it.** Tests did not catch an uncentred name or a button touching a ring; a real browser did.
- **Make personal details configuration.** The owner's name was hard-coded in about fifty lines until we wanted to share the project.
- **Never commit secrets or real device identifiers.** Before publishing, scan for addresses, usernames and device ids, and replace them with placeholders.
