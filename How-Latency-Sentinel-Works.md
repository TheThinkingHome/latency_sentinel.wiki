Latency Sentinel measures how long Home Assistant is held up, and names what was running at the time. It is a measuring tool. Read this page first, so you know what its numbers mean and what they don't.

## What a Stall Is

Home Assistant runs nearly all of its work on one thread, the event loop, one piece at a time. While one piece runs, nothing else does: a button press, a motion sensor or a timer waits its turn.

Latency Sentinel keeps a thread of its own beside the loop. Every 0.1 seconds it looks at what the loop is running. When it sees the same piece of work at two looks in a row, the loop has been held for at least a tenth of a second. That is a stall. When the work is gone, the stall is over, and its length is known to within one look.

Two other kinds are counted the same way:

- **The whole of Python held.** Garbage collection, or one long call into compiled code, stops every thread, Latency Sentinel's too. Its look comes late, and the late look is the stall.
- **A pile-up.** Many short pieces of work, none long enough to be a stall, queued faster than the loop gets through them.

On a machine that is short of time, the [processor budget](Processor-Budget) can space the looks to 0.15 or 0.2 seconds. Stalls shorter than a look can then be missed.

## How a Cause Is Named

While a stall lasts, Latency Sentinel takes snapshots of the loop's stack: the first at the second look, then one a second, up to five. The cause is the innermost integration on the stack. The reason, such as "rendering a template" or "starting a process", comes from the library the code was in. Where it can, it adds the entity or action being worked on.

So a cause names **where** the loop was, not always **who** set the work off. When ESPHome or MQTT delivers an update, Home Assistant saves the new state and runs everything listening for it inside that update: template sensors re-render, triggers fire. A slow template that reacts to an ESPHome sensor is counted under ESPHome, with "rendering a template" as its reason. Open **Details** on the stall: **Each Step Inside It** names the template and how long it took. See [Each Step Inside a Stall](Each-Step-Inside-a-Stall).

**Don't blame the dashboard for the heavy foot.** Before you report an integration, check whether a template, script or automation runs every time that integration updates.

## What It Times

- **Automations and scripts,** step by step, from trigger to finish, and whether a stall held a run up or the run caused the stall. See [Late Automations](Late-Automations).
- **Commands to devices,** until they leave Home Assistant. The device's own time comes from [Device Sentinel](Working-With-Device-Sentinel). See [Slow Devices](Slow-Devices).
- **Integration updates,** against each one's own interval. An update that fails, or takes longer than its interval, is listed.
- **Each step inside a stall:** each state saved, template rendered, automation set off and script step that held Home Assistant for 1 ms or more. Timing them adds well under a microsecond each.

## What It Reads

Names and places in the code only: the integration, the entity, the action, the file and line. Never a command line, a template's text, a value you sent, or a password.

## What It Was Built For

It was built to find what costs your Home Assistant time, so you can change one thing and see whether it helped.

It was not built to be:

- **A fault alarm.** A logged stall is not a fault. Most are ordinary work.
- **A benchmark.** A Pi and a mini-PC show different numbers for the same work. Compare your house to itself.
- **Proof against an integration.** A cause says where the loop was. Check what else ran before you report it.

[Alerts](Alerts) are the warning light. A device's time and a delayed automation are judged against their own usual time, an integration's updates against their own interval, and the other kinds against a threshold you can change, and you choose which kinds you hear about.

## How to Use It

1. Let it watch for a full day.
2. Open **Causes**. This is the odometer: the total each cause held Home Assistant up, biggest first.
3. Open **Stalls** and filter for the longest. This is the redline: the stalls someone could feel.
4. Press the time of one to open it on **Details** and see what was running.
5. Change one thing: a scan interval, a template, an integration you don't use.
6. Compare the next day with the day before.
