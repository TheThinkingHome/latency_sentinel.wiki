Latency Sentinel saves its record to disk, so a restart won't wipe out the clues.

## What Is Kept, and for How Long

- **14 days:** every stall in full, each automation run, each command to a device and each answer from [Device Sentinel](Working-With-Device-Sentinel), and what happened in Home Assistant (restarts, reloads, updates, backups).
- **A year:** each day's totals, such as how long Home Assistant was held up and by which integrations.

The dashboard steps back day by day through the 14 days, or shows the last 24 hours, 7 days or 14 days at once.

## How Often It Writes

**Storage Write Interval** controls how long new stalls stay in memory before being written to disk: 5 minutes by default, from 1 to 20. A longer interval writes less often, which suits slower hardware or a system running from an SD card. A power cut loses only what happened since the last write.

To change it, open the Latency Sentinel page in the sidebar, select **⋮** then **Settings**, and open **Storage**. You'll find it under **Settings > Devices & services > Latency Sentinel > Configure** too.

## Where It Lives

It sits in a `latency_sentinel` folder inside your Home Assistant configuration folder, separate from Home Assistant's own history. Automation runs take up most of the space: a busy house with about 2,400 runs a day uses about 26 MB for 14 days.

Once a week, just after midnight, Latency Sentinel tidies the file. If a busy spell left a fifth of it or more empty, the file shrinks down.

## After a Restart

Everything saved comes right back. Today's counts pick up where they left off, so a midday restart doesn't reset the day.

## If You Go Back to an Older Version

Your history stays intact as far back as 0.0.9. Go back further and the older version can't read the file: it sets the old one aside in the same folder and starts fresh.
