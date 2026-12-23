Latency Sentinel and [Device Sentinel](https://github.com/TheThinkingHome/device_sentinel) are sister integrations. Each runs fine on its own. Together, they track a command from the moment you press a switch to the moment the light answers.

## Who Does What

- **Latency Sentinel** times Home Assistant's side: how long a command waited inside Home Assistant before going out, and whether a stall held it.
- **Device Sentinel** times the device's side: how long the device took to answer once the command left Home Assistant, and what's usual for it. It also lets you know when a device stops reporting, runs its battery down or loses its signal.

## What You Get With Both

On the [Devices](Slow-Devices) tab, each command's bar shows both parts side by side: Home Assistant's, any stall's, and the device's own time, with its usual time marked. You can see at a glance whether a slow light was Home Assistant's doing or the light's.

You need Device Sentinel 0.31.6 or later for this. Without it, the Devices tab still lists each device that got a command, along with Home Assistant's part, and the device's own time reads "Not timed". The tab notes that and links to Device Sentinel.

## When a Device Has Stopped Reporting

A light that has stopped reporting can't answer a command, no matter how fast Home Assistant sent it. So when Device Sentinel flags a device as stopped reporting, Latency Sentinel shows that beside the device on the Devices tab, for example "stopped reporting since 14:05", and marks each command sent to it in the meantime. A device with a low battery or a weak signal still reports, so that note sits beside the device but not on its commands.

When a bridge, hub or network goes down, the Stalls list shows it, "Zigbee2MQTT bridge down, 12 devices", and notes when it comes back. With Device Sentinel 0.31.11 or later, each command sent to a device that lost its bridge says so too.

## Which Devices Device Sentinel Times

It covers the devices it watches and can time, such as Zigbee2MQTT, Tasmota and Motion Blinds devices. A device it doesn't time still shows up on the list, with "Not timed" for its own time.

## They Stay Separate

Neither integration needs the other, and removing one leaves the other running as before.
