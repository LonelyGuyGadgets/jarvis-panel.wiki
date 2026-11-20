# Configuration reference

Two files configure the server:

- `config.toml`: devices, actions, voices. Safe to share; it holds no secrets.
- `secrets.toml`: tokens and passwords. **Never commit it** (it is git-ignored). Copy `secrets.example.toml`, fill it in, and `chmod 600` it on the server.

## Top level

| Key | Meaning |
|---|---|
| `bind_host` | address the server listens on (your server's LAN address) |
| `port` | port, 8088 by default |
| `allowed_hosts` | extra `Host` header values to accept, besides `bind_host`, `localhost` and `127.0.0.1` |

## `[owner]`

| Key | Meaning |
|---|---|
| `name` | what the AIs call you in speech and replies (default "Boss"). Delete the `voice-cache` folder after changing it so lines are re-spoken |

## `[actions.<name>]`

Every button that changes something is an action.

| Key | Meaning |
|---|---|
| `argv` | the command as a list, run without a shell |
| `internal` | instead of a command, the name of a built-in handler (for example Pi-hole pause) |
| `changes_state` | the request must carry `confirm: true` |
| `exclusive` | only one at a time; a second press answers "busy" |

```toml
[actions.restart_plex]
argv = ["sudo", "-n", "systemctl", "restart", "plexmediaserver"]
changes_state = true
```

## Services

| Section | Keys |
|---|---|
| `[plex]` | `url` (the token is in `secrets.toml`) |
| `[pihole]` | `url` (password in `secrets.toml`) |
| `[homeassistant]` | `url` (long-lived token in `secrets.toml`) |
| `[disks]` | `label = "device"` for each disk to check, for example `tb1 = "sda"` |
| `[disk_pool]` | `path` of the pool whose free space to show |

## Smart home

| Section | Meaning |
|---|---|
| `[smart_home.lights]` | `"Button name" = "light.entity_id"`, or a list of entity ids to group several lamps under one button. **Only listed entities can be controlled** |
| `[smart_home.scenes]` | scenes you want to expose |
| `[smart_home.speakers]` | speakers to read and control |
| `[govee_cloud.lights."Name"]` | `sku` (model) and `device` (id) for Govee cloud lights; `color = false` for a plug that cannot show colour |
| `[climate.sensors]` | `"Room" = "BLUETOOTH-ADDRESS"` for each Govee H5075 sensor |

## Voice

| Section | Keys |
|---|---|
| `[voice]` | `model` (default Piper voice file), `piper` (the Piper executable), `cache_dir` (where the WAVs are cached), `ultron_model` (optional dedicated model) |
| `[voice.models]` | voice prefix to model file: `e_` (E.D.I.T.H.), `f_` (F.R.I.D.A.Y.), `jo_` (JOCASTA) |
| `[voice_commands]` | `enabled`, `model` (Whisper model, for example `small.en`) |

## AI brain

| Section | Keys |
|---|---|
| `[brain]` | `enabled`, `url` (Ollama chat endpoint), `model` |

## `secrets.toml`

```toml
[plex]
token = ""

[pihole]
password = ""

[homeassistant]
token = ""

[govee]
api_key = ""   # only if you use the Govee cloud lights
```

Keep tokens out of chat logs, screenshots and commits. If one leaks, rotate it.
