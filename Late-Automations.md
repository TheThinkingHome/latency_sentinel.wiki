The **Automations** tab shows how long each automation and script took, and which ones were held up.

## The List

Each automation is listed with its runs in the period, how many were held up, how many held others up, its usual time and its slowest. A script an automation called is listed under its own name, with which automation called it.

Times leave out any delay or wait you wrote into the automation on purpose. A five-minute delay before the hall light turns off doesn't make the automation slow. Speaking an announcement is left out the same way, by text-to-speech or a voice assistant, so an automation that talks isn't late for talking.

## A Run Held Up

Below the list, **Held-Up and Holding Runs** lists each run that a stall touched, newest first. Press a run to open it:

- **Its stages:** conditions, actions, and any time it was waiting on purpose.
- **Its slowest steps,** named as Home Assistant's trace names them.
- **Set off by:** what triggered it, in Home Assistant's own words, such as `state of binary_sensor.hall_motion`.
- **Held By:** each stall that held it, with whose it was, what it was working on, why, how many seconds, and the step the automation was on. A stall that held it for less than a hundredth of a second didn't hold it up, and isn't counted.

## Held Up, or Holding Up

A run can be held up by something else, such as an integration reading a large feed. Or the automation's own step can hold up everything else, such as a template that takes a second to render. The run says which. When an automation's own step is the cause, the fix is in the automation.

## Felt or Not

A run set off by a person or a device, such as a motion sensor, a button or a door, was something someone was waiting for. When a stall held it for a quarter of a second or more, it is marked "felt at a switch", and from a second "felt everywhere". A run set off by a clock or by Home Assistant starting isn't marked, because nobody was waiting.

## An Automation Is Missing

An automation you wrote in YAML, in `automations.yaml` or in a package, needs an `id` line. Without one, Home Assistant keeps no trace of its runs, so Latency Sentinel can't time it and it is missing from the list. Its commands still name it as their sender on the **Devices** tab, with "no step, because the automation has no id". The **Automations** tab names each one: "2 automations can't be timed because they have no id".

Automations made in Home Assistant's automation editor always have an id. Scripts don't need one.

To fix it, add an `id` line to each automation, with any name that no other automation uses:

```yaml
automation:
  - id: gate_vibration_clock
    alias: "Gate Vibration Clock"
    triggers:
      - trigger: state
        entity_id: binary_sensor.gate_vibration
        to: "on"
```

Then restart Home Assistant. The automation keeps its name, and its next run shows on the tab.

## Open the Trace

Press an automation's name to open its trace in Home Assistant, where you can see each step in full. Home Assistant keeps only a few traces for each automation, so an older run may have none left.
