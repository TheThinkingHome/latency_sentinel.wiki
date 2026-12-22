Quick answers to common questions.

1. [Is Latency Sentinel Slowing My House Down?](#1-is-latency-sentinel-slowing-my-house-down)
2. [Why So Many Stalls After a Restart?](#2-why-so-many-stalls-after-a-restart)
3. [What Is "Garbage Collection"?](#3-what-is-garbage-collection)
4. [My Command Line Sensors Stall Every Hour. Why?](#4-my-command-line-sensors-stall-every-hour-why)
5. [A Device Reads "Not Timed". Is Something Wrong?](#5-a-device-reads-not-timed-is-something-wrong)
6. [The Dashboard Didn't Show What I Just Did](#6-the-dashboard-didnt-show-what-i-just-did)
7. [Can It Tell Me When Something Is Slow?](#7-can-it-tell-me-when-something-is-slow)
8. [An Automation Is Missing From the Automations Tab](#8-an-automation-is-missing-from-the-automations-tab)
9. [Why Does My House Show More Stalls Than Someone Else's?](#9-why-does-my-house-show-more-stalls-than-someone-elses)
10. [Should I Report the Integration a Stall Names?](#10-should-i-report-the-integration-a-stall-names)

### 1. Is Latency Sentinel Slowing My House Down?

No. It measures its own processor time and keeps within the [budget](Processor-Budget) you set, 20 seconds an hour by default. A typical house uses about 7. The "Own processor time per hour" sensor shows yours.

### 2. Why So Many Stalls After a Restart?

Every Home Assistant is busy for a minute or two after it starts, loading integrations and reading their first data. Those stalls are counted apart, so they don't hide the rest of the day.

### 3. What Is "Garbage Collection"?

Python, which Home Assistant runs on, stops now and then to clear out memory it no longer needs, and all of Home Assistant waits until it's done. That's garbage collection. Short ones are normal. Long ones that come often can mean an integration is holding on to a lot of data.

### 4. My Command Line Sensors Stall Every Hour. Why?

Look for "during a backup" beside those stalls on the **Stalls** tab. Starting a command can slow down a lot while Home Assistant writes a backup. If the stalls only come during backups, back up less often or at a quiet time, or run the sensor from an automation outside backup hours.

### 5. A Device Reads "Not Timed". Is Something Wrong?

No. The device's own time comes from [Device Sentinel](Working-With-Device-Sentinel). "Not timed" means it doesn't time that device, or that command found the device already as asked. Home Assistant's part is still shown.

### 6. The Dashboard Didn't Show What I Just Did

The page doesn't change while you read it. Press **Refresh**, or press it twice to keep the page **Live**. See [The Dashboard](The-Dashboard).

### 7. Can It Tell Me When Something Is Slow?

Yes. On the **Alerts** tab, tick **On** and the kinds you want, and Latency Sentinel fires an event your automations can use, says it on a voice assistant or speaker, or both. A device's time and a delayed automation are judged against their own usual time, and an integration's updates against their own interval; the other kinds use a threshold you can change. See [Alerts](Alerts).

### 8. An Automation Is Missing From the Automations Tab

It probably has no `id`. Home Assistant keeps no trace of an automation written in YAML without one, so Latency Sentinel can't time it. The tab names each such automation. Add an `id` line and restart; see [An Automation Is Missing](Late-Automations#an-automation-is-missing).

### 9. Why Does My House Show More Stalls Than Someone Else's?

Don't compare your RPMs to your neighbor's. The same work takes longer on a Raspberry Pi than on a mini-PC, and every house runs different integrations. Compare your house to itself, before and after a change. See [Processor Budget](Processor-Budget).

### 10. Should I Report the Integration a Stall Names?

Not yet. Don't blame the dashboard for the heavy foot. A cause names where Home Assistant was, not always what set the work off. Check whether a template, script or automation runs every time that integration updates. See [How a Cause Is Named](How-Latency-Sentinel-Works#how-a-cause-is-named).

Still stuck? [Report an issue](https://github.com/TheThinkingHome/latency_sentinel/issues). See [The Diagnostics Download](The-Diagnostics-Download) for what to include.
