Latency Sentinel starts watching as soon as it is added. There is nothing to set up first.

## Install It

1. Go to **Settings > Marketplace** and select **Add from link**.
2. Under **GitHub link**, enter `TheThinkingHome/latency_sentinel` and select **Add**. If you are asked for the type, choose **Integration**.
3. Open Latency Sentinel's page, select **Install**, confirm the version, and select **Install** again.
4. Go to **Settings > Devices & services > Add integration** and search for **Latency Sentinel**. If Home Assistant asks for a restart first, use the repair under **Settings > System > Repairs**.

On Home Assistant 2026.10, add the same link under **Custom repositories** in HACS instead. Home Assistant 2026.10 or newer is needed.

## What You'll See

- **"Latency Sentinel" in the sidebar,** for administrators. This is [the dashboard](The-Dashboard).
- **A "Monitoring" switch** and four sensors on the integration's page: "Worst stall today", "Last stall", "Automations delayed or delaying today" and "Own processor time per hour". See [The Sensors](The-Sensors).

## The First Day

Give it a day before you judge your house. Home Assistant is always slow for a minute or two after a restart, and the dashboard marks those stalls apart so they don't hide the rest. After a day you'll see your house's real pattern: which integrations hold Home Assistant up, at what time of day, and which automations run late.

## Add Device Sentinel Too

Latency Sentinel sees Home Assistant's side of every command. [Device Sentinel](https://github.com/TheThinkingHome/device_sentinel) times the device's own answer. With both installed, the Devices tab shows the whole path from the press to the light. See [Working With Device Sentinel](Working-With-Device-Sentinel).

## Settings

The defaults suit most houses. If you want to change them, open the Latency Sentinel page in the sidebar and select **⋮** then **Settings**, or use **Settings > Devices & services > Latency Sentinel > Configure**. See [Processor Budget](Processor-Budget), [How Long History Is Kept](How-Long-History-Is-Kept) and [Alerts](Alerts#each-device-gets-its-own-alert-floor) for the alert floors.
