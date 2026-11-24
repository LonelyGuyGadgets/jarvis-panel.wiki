# Docker Stacks

## Layout
- One folder per app, each holding one `compose.yaml`.
- Keep each app's data in its own folder outside the stack folder, so a stack can be rebuilt without touching its data.

## Updating
One small script loops over the stack folders, pulls new images and restarts anything that changed.
Pin apps whose updates can change their database (Immich is one) to a specific release, and update those by hand after reading the release notes.

## Good habits
- Only publish an app's web port where it needs to be reached, and bind it to the server's home network address, not every interface.
- Mount media and libraries read-only when an app does not need to write to them.
- Back up the compose files and app settings, see [[Homelab-Backups]].
- Starting-point compose files are in [`homelab/stacks/<app>/compose.yaml`](https://github.com/LonelyGuyGadgets/jarvis-panel/tree/main/homelab/stacks).
