# Homelab Overview

One small, quiet computer runs everything.

## Hardware
- **Server:** a mini PC with a recent Intel processor (its built-in graphics handle video conversion), 16 GB of memory and a solid state drive, running Ubuntu.
- **Storage:** a multi-bay drive enclosure attached to the server, with several large hard drives, see [[Homelab-Storage-Pool]].
- **Backup drives:** a couple of external USB drives, see [[Homelab-Backups]].
- **Ad blocking:** a Raspberry Pi running Pi-hole, see [[Homelab-Pi-hole]].
- **Screen:** an old tablet that shows the Jarvis panel full screen.

## Services
| Service | What it does | How it runs |
|---|---|---|
| Plex | movies and TV | normal package |
| Immich | photo library | Docker |
| Navidrome | music streaming | Docker |
| Calibre-Web | ebooks | Docker |
| Home Assistant | smart home | Docker |
| Uptime Kuma | watches everything | Docker |
| Homepage | one dashboard for all of it | Docker |
| Ollama | small local AI model | Docker |

See [[Homelab-Docker-Stacks]] for how the apps are organized.

## Smart home
Home Assistant talks to some Govee lights, a soundbar, and a wireless speaker.
