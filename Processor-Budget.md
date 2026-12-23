A tool that watches for slowdowns shouldn't cause one. Latency Sentinel tracks its own processor time and stays within a budget you set.

## The Budget

**Processor Time Budget** is the most processor time Latency Sentinel is allowed to use each hour. The default is 20 seconds an hour, about half of one percent of one processor core. You can set it anywhere from 5 to 120.

On a typical house, Latency Sentinel uses about 7 seconds an hour. The "Own processor time per hour" sensor shows what it uses on yours, and the dashboard displays it as a share of your budget.

## When It Goes Over

Latency Sentinel checks its cost over 15 minutes. If it's over budget, it takes one step down to less detail, then waits another 15 minutes to see the result before taking the next step. The first step is always the same:

- Home Assistant's history and worker threads get checked once a second while nothing is waiting, instead of at every look.

After that, it gives up whatever saves the most on your house, one step at a time:

- Automation and script timing reads only the runs a stall touched, then pauses. On a house with lots of automations, this is usually first.
- Stall watching looks every 0.15 seconds, then every 0.2 seconds. It never stops completely.
- The stall outline gets sampled instead of timed, then stops being kept. See [Each Step Inside a Stall](Each-Step-Inside-a-Stall). It costs so little that it's usually last.

After an hour under 70% of the budget, it brings back the last step it gave up. **Details** lists each step under **Budget Steps**.

**Don't compare your RPMs to your neighbor's.** A Raspberry Pi 4 redlines around 3,500 RPM; a mini-PC redlines at 8,000. On a mini-PC, Latency Sentinel usually looks every 0.1 s. On a busier Pi, it may step back to 0.15 s or 0.2 s to keep its own cost tiny, and stalls shorter than a look can slip past when that happens. Use your own house as the baseline to judge whether a change helped or hurt.

**Keep at Full Detail** lets you pick what holds onto its full detail longest: "Stalls", "Automation and script timing" and "Stall outline". The first two start ticked. Anything unticked gives way before anything ticked, unless dropping it would save almost nothing.

**Stall Outline** turns the outline off altogether. Off, it costs nothing and no stall has steps.

## Changing It

1. Open the Latency Sentinel page in the sidebar.
2. Select **⋮**, then **Settings**, and open **Processor Budget**.
3. Change **Processor Time Budget**, tick what to keep at full detail, switch **Stall Outline** on or off, and select **Save**.

The same settings live under **Settings > Devices & services > Latency Sentinel > Configure**.

On slower hardware, such as a small single-board computer, a larger budget keeps more detail. On a busy server, the default is plenty.
