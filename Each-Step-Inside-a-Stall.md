A stall names the integration that was running. Often the real cost is something that integration set off: a template sensor that re-renders every time an ESPHome sensor updates, or an automation that fires on every change. Each Step Inside It shows you that.

## Open It

1. On **Stalls**, press a stall's time.
2. On **Details**, look under **Each Step Inside It**.

The stall is at the top. Under it, each step that ran inside it, each under the step that called it, joined to it by a line. Each row has its time and a bar against the whole stall.

| Row | What it means |
|---|---|
| **State saved: Boiler tank** | An entity's new state was saved, with everything listening to it. |
| **Template rendered for Connected ESP** | A template sensor, a template trigger or a condition rendered. |
| **Automation set off: Porch lights** | An automation's trigger and conditions ran. |
| **Script step: Porch lights, step 2: light.turn_on** | One step of an automation's actions or a script. |
| **Python's garbage collection** | Python stopped to clear out memory while this ran. It is nobody's fault. See the [FAQ](FAQ-and-Troubleshooting#3-what-is-garbage-collection). |
| **110 more: states saved** | Steps too many or too short to list, added up: how many, and how long together. |
| **Its own code** | The time no step accounts for: the integration's own work. |
| **Not attributed** | The first moment of the stall, before it was noticed. |

Times under a second are in milliseconds. The 40 longest steps are listed; the rest are in the rows that say how many more.

## Timed or Sampled

The note above the outline says which.

- **Each step timed.** Every step was measured exactly as it ran. This is how it starts.
- **Sampled.** Latency Sentinel looked at what Home Assistant was running every 10 ms while it was held. Each time is to within 10 ms, and the time before the stall was first seen shows as **Not attributed**, usually about a tenth of a second. The long stalls are the ones worth explaining, and those are still clear.

Sampling costs nothing until a stall happens. Latency Sentinel switches to it when it needs to save processor time, unless you keep the outline at full detail. See [Processor Budget](Processor-Budget).

## Where the Time Went

On **Causes**, the **Where the Time Went** column adds up the outlines of each cause's stalls: templates, states saved, automations and scripts, garbage collection, its own code and not attributed. A cause that is mostly templates tells you where to look before you open a single stall. When only some of its stalls have steps, it says how many: "from 2 of 4 stalls".

## When a Stall Has No Steps

- Nothing inside it saved a state, rendered a template or ran an automation step for 1 ms or more in all. A stall that is all garbage collection is one of these.
- **Stall Outline** is off, or has given way to the processor budget.

Names only are kept: never a value, and never a template's text.
