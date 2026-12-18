A tool that watches for slowdowns should never cause one. Latency Sentinel measures its own processor time and keeps it within a budget you set.

## The Budget

**Processor Time Budget** is the most processor time Latency Sentinel may use each hour. The default is 20 seconds an hour, about half of one percent of one processor core. You can set it from 5 to 120.

On a typical house Latency Sentinel uses about 7 seconds an hour. The "Own processor time per hour" sensor shows what it uses on yours, and the dashboard shows it as a share of your budget.

## When It Goes Over

If Latency Sentinel uses more than the budget, it watches in less detail, one step at a time, until it is back under. When it has room again, it gives the detail back. Stalls are always watched; only how often it looks changes.

**Keep at Full Detail** chooses what keeps its full detail longest: "Stalls", "Automation and script timing", or both. Anything not ticked gives way first.

## Changing It

1. Open the Latency Sentinel page in the sidebar.
2. Select **⋮**, then **Settings**, and open **Processor Budget**.
3. Change **Processor Time Budget**, tick what to keep at full detail, and select **Save**.

The same settings are under **Settings > Devices & services > Latency Sentinel > Configure**.

On slow hardware, such as a small single-board computer, a larger budget keeps more detail. On a busy server, the default is plenty.
