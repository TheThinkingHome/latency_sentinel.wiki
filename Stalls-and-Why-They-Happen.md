A stall is a moment when Home Assistant stopped answering, for a tenth of a second or more. While a stall lasts, nothing else in Home Assistant moves: a button press, a motion sensor, or a timer waits its turn.

## The Stalls Tab

The figures at the top show how many stalls there were, how long Home Assistant was held up in all, the longest one, and how many times a person was kept waiting. Below, stalls are listed newest first, with how long each lasted and what was running. Stalls of half a second or more appear in yellow, and a second or more in red.

A long stall is the redline. Many short stalls from one cause are the odometer: they add up, and the **Causes** tab totals them.

Stalls during startup are counted apart. Home Assistant is always slow for a minute or two after a restart, and that isn't a fault.

The chips filter the list: by length, by kind, or by what was running.

## Why It Happened

Each stall explains, in plain words, what the integration was doing:

- **starting a process:** running a command, such as a Command Line sensor or a Shell Command.
- **rendering a template**
- **reading the data it received:** a feed or a reply from a device or a cloud service.
- **calculating**
- **waiting on the network**
- **reading or writing a file**
- **using a database**
- **writing to the log**
- **saving its data**
- **sending updates to open dashboards**
- **loading code:** often right after an update.
- **many things waiting at once:** work piling up faster than Home Assistant can get through it.

Where it can, the stall also names what it was working on, such as "on Garage temperature", so you know which sensor or action to check. It reads only names, never commands or settings, which can hold a password.

**Python, garbage collection** means Python stopped everything to clear out memory, and that took half of the stall or more. The integration named beside it, as in "while ESPHome was running", only happened to be busy at the time. See [Garbage Collection](Garbage-Collection) for how to make them shorter.

**Home Assistant paused** means nothing in Home Assistant was working at all. Most often the computer was too busy with other programs, or other virtual machines, to give it any time. An integration that locks everything while it waits on a disk looks the same. Check the computer first.

Backups, restarts, reloads, and updates are listed right among the stalls, so a stall during one is easy to spot. A stall that came while one of Home Assistant's own backups ran is marked "during a backup": a backup reads the whole disk, so anything waiting on the disk slows down.

## Details

Press a stall's time to see it in full on **Details**: what was running, what it was working on, why, and the automations it held up.

When work was piling up, **Whose Work Was Waiting** lists the three sources with the most, then the rest together as "Other sources". "Not counted" joined the line later, or stood too far back in it. Together they add up to the most that was waiting.

## Felt or Not

Most stalls go unnoticed, because nobody was waiting. A stall that held a command you sent, or an automation set off by a person or a sensor, is marked "felt at a switch" from a quarter of a second, or "felt everywhere" from a second. The **Felt by Someone** figure counts the commands and automations held that way.
