Python, which Home Assistant runs on, stops now and then to look through everything in memory for things nothing uses anymore, and throws them out. That's garbage collection. While it works, all of Home Assistant waits: a light, a button, and a dashboard all sit still until it's done.

It's normal, and you can't turn it off. What matters is how long each one takes.

## Is Mine Too Long?

Open the **Causes** tab and find **Python, garbage collection**. Look at **Longest** and **Typical**:

| How long | What it means |
|---|---|
| Under 0.25 s | You won't notice it. |
| 0.25 s to 1 s | A light may answer a touch late, now and then. |
| Over 1 s | Anyone who presses a switch at that moment will feel it. Worth shortening. |

## Why It Takes Long

Python has to look through everything Home Assistant keeps in memory, not only the garbage. So the more it keeps, the longer the wait. Three things add up:

- **How much you run.** Every integration, device, and entity you set up takes some memory, used or not.
- **How fast your computer is.** The same house takes longer on a Raspberry Pi than on a mini-PC.
- **An integration that keeps too much.** Some hold on to more and more as the days pass.

Latency Sentinel can't say which integration the memory belongs to. Neither Python nor Home Assistant reports it.

## Don't Blame the Integration Beside It

A stall may read "Python, garbage collection, while ESPHome was running". ESPHome just happened to be busy when Python decided it was time. It could have been anyone.

## How to Make It Shorter

1. **Delete the integrations you don't use.** Go to **Settings > Devices & services**, open the integration, and press **Delete** in its ⋮ menu. An integration you downloaded but never set up isn't the problem.
2. **Disable the entities you don't use.** Some devices bring dozens. A disabled entity isn't loaded.
3. **Restart Home Assistant,** then look at **Causes** again the next day.
4. **See whether it grows.** Write down the longest one the day after a restart, and again a week later. About the same means your house is simply that big. Much longer means something is holding on to memory.
5. **Find what's growing.** Disable one integration you suspect, restart, and give it the same week. Start with the custom ones, the last you added first.

If it's still over a second after that, the computer is the limit.
