A stall is a moment when Home Assistant stopped answering, for a tenth of a second or more. During a stall, nothing else in Home Assistant happens: a button press, a motion sensor or a timer waits until it ends.

## The Stalls Tab

The figures at the top say how many stalls there were, how long Home Assistant was held up in all, the longest one, and how many times a person was kept waiting. Below, each stall is listed newest first, with how long it lasted and what was running. Stalls of half a second or more are shown in yellow, and a second or more in red.

A long stall is the redline. Many short stalls from one cause are the odometer: they add up, and the **Causes** tab totals them.

Stalls while Home Assistant starts are counted apart. Every Home Assistant is slow for a minute or two after a restart, and that isn't a fault.

The chips filter the list: by length, by kind, or by what was running.

## Why It Happened

Each stall says, in plain words, what the integration was doing:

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
- **loading code:** often just after an update.
- **many things waiting at once:** work piling up faster than Home Assistant can get through it.

Where it can, the stall also names what it was working on, such as "on Garage temperature", so you know which sensor or action to look at. It reads only names, never commands or settings, which can hold a password.

Backups, restarts, reloads and updates are listed among the stalls, so a stall during one is easy to spot. A stall that came while one of Home Assistant's own backups ran is marked "during a backup": a backup reads the whole disk, so anything that waits on the disk slows down.

## Details

Press a stall's time to see it in full on **Details**: what was running, what it was working on, why, and the automations it held up.

## Felt or Not

Most stalls go unnoticed, because nobody was waiting. A stall that held a command you sent, or an automation a person or a sensor set off, is marked "felt at a switch" from a quarter of a second, or "felt everywhere" from a second. The **Felt by Someone** figure counts the commands and automations held that way.
