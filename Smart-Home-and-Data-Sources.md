# Smart home and data sources

Every source is a small module in `jarvis/sources/` that returns a `SourceResult` (a state of ok, warn, offline, stale or unconfigured, plus data). The status endpoint reads them in parallel, each with a deadline, and a source that is not configured simply reports `unconfigured`.

## Host (`nuc.py`)

CPU, memory and temperature of the server using `psutil`. An implausible temperature sensor reading (an early bug) is rejected rather than shown.

## Plex (`plex.py`)

Whether the server is up and how many streams are active right now.

## Disks (`disks.py`)

Reads SMART health with `smartctl` for each device listed under `[disks]`, and free space for the pool. Reads are slow, so the source is cached for 60 seconds. A SMART "failing" header is parsed carefully (an early false positive on a similarly worded line was fixed in the review pass). The panel stays silent about disk problems that already existed at page load and speaks only when something changes.

## Pi-hole v6 (`pihole.py`)

Blocked-today count, block rate and whether blocking is on. A timed pause is available as an action; the button flips to "Enable Pihole" while paused and Pi-hole resumes by itself when the timer ends.

## Home Assistant (`homeassistant.py`)

Reads the state of the lights and speakers you list under `[smart_home.lights]` and `[smart_home.speakers]`, and calls a handful of services (turn on, turn off, volume up and down, play or pause). **Only entities listed in the config can ever be controlled from the panel.** A compose file for running Home Assistant is in `deploy/`.

Several lamps can be grouped under one button by listing more than one entity for a name (the "Floor Lamps" button controls two).

## Govee cloud (`govee_cloud.py`)

Some older Govee models have no local network control and cannot be reached by Home Assistant's local integration. For those, the server calls Govee's **cloud API** using an API key kept in `secrets.toml`. Each light is configured by name with its model (`sku`) and device id, and a smart plug can be marked `color = false` so effects only blink it.

Caveats: the cloud is slower, rate limited and can report a device offline. The panel shows "Device is offline" for that button, and the Ultron show skips offline lights.

## Room climate (`climate.py`)

Govee H5075 sensors broadcast temperature and humidity over Bluetooth Low Energy. The server listens with `bleak`, decodes the advertisement, and stores the latest reading per sensor address listed under `[climate.sensors]`. A reading that is too old is not shown as current. The panel displays each room's temperature and humidity on one line in the top bar.

## Speakers and now playing

Speaker state comes from Home Assistant. Speaker buttons (volume down, play/pause, volume up) only appear while that speaker is actually playing. While something plays, the title and artist are available to the AI butler, and the core takes a colour from the album art (`/api/art/<speaker>` proxies the artwork).

## The action runner (`actions.py`)

All buttons funnel through an allow-listed runner. Actions are defined in `config.toml`:

```toml
[actions.restart_plex]
argv = ["sudo", "-n", "systemctl", "restart", "plexmediaserver"]
changes_state = true
```

The runner refuses unknown names, refuses any state-changing action unless the request carries `confirm: true`, takes a per-action lock for exclusive actions (a second press while one is running answers "busy"), and executes the argument list directly with no shell. Internal actions (Pi-hole pause and resume, lights, speaker control) are handled in code rather than by a command. See [Security model](Security-Model).
