Latency Sentinel can tell your automations the moment something in your house is slower than usual. A light that normally answers in a fifth of a second and takes four seconds fires an event, and an automation can flash a light, send you a message or write it in a log.

## Turn Alerts On

1. Open **Latency Sentinel** in the sidebar and choose the **Alerts** tab.
2. Tick **On** at the top.
3. Tick **Event** beside each kind you want.

Everything starts off. Alerts are held back while Home Assistant restarts or makes a backup, since both make everything wait for a moment. Untick those boxes at the top to hear about them anyway. Quiet hours are for voice only: an automation can keep its own.

## The Kinds

- **Device Latency:** a device took longer than usual to answer a command. Needs [Device Sentinel](Working-With-Device-Sentinel).
- **Command Latency:** Home Assistant held a command before it went out.
- **Combined Latency:** the two together. Needs Device Sentinel.
- **Home Assistant Latency:** Home Assistant froze, and everything waited.
- **Automations & Scripts Delayed:** an automation or script took longer than usual.
- **Automations & Scripts Delaying Others:** one of its steps froze Home Assistant.
- **Slow Updates:** an integration's updates turned slow, and again when they're back to their usual pace.

## Each Device Gets Its Own Alert Floor

A blind that takes 2.2 seconds every time is fine. A light that takes 2.2 seconds is not. So for Device Latency, Combined Latency and Automations & Scripts Delayed, each device, automation and script has its own **alert floor**, set from what it did yesterday. The odd slow times are left out, so they don't count as normal. A device used fewer than 10 times yesterday is set from its last seven days. A new one waits until it has 10 times before it can alert.

The row tells you yesterday's range, for example "Yesterday your devices took 0.06 to 2.31 seconds."

The box beside **Event** moves every alert floor of that kind by a percentage. 0% already leaves out normal latency, so be conservative. 10% raises a light's floor of 0.55 seconds to 0.61, and -10% lowers it to 0.50. Whatever you set, no floor goes below the bottom of the device's normal range, or below 0.2 seconds.

For the other kinds, the box is a number of seconds, because no wait at all is normal there.

## See What It Would Cost

The **Yesterday** column shows how many times each kind would have fired yesterday with your settings, and it updates as you change them. Select the count to see which devices or automations stood out, with their times.

## Use the Events

Each kind has its own event, so a trigger catches only the kind you want:

```yaml
triggers:
  - trigger: event
    event_type: latency_sentinel_device_latency
actions:
  - action: notify.notify
    data:
      message: "{{ trigger.event.data.name }} took {{ trigger.event.data.seconds }} s"
```

| Event | What it carries |
|---|---|
| `latency_sentinel_device_latency` | `entity_id`, `name`, `seconds`, `home_assistant_seconds`, `device_seconds`, `alert_floor_seconds`, `typical_seconds`, `sent_by` |
| `latency_sentinel_combined_latency` | the same as Device Latency |
| `latency_sentinel_command_latency` | `entity_id`, `name`, `seconds`, `held_by`, `sent_by` |
| `latency_sentinel_home_assistant_latency` | `seconds`, `caused_by` |
| `latency_sentinel_automations_delayed` | `entity_id`, `name`, `seconds`, `alert_floor_seconds`, `typical_seconds`, `held_by` |
| `latency_sentinel_automations_delaying` | `entity_id`, `name`, `seconds`, `caused_by` |
| `latency_sentinel_slow_updates` | `integration`, `name`, `state` (`slow` or `usual`), `seconds`, `usual_seconds` |

Events carry names and times only, never what a command asked a device to do.
