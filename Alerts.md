Latency Sentinel can tell you, or your automations, the moment something in your house runs slower than usual. A light that normally answers in a fifth of a second and takes four seconds can be spoken on your voice assistant, or fire an event so an automation can flash a light or send you a message.

## Turn Alerts On

1. Open **Latency Sentinel** in the sidebar and choose the **Alerts** tab.
2. Tick **On** at the top.
3. Tick **Event**, **Voice**, or both beside each kind you want.
4. For voice, tick each voice assistant or speaker under **Speak On**.
5. Press **Send Test Alert** to hear it. It speaks on each speaker you ticked, even with **On** unticked or during quiet hours, and says which speakers spoke. It also fires `latency_sentinel_test`, so you can test an automation without waiting for something slow.

Everything starts off. Alerts are held back while Home Assistant restarts or makes a backup, since both make everything wait for a moment. Untick those boxes at the top to hear about them anyway. Quiet hours apply to voice only: an automation can keep its own.

## The Kinds

- **Device Latency:** a device took longer than usual to answer a command. Needs [Device Sentinel](Working-With-Device-Sentinel).
- **Command Latency:** Home Assistant held a command before it went out.
- **Combined Latency:** the two together. Needs Device Sentinel.
- **Home Assistant Latency:** Home Assistant froze, and everything waited.
- **Automations & Scripts Delayed:** an automation or script took longer than its usual time. Delays, spoken announcements, and waiting for its own previous run don't count.
- **Automations & Scripts Delaying Others:** one of its steps froze Home Assistant.
- **Slow Updates:** an integration's update took longer than the time between its updates. The alert says how long it took. When its updates return to their usual pace, the event fires again, and nothing is said aloud.

## Each Device Gets Its Own Alert Floor

A blind that takes 2.2 seconds each time is fine. A light that takes 2.2 seconds isn't. For Device Latency, Combined Latency, and Automations & Scripts Delayed, each device, automation, and script gets its own **alert floor**, calculated from what it did yesterday. The odd slow times are left out, so they don't count as normal. A device used fewer than 10 times yesterday is set from its last seven days. A new one waits until it has 10 times before it can alert.

The floor is its longest normal time plus a grace. A fast device or automation gets a grace many times its own time. The slower it is, the smaller its grace is beside its own time, matching how Device Sentinel's freeze window works. A light control that takes a hundredth of a second alerts only past about half a second. An automation whose longest normal run is 14 seconds alerts past about 26, and a blind that takes 2.2 seconds alerts past about 4.

**Set the graces** under **⋮ > Settings > Alert Floors**, or on Configure: "Automations Delta Low" and "Automations Delta High", "Devices Delta Low" and "Devices Delta High". Delta Low is the grace for the fastest, Delta High for the slowest, and the ones in between sit on a curve between them. If you know Device Sentinel's freeze deltas, these work the same way. The floors recalculate as soon as you save.

The row shows yesterday's range, for example "Yesterday your devices took 0.06 to 2.31 seconds."

The box beside **Event** shifts all alert floors of that kind by a percentage. 0% already leaves out normal latency, so be conservative. 10% raises a light's floor of 0.55 seconds to 0.61, and -10% lowers it to 0.50. Whatever you set, no floor drops below the bottom of the device's normal range, or below 0.2 seconds. The percentage shifts the floors up or down; the deltas change how much room each one gets.

For Command Latency, Home Assistant Latency, and Automations & Scripts Delaying Others, the box is a number of seconds, since no wait at all is normal there. Slow Updates has no box: an update counts as slow when it takes longer than its own interval, or 10 seconds when it has none.

## See What It Would Cost

The **Yesterday** column shows how many times each kind would have fired yesterday with your settings, out of how many were judged, such as "5 of 194 as events". It updates as you change them. The spoken count leaves out anything that fell in your quiet hours. Select the count to see which devices or automations stood out, along with their times.

## Hear Them Spoken

Each alert is spoken as a short sentence, such as "Sink Lights took 9.4 seconds." or "Home Assistant froze for 3.1 seconds, caused by Philips Hue." A slow update says how slow: "TP-Link Router updates are slow. The last took 41.0 seconds; they usually take 5.4, every 30 seconds."

- **Voice assistants** speak it as an announcement.
- **Other speakers** say it with the engine you pick under **Speak With**. With no engine set up, only voice assistants speak.
- **Quiet Hours** keep voice quiet overnight, 22:00 to 07:00 to begin with. Events still fire.
- **Speak each kind at most once every** sets a pause after each spoken alert. At 0, each one is spoken. When one is held back, the next adds "And 2 more since."
- **One at a time.** An alert that arrives while another is being spoken waits, and a burst gets read as the newest one with "And 12 more since."
- **One answer, one sentence.** When Device and Combined Latency both pass for the same answer, you hear "Sink Lights took 6.2 seconds, 6.1 of it the device."

A voice assistant can take several seconds to speak. Latency Sentinel never alerts on its own announcements, so one alert can't set off another. A speaker that hasn't finished in 30 seconds is skipped, and nothing is spoken while Home Assistant shuts down.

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
| `latency_sentinel_slow_updates` | `integration`, `name`, `state` (`slow` or `usual`), `seconds`, `usual_seconds`, `interval_seconds`. With `usual`, `slow_updates` is how many were slow and `seconds` the longest of them |
| `latency_sentinel_test` | `speakers`, `engine` |

A script that an automation calls is reported through that automation, so one slow moment fires one event.

Events carry names and times only, never what a command asked a device to do.
