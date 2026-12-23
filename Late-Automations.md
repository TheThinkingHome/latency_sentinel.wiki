The **Automations** tab shows how long each automation and script took, and which ones got held up.

## The List

Each automation is listed with its runs in the period, how many were held up, how many held others up, its usual time, and its slowest. A script an automation called appears under its own name, noting which automation called it.

Times leave out any delay or wait you wrote into the automation on purpose. A five-minute delay before the hall light turns off doesn't make the automation slow. Spoken announcements are left out the same way, whether by text-to-speech or a voice assistant, so an automation that talks isn't marked late for talking.

## Waiting for Its Own Previous Run

An automation in `queued` mode runs one at a time. If the hall light automation is still in its five-second delay when you walk back in, the new run waits in line until the old one finishes, and your light comes on late.

When that wait is half a second or more, the run shows up under **Held-Up and Holding Runs** with "waited 4.08 s for its own previous run". Nothing was slow, and no stall happened. The automation was written to wait. If you want a new trigger to start over instead, try `mode: restart`.

## A Run Held Up

Below the list, **Held-Up and Holding Runs** lists each run that a stall touched or that waited for its own previous run, newest first. Press a run to open it:

- **Its stages:** conditions, actions, any time it was waiting on purpose, and any time it was waiting for its own previous run.
- **Its slowest steps,** named as Home Assistant's trace names them.
- **Set off by:** what triggered it, in Home Assistant's own words, such as `state of binary_sensor.hall_motion`.
- **Held By:** each stall that held it, with what was running, what it was working on, why, how many seconds, and the step the automation was on. A stall that held it for less than a hundredth of a second didn't hold it up, and isn't counted.

## Held Up, or Holding Up

A run can be held up by something else, like an integration reading a large feed. Or the automation's own step can hold up everything else, like a template that takes a second to render. The run tells you which. When an automation's own step is the cause, the fix lives in the automation.

## Felt or Not

A run set off by a person or a device, such as a motion sensor, a button, or a door, was something someone was waiting for. When a stall held it for a quarter of a second or more, it's marked "felt at a switch", and from a second "felt everywhere". A run set off by a clock or by Home Assistant starting isn't marked, because nobody was waiting.

## An Automation Is Missing

An automation you wrote in YAML, in `automations.yaml` or in a package, needs an `id` line. Without one, Home Assistant keeps no trace of its runs, so Latency Sentinel can't time it and it stays missing from the list. Its commands still name it as their sender on the **Devices** tab, with "no step, because the automation has no id". The **Automations** tab names each one: "2 automations can't be timed because they have no id".

Automations made in Home Assistant's automation editor always have an id. Scripts don't need one.

To fix it, add an `id` line to each automation, using any name no other automation uses:

```yaml
automation:
  - id: gate_vibration_clock
    alias: "Gate Vibration Clock"
    triggers:
      - trigger: state
        entity_id: binary_sensor.gate_vibration
        to: "on"
```

Then restart Home Assistant. The automation keeps its name, and its next run shows up on the tab.

## Open the Trace

Press an automation's name to open its trace in Home Assistant, where you can inspect each step in full. Home Assistant keeps only a few traces per automation, so an older run may have none left.
