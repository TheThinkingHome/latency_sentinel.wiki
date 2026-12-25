Latency Sentinel measures how long Home Assistant gets held up, and names what was running at that moment. It's a measuring tool, so reading this page first will help you know what its numbers mean and what they don't.

## What a Stall Is

Home Assistant runs nearly all of its work on one thread, the event loop, one piece at a time. While one piece runs, everything else waits its turn: a button press, a motion sensor, or a timer.

Latency Sentinel runs its own separate thread beside the loop. Every 0.1 seconds it peeks at what the loop is doing. If the same piece of work shows up at two looks in a row, the loop has been stuck for at least a tenth of a second. That's a stall. Once that work finishes, the stall ends, and its length is known to within one look.

Two other cases count the same way:

- **The whole of Python held.** Garbage collection (Python clearing out memory), or one long call into compiled code, stops all threads, including Latency Sentinel's own. Its next look arrives late, and that late look is the stall.
- **A pile-up.** Lots of short pieces of work, none long enough to stall on their own, get queued faster than the loop can clear them.

On hardware that's tight on CPU time, the [processor budget](Processor-Budget) can stretch those looks out to 0.15 or 0.2 seconds. Stalls shorter than a look can slip past when that happens.

## How a Cause Is Named

While a stall lasts, Latency Sentinel takes snapshots of the loop's stack: the first at the second look, then one per second, up to five. The cause is the innermost integration on that stack. The reason, such as "rendering a template" or "starting a process", comes from the library the code was running in. Where it can, it also adds the entity or action involved.

So a cause names **where** the loop was, not always **who** kicked off the work. When ESPHome or MQTT sends an update, Home Assistant saves the new state and runs anything listening for it right inside that update: template sensors re-render, and triggers fire. A slow template reacting to an ESPHome sensor gets counted under ESPHome, with "rendering a template" as its reason. Open **Details** on the stall, and **Each Step Inside It** will name the template and show how long it took. See [Each Step Inside a Stall](Each-Step-Inside-a-Stall).

When Python's garbage collection took half of a stall or more, that's the cause, and the integration it interrupted is only named beside it. See [Garbage Collection](Garbage-Collection).

**Don't blame the dashboard for the heavy foot.** Before you report an integration, check whether a template, script, or automation runs each time that integration updates.

## What It Times

- **Automations and scripts,** step by step, from trigger to finish, and whether a stall held a run up or the run itself caused the stall. See [Late Automations](Late-Automations).
- **Commands to devices,** up until they leave Home Assistant. The device's own time comes from [Device Sentinel](Working-With-Device-Sentinel). See [Slow Devices](Slow-Devices).
- **Integration updates,** compared against each one's own interval. Updates that fail or take longer than their interval get listed.
- **Each step inside a stall:** state saves, template renders, automations set off, and script steps that held Home Assistant for 1 ms or more. Timing them adds well under a microsecond each.

## What It Reads

It reads only names and places in the code: the integration, the entity, the action, the file, and the line. It never keeps a command line, a template's text, a value you sent, or a password, and it sends nothing anywhere.

## What It Was Built For

It's built to show what costs your Home Assistant time, so you can change one thing and see if it helped.

It was not built to be:

- **A fault alarm.** A logged stall isn't a fault. Most stalls are ordinary work.
- **A benchmark.** A Raspberry Pi and a mini-PC show different numbers for the same work. Compare your house to itself.
- **Proof against an integration.** A cause only tells you where the loop was. Check what else ran before you report it.

[Alerts](Alerts) act as the warning light. A device's time and a delayed automation get judged against their own normal times, an integration's updates against their own interval, and the other kinds against a threshold you can change. You pick which kinds you want to hear about.

## How to Use It

1. Let it watch for a full day.
2. Open **Causes**. This is the odometer: the total time each cause held Home Assistant up, biggest first.
3. Open **Stalls** and filter for the longest. This is the redline: the stalls someone could feel.
4. Press the time of one to open it on **Details** and see what was running.
5. Change one thing: a scan interval, a template, an integration you don't use.
6. Compare the next day with the day before.
