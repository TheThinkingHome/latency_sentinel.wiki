Latency Sentinel watches Home Assistant itself. It can tell you when Home Assistant was too busy to answer, what it was doing, and how long your automations and commands took on Home Assistant's side.

**A tachometer, not an alarm.** Seeing stalls in Latency Sentinel does not mean Home Assistant is broken. Like a tachometer, the tool reports normal operating speeds alongside trouble. Seeing the needle move is expected; seeing it park near the redline is what requires your attention. [How Latency Sentinel Works](How-Latency-Sentinel-Works) explains what it measures and how a cause is named.

## What It Can Tell You

- **When Home Assistant stopped answering,** for how long, which integration was running, and in plain words why: "reading the data it received", "rendering a template", "starting a process".
- **Which automations ran late,** at which step, what set them off, and what held them up.
- **How long each command spent inside Home Assistant** before it went to the device, and whether a stall held it.
- **The slowdowns that aren't one stall:** work piling up, history falling behind, integrations that update slowly or fail.
- **What else happened at the time:** restarts, reloads, updates and backups, kept beside the stalls.

## What It Cannot Tell You

- **How long the device itself took.** Once a command leaves Home Assistant, the device's time belongs to [Device Sentinel](Working-With-Device-Sentinel). Without it, a device's own time reads "Not timed".
- **Who set off the work it names.** A cause names the integration the loop was in, not always what started it. A template that reacts to an ESPHome sensor is counted under ESPHome. See [How a Cause Is Named](How-Latency-Sentinel-Works#how-a-cause-is-named).
- **Why your network or a hub is slow.** A slow Zigbee mesh, a busy Wi-Fi network or a cloud service shows only as a slow device answer, not a reason.
- **What a command carried.** It keeps only names: the light, the action, the automation. Never a brightness, a colour, a code or a password.
- **What another program on your server was doing.** If something outside Home Assistant slows the whole machine, you'll see Home Assistant's stalls, but not the other program's name.

## How Short a Stall It Notices

Anything a tenth of a second or longer. Most stalls that short go unnoticed. A stall starts to be felt when you press a switch at about a quarter of a second, and almost everyone notices one over a second. The dashboard marks commands and automations a person was waiting for as "felt at a switch" or "felt everywhere", so you can tell which stalls mattered.
