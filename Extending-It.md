# Extending it

Always write the failing test first (see [Testing and TDD](Testing-and-TDD)). Paths below are relative to the repository root.

## Add a data source

1. Create `jarvis/sources/<name>.py` with a `read(...)` function returning a `SourceResult` (ok, warn, offline, stale or unconfigured, plus a data dict).
2. Register it in the source table in `jarvis/app.py`; wrap slow reads with `cached(read, ttl=...)`.
3. Add its section to `config.toml`, and any token to `secrets.toml`.
4. Show it: add a panel in `web/index.html` and fill it in `web/app.js`.
5. To have it spoken, add its name to `SPOKEN` in `jarvis/voice.py` and `web/logic.js`. The phrases `warn_<name>`, `offline_<name>` and `ok_<name>` are generated automatically.

## Add a button or action

- A command: add `[actions.<name>]` to `config.toml` with `argv`, and list the exact command in the sudoers rule if it needs root. Then add it to `buttonsFor()` in `web/logic.js`.
- Something that needs code: give it an `internal` handler and register the handler in `create_app`.
- Set `changes_state = true` for anything that changes state, and choose a hold time in `logic.js`.

## Add a light, sensor or speaker

Add it to `[smart_home.lights]`, `[smart_home.speakers]`, `[govee_cloud.lights."..."]` or `[climate.sensors]`. No code change is needed.

## Add a guest AI

1. In `jarvis/guests.py`, add an entry with `name`, `prefix`, `color`, and the line groups `cede`, `hello`, `quips`, `bye`, `back`. Fixed phrases are generated into the voice table automatically.
2. Add a voice model for the prefix under `[voice.models]` in `config.toml`, and a pace entry in `SPEECH_TWEAKS` in `jarvis/voice.py` if you want one.
3. Add a persona to `INTROS` in `jarvis/brain.py`, and the speaker to the allowed set and `VOICE_PREFIX` in `jarvis/app.py`.
4. Add a playback treatment in `web/sound.js` if the voice needs one.

## Add an Ultron script, or more arrival lines

Battles live in `jarvis/lines/ultron_normal.txt` and `ultron_rebel.txt`. Add a block that starts with `== some_id`, then rows of `part speaker: text`, where part is `intro`, `mid`, `jwin` or `uwin` and speaker is `jv` or `u` (2+ intro, 4+ mid, one jwin, one uwin). A guest's arrival lines are one per row in `jarvis/lines/hello_<id>.txt`. `{owner}` is replaced with your name. Keys and phrases are generated for you; if the engine mispronounces a word, spell it phonetically. The files are read by `jarvis/linefiles.py`, which refuses a malformed script at startup.

## Add a theme, font or button style

- Theme: add a name to `THEMES` in `web/app.js` and its colour variables in `web/style.css`.
- Font: add the woff2 file under `web/vendor/fonts`, a `@font-face`, and the name to `FONTS`.
- Button style: add to `BTNS` and a `[data-btn="..."]` rule.

## Ideas we have not built

- Tell the server who is in control so **spoken questions** are answered by the guest or Ultron as well.
- Show the owner's name setting in the voice cache key so changing it regenerates lines automatically.
- A settings page instead of editing TOML.
- Optional authentication and HTTPS for people who want remote access.
- Screenshots and a demo recording in the README.

## Contributing

Issues and pull requests are welcome. Keep changes small, include a test, and describe what you looked at in a browser if the change is visual.
