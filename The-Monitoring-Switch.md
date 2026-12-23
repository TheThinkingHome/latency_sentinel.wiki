The "Monitoring" switch turns Latency Sentinel's watching on and off. It starts turned on.

## When to Turn It Off

Turn it off only when you want Latency Sentinel to sit out for a while, say while testing something you know will be slow and don't want recorded. While it's off, no stalls are recorded, and the dashboard says so at the top.

## Where It Is

- On the integration's page, under **Settings > Devices & services > Latency Sentinel**.
- On the dashboard: press **Turn Off Monitoring** at the top. It asks first: "Turn off monitoring? No stalls are recorded while it is off." Press **Turn On Monitoring** to start again.

Because it's a normal switch, an automation can toggle it too, and the change shows up in Home Assistant's logbook.

## Automation Timing

Beside "Monitoring" at the top of the dashboard, "Automation Timing" shows how closely Latency Sentinel is timing your automations:

- **full:** all runs, step by step.
- **stalled runs only:** only runs a stall touched, while it stays within its [processor budget](Processor-Budget).
- **paused:** none for now, to keep within the budget. It comes back on its own.
- **off:** monitoring is off.
