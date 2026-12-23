Latency Sentinel starts watching the moment you add it. You don't need to configure anything first.

## Install It

You need Home Assistant 2026.10 or newer.

**On Home Assistant 2026.11 and newer:**

1. Go to **Settings > Marketplace**, search for **Latency Sentinel**, and open it.
2. Select **Install**, then **Install** again in the dialog.
3. If the setup page doesn't open on its own, go to **Settings > Devices & services > Add integration** and search for **Latency Sentinel**. If Home Assistant asks for a restart first, use the repair under **Settings > System > Repairs**.

**On Home Assistant 2026.10:**

1. Open **HACS**, search for **Latency Sentinel**, and open it.
2. Click **Download**, then restart Home Assistant.
3. Go to **Settings > Devices & services > Add integration** and search for **Latency Sentinel**.

## What You'll See

- **"Latency Sentinel" in the sidebar,** visible to administrators. This opens [the dashboard](The-Dashboard).
- **A "Monitoring" switch** and four sensors on the integration's page: "Worst stall today", "Last stall", "Automations delayed or delaying today" and "Own processor time per hour". See [The Sensors](The-Sensors).

## The First Day

Let it run for a full day before you judge your house. Home Assistant is always sluggish for a minute or two after a restart, and the dashboard separates those stalls out so they don't clutter the rest. After a day, you'll see your house's real pattern: which integrations hold Home Assistant up, when they do it, and which automations run late.

## Add Device Sentinel Too

Latency Sentinel times Home Assistant's side of a command. [Device Sentinel](https://github.com/TheThinkingHome/device_sentinel) times the device's own answer. With both running, the Devices tab shows the full trip from the press to the light. See [Working With Device Sentinel](Working-With-Device-Sentinel).

## Settings

The default settings work well for most houses. To change them, open the Latency Sentinel page in the sidebar and select **⋮** then **Settings**, or go to **Settings > Devices & services > Latency Sentinel > Configure**. See [Processor Budget](Processor-Budget), [How Long History Is Kept](How-Long-History-Is-Kept) and [Alerts](Alerts#each-device-gets-its-own-alert-floor) for the alert floors.
