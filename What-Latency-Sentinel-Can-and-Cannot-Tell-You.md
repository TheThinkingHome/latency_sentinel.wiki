Latency Sentinel watches Home Assistant itself. It can tell you when Home Assistant was too busy to answer, what it was doing, and how long your automations and commands took on Home Assistant's side.

## What It Can Tell You

- **When Home Assistant stopped answering,** for how long, which integration was running, and in plain words why: "reading the data it received", "rendering a template", "starting a process".
- **Which automations ran late,** at which step, what set them off, and what held them up.
- **How long each command spent inside Home Assistant** before it went to the device, and whether a stall held it.
- **The slowdowns that aren't one stall:** work piling up, history falling behind, integrations that update slowly or fail.
- **What else happened at the time:** restarts, reloads, updates and backups, kept beside the stalls.

## What It Cannot Tell You

- **How long the device itself took.** Once a command leaves Home Assistant, the device's time belongs to [Device Sentinel](Working-With-Device-Sentinel). Without it, a device's own time reads "Not timed".
- **Why your network or a hub is slow.** A slow Zigbee mesh, a busy Wi-Fi network or a cloud service shows only as a slow device answer, not a reason.
- **What a command carried.** It keeps only names: the light, the action, the automation. Never a brightness, a colour, a code or a password.
- **What another program on your server was doing.** If something outside Home Assistant slows the whole machine, you'll see Home Assistant's stalls, but not the other program's name.

## How Short a Stall It Notices

Anything a tenth of a second or longer. Most stalls that short go unnoticed. A stall starts to be felt when you press a switch at about a quarter of a second, and almost everyone notices one over a second. The dashboard marks commands and automations a person was waiting for as "felt at a switch" or "felt everywhere", so you can tell which stalls mattered.
