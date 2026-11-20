# Hardware and deployment

## What it runs on

| Role | What we used | Notes |
|---|---|---|
| **Server** | a small Intel NUC mini PC running Ubuntu | runs the panel service, Home Assistant, Pi-hole, Plex, Piper, Whisper and Ollama; comfortably handles a 3B-parameter model on CPU for short replies |
| **Display** | a Microsoft Surface tablet running Ubuntu 24.04 | Chrome in kiosk mode on Wayland, touch enabled, built-in microphone for the optional listener |
| **Development machine** | a Windows PC | edits code, runs tests and a mock-data preview, deploys over SSH |

Any server that runs Python and any device with a modern browser will do. The only hard requirement for the display is WebGL (for the 3D core) and Web Audio.

## Deploying the server

`deploy/deploy.sh` copies the project to the server and builds its Python environment:

```bash
tar czf - --exclude='__pycache__' jarvis web config.toml run.py requirements.txt \
  | ssh <server> 'mkdir -p ~/jarvis && tar xzf - -C ~/jarvis'
ssh <server> 'cd ~/jarvis && { [ -d .venv ] || python3 -m venv .venv; } && .venv/bin/pip install -q -r requirements.txt'
```

It never touches `secrets.toml` on the server. After a change to Python or `config.toml`, restart the service; a change to `web/` only needs the display to reload.

### The systemd service (`deploy/jarvis.service`)

Runs `run.py` as your user, restarts on failure, and starts after the network and Plex. Replace `YOUR_USER` and the paths.

### The sudoers rule (`deploy/sudoers-jarvis`)

The service user may run **exactly** these commands as root without a password, and nothing else: restart Plex, restart Samba, `snapraid sync`, `snapraid status`, and `smartctl -H -A` on the listed disks. Validate before installing:

```bash
sudo visudo -cf deploy/sudoers-jarvis && sudo install -m 440 deploy/sudoers-jarvis /etc/sudoers.d/jarvis
```

## Setting up the display

`deploy/surface-setup.sh` (run on the display device) installs an autostart entry and stops the screen from locking or sleeping while plugged in. The kiosk entry waits until the server answers, then launches Chrome with:

- `--kiosk`: full screen, no UI,
- `--autoplay-policy=no-user-gesture-required`: sound without a first tap,
- `--touch-events=enabled`, `--overscroll-history-navigation=0`, `--disable-pinch`: touch behaves like an appliance, not a web page,
- `--noerrdialogs --disable-infobars`: nothing pops over the panel.

On a Wayland desktop also pass `--ozone-platform=wayland`, and give the launching process the user's `XDG_RUNTIME_DIR` and `WAYLAND_DISPLAY` if you start it over SSH. Enable auto-login so a power cut recovers by itself.

**Do not** add flags that bypass browser safety prompts or treat insecure origins as secure. The panel does not need them. Microphone access for the listener is handled by the listener, not the page.

## The optional listener (`deploy/voice-listener.py`)

Runs on the display device as a user service (`deploy/jarvis-voice.service`). It listens on the microphone, detects speech by comparing the sound level with a rolling noise floor, cuts out each phrase and posts it to the server. Two environment variables tune it for the room: `JARVIS_TRIGGER_X` (raise it if it fires on noise) and `JARVIS_MIN_RMS`.

## Home Assistant

`deploy/homeassistant-compose.yml` is a minimal Docker Compose file for running Home Assistant on the server. The panel needs a long-lived access token from it, stored in `secrets.toml`.

## Mock preview on your own computer

`dev_server.py` serves the panel with fake data on `127.0.0.1:8099` so you can work on the design without any hardware. It has mock lights, speakers, climate readings and a now-playing track. Restart it after changing Python.

```bash
python dev_server.py     # then open http://127.0.0.1:8099/?noboot
```
