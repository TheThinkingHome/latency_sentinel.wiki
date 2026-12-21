Latency Sentinel tells you why your smart home sometimes feels slow, and where the time went.

You walk into the hall and the light comes on at once. Then one evening the same light takes four seconds. By the time you look, everything is fast again. Was Home Assistant busy? Was the automation slow? Or was it the light itself? Latency Sentinel keeps a record of every slow moment, so you can look it up afterwards and find out.

It keeps the record for 14 days, ready when you want it. If you'd rather hear about a slow moment as it happens, turn on [Alerts](Alerts): an event for your automations, a voice assistant saying it out loud, or both.

## Reading the Needle: Most of What You See Is Normal

Latency Sentinel is a tachometer, not a check-engine light.

When a car sits at a stoplight, the tachometer reads zero. Press the gas and the needle climbs through every RPM in between, doing ordinary work the engine was built to handle. It rarely touches the redline. Latency Sentinel watches Home Assistant's event loop the exact same way. It logs every stall it sees, beginning with stalls as short as 0.1 seconds. Most of those entries are just Home Assistant running: Python taking out the trash with garbage collection, an integration refreshing its data, or a template re-rendering.

Every machine has its own redline. A Raspberry Pi 4, for example, is a commuter car that redlines at 3,500 RPM; a more powerful mini-PC is built to rev up to 8,000. The same workload that barely nudges the needle on a mini-PC can rattle the dashboard on a Pi. Compare your house to itself, not to someone else's screenshot.

**Look for two things:**

1. **The redline.** Stalls long enough to feel, where a light answers late, a voice announcement drags, or an automation fires behind schedule.
2. **The odometer.** A single 0.2-second stall means nothing. Two thousand of them from the same integration or template add up to minutes of your day lost to *death by a thousand cuts*.

### What It Has Already Caught

It has been used to identify:

- A **command-line sensor** its owner thought ran once a day was running every 30 seconds. Each run during his hourly backup held Home Assistant up for as long as 4.5 seconds. One setting change later, those stalls were gone.
- **Template entities, scripts, and MQTT templates** holding up Home Assistant every time they rendered. Latency Sentinel named those that cost the most, and they were rewritten so they no longer stall.
- A misconfigured **integration** working out a sensor's display name every time the sensor updated: 51 stalls in one night. Once corrected, it works as it should.
- An **earthquake feed** held up one house for 97 stalls and 81% of a morning's stalled time. It was removed.
- An **integration that stalled when it failed** to fetch its data all day, for a sensor its owner never read. He removed it.

It has also shown that some stalls are just useful work, worth keeping:

- An **alerts integration** drawing map shapes for worldwide disaster alerts: 94 stalls in one night, 39 seconds in all, and nothing to fix.
- **Device Sentinel's** own midnight housekeeping at 0.31 s, once a day.

[How Latency Sentinel Works](How-Latency-Sentinel-Works) explains how to read the tachometer and trace a stall to its real source.

## Start Here

1. [Installation and Setup](Installation-and-Setup): install it and let it watch for a day.
2. [How Latency Sentinel Works](How-Latency-Sentinel-Works): what it was built to do, and how to use it.
3. [The Dashboard](The-Dashboard): where everything it finds is shown.
4. [Looking Up a Slow Moment](Looking-Up-a-Slow-Moment): the light was slow at 7:42. What happened?

## Learn More

- [What Latency Sentinel Can and Cannot Tell You](What-Latency-Sentinel-Can-and-Cannot-Tell-You): where its view ends.
- [Working With Device Sentinel](Working-With-Device-Sentinel): add the device's own time to every command.
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting): answers to common questions.

The sidebar lists every page, grouped by what you're trying to do.
