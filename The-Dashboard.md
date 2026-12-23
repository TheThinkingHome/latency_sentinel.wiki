The dashboard lays out everything Latency Sentinel has found. Open **Latency Sentinel** in the sidebar. Only administrators can see it.

## Choose the Time

The row under the tabs picks what you look at. **Back** and **Forward** step a day at a time through the last 14 days, and **Today** brings you back. The period chip shows one day, or the last 24 hours, 7 days or 14 days. All tabs use the time you chose.

## The Tabs

- **Stalls:** each time Home Assistant stopped answering, with why, and what else happened in between. See [Stalls and Why They Happen](Stalls-and-Why-They-Happen).
- **Causes:** the odometer. Each cause's total time holding Home Assistant up, biggest first. A 0.2 s stall every two seconds won't look dramatic on its own, but it burns hours a day, and here it rises to the top. **Where the Time Went** splits each cause into templates, states saved, automations and scripts, garbage collection, and its own code. See [How a Cause Is Named](How-Latency-Sentinel-Works#how-a-cause-is-named).
- **When:** the day hour by hour, so a slowdown that hits at the same time each day stands out.
- **Automations:** each automation's runs, the ones held up, and what held them. See [Late Automations](Late-Automations).
- **Devices:** each device that got a command, and how long each took. See [Slow Devices](Slow-Devices).
- **Details:** one stall in full, down to each step inside it. See [Each Step Inside a Stall](Each-Step-Inside-a-Stall).
- **Alerts:** which kinds of slowness fire an event for your automations, are said out loud, or both. See [Alerts](Alerts).

## Find, Sort and Follow a Link

- **Find:** the Automations and Devices tabs each have a box above their tables. Type part of a name, or an entity ID, and the tab narrows as you type. Capitals and accents don't matter.
- **Sort:** a heading with a faint ↕ beside it sorts. Press it for the most first, and again to flip the order.
- **Links:** in a command's line, the entity opens that device on **Devices**, and the automation that sent it opens it on **Automations**.
- **The figures on Stalls:** the count shows all stalls, **Time Held Up** opens **Causes**, **Longest Stall** opens that stall, and **Felt by Someone** shows only what someone may have noticed. Press its **✕** chip to see everything again.

## Refresh and Live

The page won't change while you're reading it. When Latency Sentinel has kept something new, the button at the top changes to **Refresh: new data**. Press it to load the new figures.

**To watch as it happens, press Refresh twice, quickly.** The button changes to **Live**, with a green dot, and the page pulls in new figures on its own as they come, every 5 seconds at most. Press **Live** once to stop.

Live works well when you're testing: press a switch, run an automation, and watch it show up. It's always off when you open the page, and it switches off when you step back to an earlier day, since a past day doesn't change.

## At the Top

- **Monitoring** and **Automation Timing** show whether it's watching, and how closely. See [The Monitoring Switch](The-Monitoring-Switch).
- **Latency Sentinel's Own Cost** shows how much of its [processor budget](Processor-Budget) it's using.
- **⋮ then Settings** opens its settings on the page: how often it writes to disk, its processor budget and its alert floors. Open a heading, change what you want, and select **Save**.

Times use your own Home Assistant profile: a 12-hour or 24-hour clock, and your date order. The time zone is always Home Assistant's own.
