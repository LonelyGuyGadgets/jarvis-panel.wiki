# Security model

The panel is designed for a **trusted home network**. It has no login. Read the limits below before exposing it anywhere.

## Principles

1. **The browser asks; the server decides.** The page can request a fixed phrase key, an action name from an allow-list, or a reply by numeric id. It cannot supply text to speak, a command to run, or an entity to control that is not in the config.
2. **The AI can only talk.** The language model's output is a sentence. It has no tools and cannot trigger anything.
3. **Least privilege.** The service user can run only a handful of exact commands as root (see [Hardware and deployment](Hardware-and-Deployment)).
4. **Secrets stay on the server.** Tokens and API keys live in `secrets.toml` (git-ignored, mode 600) and are never sent to the page.

## What is enforced

| Control | Where |
|---|---|
| Host header check: only `bind_host`, `localhost`, `127.0.0.1` and `allowed_hosts` are served | `TrustedHostMiddleware` in `app.py` |
| Voice phrases only from a fixed table; unknown keys are refused | `voice.phrases()`, `/api/voice/{key}` |
| Reply speech only for texts the server itself generated, referenced by id (the last few are kept) | `/api/voice/reply/{id}` |
| The quip speaker is a closed set (`edith`, `friday`, `jocasta`, `ultron`) | request model validation |
| Actions must exist in `config.toml`; state-changing ones need `confirm: true`; run without a shell | `actions.py` |
| Only entities listed in the config can be controlled | `homeassistant.py` |
| Voice commands map onto the same small allow-list; unrecognised speech just goes to the AI for a spoken answer | `commands.py` |
| Narrow sudoers rule | `deploy/sudoers-jarvis` |
| Ultron's light show has a three-minute failsafe so the lights cannot be left blinking | `ultron_lights.py` |

## Honest limits

- **No authentication.** Anyone who can reach the server can read status and trigger the allow-listed actions. `confirm: true` and hold-to-confirm are protection against accidents, not against an attacker.
- **Keep it on the LAN.** Do not port-forward it or expose it to the internet. If you want remote access, put it behind a VPN or an authenticating reverse proxy.
- **Consider isolating it** on a VLAN or firewalling the port to the display device.
- **The AI sees live house facts** (what is on, what is playing) in its prompt. That stays on your network because the model runs locally, but be careful if you point `[brain]` at a hosted model.
- **The listener hears your room.** It only forwards detected speech to your own server, but it is a microphone; treat the device accordingly.

## Things we deliberately did not do

- We did not add browser flags that suppress permission prompts or treat insecure origins as secure.
- We did not let the page choose what to say or run.
- We did not store secrets in the repository, the page, or the example config.

## Reporting a problem

Open an issue on the repository. If it concerns a credential or something exploitable, say so without including the secret itself.
