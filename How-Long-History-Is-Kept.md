Latency Sentinel keeps its record on disk, so a restart doesn't erase the clues.

## What Is Kept, and for How Long

- **14 days:** every stall in full, every automation run, every command to a device and every answer from [Device Sentinel](Working-With-Device-Sentinel), and what happened in Home Assistant (restarts, reloads, updates, backups).
- **A year:** each day's totals, such as how long Home Assistant was held up and by which integrations.

The dashboard steps back day by day through the 14 days, or shows the last 24 hours, 7 days or 14 days at once.

## How Often It Writes

**Storage Write Interval** is how long new stalls are held in memory before they are written to disk: 5 minutes by default, from 1 to 20. A longer interval writes less often, which suits slower hardware or a system that runs from an SD card. A power cut loses only what happened since the last write.

To change it, open the Latency Sentinel page in the sidebar, select **⋮** then **Settings**, and open **Storage**. It is also under **Settings > Devices & services > Latency Sentinel > Configure**.

## Where It Lives

In a `latency_sentinel` folder inside your Home Assistant configuration folder, apart from Home Assistant's own history. Most of it is automation runs: a busy house with about 2,400 runs a day uses about 26 MB for 14 days.

Once a week, just after midnight, Latency Sentinel tidies the file. If a busy spell has left a fifth of it or more empty, the file is made smaller.

## After a Restart

Everything kept comes back. Today's counts carry on from where they were, so a restart in the middle of the day doesn't start the day again.

## If You Go Back to an Older Version

Your history is kept, as far back as 0.0.9. Go back further and the older version can't read the file: it sets it aside in the same folder and starts a new one.
