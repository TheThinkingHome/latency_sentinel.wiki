The light took four seconds this morning. Here's how to find out why.

## Note the Time

The closer you are, the easier it is. "About 7:40" is enough.

## Look It Up

1. Open **Latency Sentinel** in the sidebar.
2. If it wasn't today, press **Back** to that day.
3. On **Stalls**, find the time. Stalls are newest first, each with the time it ended and how long it lasted.
4. Then look at **Automations** and **Devices** for the same minute. A command's line links straight to its device and to the automation that sent it, and each tab's Find box narrows it down to one name.

## What You Might Find

- **A stall at that moment.** Home Assistant was busy. The row says which integration and why, for example "U.S. Geological Survey Earthquake Hazards, reading the data it received". If it held your automation or your command, it says so right there too. Press its time, and **Each Step Inside It** shows which template, state or automation took the time. See [Each Step Inside a Stall](Each-Step-Inside-a-Stall).
- **No stall, but the automation was slow.** Open its run on **Automations**. You'll see each stage and the slowest steps. A slow step is usually a wait for a device, a template, or a script it calls.
- **No stall and a fast automation, but the device was slow.** On **Devices**, open the light. The bar splits the command into Home Assistant's part and the device's own time. If the device's part is long, look at the device and its network, not Home Assistant.
- **Something else happened just before.** A restart, a reload, an update or a backup is listed among the stalls, so you can see what changed.

## When It Keeps Happening

Switch the period to the last 7 days. On **Causes**, the integration that holds Home Assistant up most sits at the top. On **When**, a slowdown at the same time each day stands out, such as a backup on the hour.
