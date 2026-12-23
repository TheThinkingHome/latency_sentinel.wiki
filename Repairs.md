Latency Sentinel adds a card under **Settings > System > Repairs** when it finds something you need to act on. There is one.

## The Recorder Stopped Recording

Home Assistant's recorder writes your history and logbook. This card means it has stopped, usually because its queue of pending writes grew too large for the remaining memory. Until Home Assistant restarts, nothing that happens gets saved to history: graphs go flat and the logbook stops.

**What to do:** restart Home Assistant. If it happens again, look in the log for the recorder's own message about why. A recorder that keeps stopping usually has too much to write: try excluding busy sensors from the recorder, or keeping less history.

Latency Sentinel clears the card itself once Home Assistant has restarted.

## History Falling Behind

Before the recorder stops, it often falls behind. Latency Sentinel lists that on the **Stalls** tab, for example "History 19.2 s behind for 20.5 s". A few seconds here and there is normal. Minutes, often, is a sign the recorder is struggling.
