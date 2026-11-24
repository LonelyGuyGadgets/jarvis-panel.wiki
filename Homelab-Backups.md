# Backups

Several layers, from closest to furthest:

1. **Parity:** SnapRAID protects against one failed drive, see [[Homelab-Storage-Pool]].
2. **Media copy:** a large external drive gets a nightly copy of the media.
3. **Important files:** a nightly copy goes to a second device, and changed or deleted files are kept for a while in case of mistakes.
4. **Photos:** the photo library's originals and its database get their own nightly backup to a dedicated drive.
5. **Settings:** compose files and app settings are archived every night.

## Good habits
- Have every backup job send a notification to your phone if it fails.
- Use Uptime Kuma to show when each job last finished.
- Test a restore now and then. A backup you have never restored is a guess.
- Keep at least one copy somewhere other than your house.
