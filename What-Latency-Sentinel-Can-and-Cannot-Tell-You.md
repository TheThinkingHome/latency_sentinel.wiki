Latency Sentinel watches Home Assistant itself. It tells you when Home Assistant was too busy to answer, what it was working on, and how long your automations and commands spent on Home Assistant's side.

**A tachometer, not an alarm.** Seeing stalls doesn't mean Home Assistant is broken. Like a tachometer, it shows normal running alongside trouble. Watching the needle move is expected; seeing it parked near the redline is what needs a look. [How Latency Sentinel Works](How-Latency-Sentinel-Works) explains what it measures and how a cause gets named.

## What It Can Tell You

- **When Home Assistant stopped answering,** for how long, which integration was running, and in plain words why: "reading the data it received", "rendering a template", "starting a process".
- **Which automations ran late,** at which step, what set them off, and what held them up.
- **How long each command spent inside Home Assistant** before heading to the device, and whether a stall held it.
- **The slowdowns that aren't one stall:** work piling up, history falling behind, and integrations that update slowly or fail.
- **What else happened at the time:** restarts, reloads, updates, and backups, logged right beside the stalls.

## What It Cannot Tell You

- **How long the device itself took.** Once a command leaves Home Assistant, the device's time belongs to [Device Sentinel](Working-With-Device-Sentinel). Without it, a device's own time reads "Not timed".
- **Who set off the work it names.** A cause names the integration the loop was in, not always what triggered it. A template reacting to an ESPHome sensor gets counted under ESPHome. See [How a Cause Is Named](How-Latency-Sentinel-Works#how-a-cause-is-named).
- **Why your network or a hub is slow.** A sluggish Zigbee mesh, a busy Wi-Fi network, or a cloud service shows up only as a slow device answer, not a reason.
- **What a command carried.** It keeps only names: the light, the action, the automation. Never a brightness, a color, a code, or a password.
- **What another program on your server was doing.** If something outside Home Assistant slows the whole machine down, you'll see Home Assistant's stalls, not the other program's name. When Home Assistant got no processor time at all, the stall reads "Home Assistant paused".

## How Short a Stall It Notices

Anything a tenth of a second or longer. Most stalls that short go right past you. A stall starts to be felt at a switch around a quarter of a second, and almost anyone notices one over a second. The dashboard tags commands and automations a person was waiting for as "felt at a switch" or "felt everywhere", so you can tell which stalls actually mattered.
