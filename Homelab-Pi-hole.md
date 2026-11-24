# Pi-hole

Pi-hole blocks ads and trackers for every device in the house. It runs on its own Raspberry Pi, separate from the main server.

## How to set it up
1. Install Raspberry Pi OS Lite on a good quality, high-endurance microSD card.
2. Install Pi-hole with its official installer and choose a few block lists.
3. Point your router's DNS setting at the Pi-hole, or set it on each device.
4. To keep blocking ads away from home, add it as the DNS server in Tailscale, see [[Homelab-Remote-Access]].

## Extras
- A small LED strip on the Pi can flash for allowed and blocked requests.
- Use SSH keys instead of passwords, turn on automatic security updates, and only allow your own devices to reach it.
- Export a Pi-hole backup from its settings page before you change anything.
