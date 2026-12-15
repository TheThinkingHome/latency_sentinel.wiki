Latency Sentinel and [Device Sentinel](https://github.com/TheThinkingHome/device_sentinel) are sister integrations. Each works on its own. Together they cover a command from the moment you press a switch to the moment the light answers.

## Who Does What

- **Latency Sentinel** times Home Assistant's side: how long a command waited inside Home Assistant before it went out, and whether a stall held it.
- **Device Sentinel** times the device's side: how long the device took to answer once the command left Home Assistant, and what is usual for it. It also tells you when a device stops reporting, runs its battery down or loses its signal.

## What You Get With Both

On the [Devices](Slow-Devices) tab, each command's bar shows both parts side by side: Home Assistant's, any stall's, and the device's own time, with its usual time marked. You can see at a glance whether a slow light was Home Assistant's fault or the light's.

Device Sentinel 0.31.6 or later is needed. Without it, the Devices tab still lists every device that got a command, with Home Assistant's part, and the device's own time reads "Not timed". The tab says so and links to Device Sentinel.

## When a Device Has Stopped Reporting

A light that has stopped reporting can't answer a command, no matter how fast Home Assistant sent it. So when Device Sentinel says a device has stopped reporting, Latency Sentinel shows it beside the device on the Devices tab, for example "stopped reporting since 14:05", and marks each command sent to it meanwhile. A device with a low battery or a weak signal still reports, so it's shown beside the device but not on its commands.

When a bridge, hub or network goes down, the Stalls list shows it, "Zigbee2MQTT bridge down, 12 devices", and when it comes back. With Device Sentinel 0.31.11 or later, each command sent to a device that lost its bridge says so too.

## Which Devices Device Sentinel Times

The devices it watches and can time, such as Zigbee2MQTT, Tasmota and Motion Blinds devices. A device it doesn't time is still listed, with "Not timed" for its own time.

## They Stay Separate

Neither integration needs the other, and removing one leaves the other working as before.
