The diagnostics download is a file holding everything Latency Sentinel has from today: the stalls, the runs they touched, the commands, and its own cost. It helps when you report a problem.

## Download It

1. Go to **Settings > Devices & services > Latency Sentinel**.
2. Open the **⋮** menu and select **Download diagnostics**.

The file covers today only. If something was slow, download it before midnight.

## Attach It to Your Issue

Open a [bug report](https://github.com/TheThinkingHome/latency_sentinel/issues/new/choose) and drag the file into the form. Say when it was slow, as closely as you can. If you also run Device Sentinel, add its download too, so both sides of a slow command can be seen.

GitHub issues are public, so look through the file first.

## What It Holds

- **Names:** your devices, entities, automations, scripts, and integrations, and the speakers you chose for alerts. A name is how a slow moment gets traced to what caused it.
- **Times:** when things ran, how long they took, and your time zone.
- **Your setup:** Home Assistant adds its own version, the kind of installation, and the list of custom integrations you run.

## What It Doesn't Hold

No passwords, no home network addresses, no template text, and no values a command carried. Latency Sentinel keeps only names and times, and sends nothing anywhere by itself.
