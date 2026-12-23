Latency Sentinel adds four sensors and a switch on its page under **Settings > Devices & services > Latency Sentinel**. You can put them on your own dashboards or use them in automations.

- **Worst stall today:** the longest stall since midnight, in seconds. Stalls during Home Assistant startup are left out.
- **Last stall:** when the most recent stall ended, with the integration that was running.
- **Automations delayed or delaying today:** how many automation runs a stall held up, or that held others up, since midnight. Its attributes name the last one, its slowest step, and the stall involved.
- **Own processor time per hour:** how much processor time Latency Sentinel itself uses an hour, averaged over the last 15 minutes, with your [processor budget](Processor-Budget) and how much of it is used.
- **Monitoring:** the switch that turns watching on and off. See [The Monitoring Switch](The-Monitoring-Switch).

The sensors give you the headline. [The dashboard](The-Dashboard) holds the detail behind each one.
