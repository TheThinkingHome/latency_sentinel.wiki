The **Devices** tab lists each device that got a command in the period you chose: lights, switches, dimmers, fans, covers, and locks, whatever the integration.

## By Integration

The first table has a row for each integration: how many commands it got, Home Assistant's typical part, and, where [Device Sentinel](Working-With-Device-Sentinel) timed them, the device's typical time, how many went unanswered or failed, and how many a stall held.

## Each Device

Below, each device is listed with its commands, its typical and longest time to answer, Home Assistant's typical part, and how many a stall held, went unanswered, or failed. The slowest devices come first. Press a column's heading to sort by it. **Device page** beside a name opens the device in Home Assistant.

A device Device Sentinel doesn't time reads **Not timed**. You still see how long Home Assistant took on its side.

## A Device's Commands

Press a device to see its commands, newest first:

- **Sent By:** "A person", or the automation or script by name, with the step that sent it, such as "at action/1 light.turn_on". An automation's name opens its trace.
- **The action,** such as `light.turn_on` or `fan.set_percentage`.
- **A bar** split into Home Assistant's own part, any stall that held it, and the device's own time, with its usual time marked.

When the device's part is long and Home Assistant's is short, the slowness sits in the device or its network, not Home Assistant. A command answered more than 5 seconds later is marked "may include a press on the switch", since someone may have pressed it by hand. A command sent while [Device Sentinel](Working-With-Device-Sentinel) said the device had stopped reporting says so: the device couldn't answer, no matter what Home Assistant did.

## Commands Not Timed

A command that found the device already as asked, such as a light already on told to turn on, has nothing to do, so Device Sentinel doesn't time it. It still shows up, with Home Assistant's part, and says "not timed by Device Sentinel".

## Held Commands on the Stalls Tab

A command Home Assistant held for half a second or more also appears on the **Stalls** tab, with who sent it, the step that sent it, and the stall that held it. If a person was waiting for it, it's marked "felt at a switch" from a quarter of a second, or "felt everywhere" from a second.

## What Isn't Listed

A helper with no device, such as a timer or an input boolean.
