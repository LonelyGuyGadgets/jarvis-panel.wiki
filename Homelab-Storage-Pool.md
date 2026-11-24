# Storage Pool (SnapRAID + mergerfs)

## The idea
- Most of the drives hold data. Each is formatted on its own, so any single drive can be read in another computer.
- **mergerfs** joins the data drives into one folder, so every app sees a single library.
- One drive holds **SnapRAID** parity. If any one data drive dies, its files can be rebuilt from the rest.

## How to build it
1. Format each data drive and mount it in its own folder.
2. Install mergerfs and combine those folders into one pool folder.
3. Install SnapRAID, point it at the data drives and the parity drive, and keep its content files on more than one drive.
4. Schedule a regular parity sync, for example once a night.

## Things to know
- This is not RAID. If a drive fails, you only lose what was on that drive, and you can rebuild it.
- Parity is not a backup. A deleted file is only recoverable until the next sync, so keep a second copy, see [[Homelab-Backups]].
- Give media apps read-only access to the pool when they only need to read.
