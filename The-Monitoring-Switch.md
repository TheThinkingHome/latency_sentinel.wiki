The "Monitoring" switch turns Latency Sentinel's watching on and off. It is on from the start.

## When to Turn It Off

Only when you want Latency Sentinel to stop watching for a while, for example while you test something that you know will be slow and don't want recorded. While it is off, no stalls are recorded, and the dashboard says so at the top.

## Where It Is

- On the integration's page, under **Settings > Devices & services > Latency Sentinel**.
- On the dashboard: press **Turn Off Monitoring** at the top. It asks first: "Turn off monitoring? No stalls are recorded while it is off." Press **Turn On Monitoring** to start again.

Because it is a normal switch, an automation can turn it off and on too, and the change shows in Home Assistant's logbook.

## Automation Timing

Beside "Monitoring" at the top of the dashboard, "Automation Timing" says how closely Latency Sentinel is timing your automations:

- **full:** every run, step by step.
- **stalled runs only:** only runs a stall touched, while it keeps within its [processor budget](Processor-Budget).
- **paused:** none for now, to keep within the budget. It comes back on its own.
- **off:** monitoring is off.
