# Runway Sequence

Electronic strips for the tower, in EuroScope.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/Runway-Sequence/releases/latest) · [Manual in PDF](manual/Runway-Sequence-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Runway-Sequence/total?label=downloads)

![Runway Sequence](images/rsq-board.png)

## Install and use, in short

1. Download [`Runway-Sequence-Quick.exe`](https://github.com/pmlgdfp/Runway-Sequence/releases/latest/download/Runway-Sequence-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
2. Open EuroScope: it is already on.
3. The window appears on the radar. Type `.LFRSEQ` and press <kbd>Enter</kbd> to close it or open it again.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

## Introduction

### What it is

**Runway Sequence** is a board of electronic strips for the tower. Every aircraft has a strip. At the top are the ones in the air, in the middle the ones on the runway and at the bottom the ones on the ground.

### What it is for

- Giving the clearance to the departures: all the aircraft on the ground with a flight plan appear on the board.
- Always knowing whether the runway is free (yellow line) or occupied (red line).
- Putting arrivals and departures in order, by dragging the strips.
- Being warned, with a sound, when someone enters the runway without clearance.
- Seeing the same list as the other controllers who also have the plug-in.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.
- A tower or ground position. It also works when connected as an observer, but then the strips move only on your screen.

## Installation

### What there is to download

Everything is on the project page, in [Releases](https://github.com/pmlgdfp/Runway-Sequence/releases/latest). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Runway-Sequence-Quick.exe`](https://github.com/pmlgdfp/Runway-Sequence/releases/latest/download/Runway-Sequence-Quick.exe) | Quick. Double-click it and it is done: it finds EuroScope, installs the tool and switches it on. Double-click it again to take it out. |
| [`Runway-Sequence-Setup.exe`](https://github.com/pmlgdfp/Runway-Sequence/releases/latest/download/Runway-Sequence-Setup.exe) | Normal. Installer where you choose the folder. |
| [`Runway-Sequence.zip`](https://github.com/pmlgdfp/Runway-Sequence/releases/latest/download/Runway-Sequence.zip) | The plug-in, this manual and the licences, to copy by hand. |
| [`Runway-Sequence.dll`](https://github.com/pmlgdfp/Runway-Sequence/releases/latest/download/Runway-Sequence.dll) | Only the plug-in. |

### The quick way

1. Close EuroScope.
2. Double-click **Runway-Sequence-Quick.exe** and accept the permission request of Windows. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. When it says **Done**, open EuroScope: **Runway Sequence** is already on in every profile of the package of your vACC.

> [!TIP]
> To take it out, open **Runway-Sequence-Quick.exe** again and answer **Yes**. If the vACC sends a new package and the tool no longer appears, open it too: it switches the tool on again.

### The normal way, with the installer

1. Close EuroScope.
2. Open **Runway-Sequence-Setup.exe**.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends. Then load the plug-in in EuroScope, as shown below.

### By hand

1. Close EuroScope.
2. Copy **Runway-Sequence.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### Loading the plug-in in EuroScope

Only for the normal way and by hand. The quick way already does this.

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **Runway-Sequence.dll**.
3. Click **Runway Sequence** in the list at the top. Below it, move the displays where you want to see it (for example, **Ground Radar display**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** open **Runway-Sequence-Quick.exe** of the new version, or close EuroScope and install over it. The positions of the windows are kept.

**To remove:** open **Runway-Sequence-Quick.exe** again and answer **Yes**. By hand: in **OTHER SET** > **Plug-ins...**, select **Runway Sequence**, press **Unload** and delete the file. EuroScope goes back to what it was.

### Which airport

The plug-in works with the airport of your callsign: with `LPPT_TWR` it is Lisbon, with `EGLL_GND` it is Heathrow. If the callsign does not tell (at a centre, for example), it uses the airport of the active runway in EuroScope.

To choose by hand, type `.LFRAIRPORT` and the ICAO code, for example `.LFRAIRPORT EGLL`. `.LFRAIRPORT` alone goes back to automatic.

The strips serve **one runway at a time**: the one that is active in EuroScope.

## The board

### The parts of the board

![The strip board, with an aircraft on the runway](images/rsq-board-numbered.png)

| No. | What it is |
|---|---|
| **1** | **In the air**: above the line. The one closest to the line is the next one. |
| **2** | **V** is visual approach and **L** is cleared to land. They turn green when you switch them on. |
| **3** | Cell for a letter of yours (for example `E`, `W` or `L`). |
| **4** | The **runway line**, with its name. Yellow is free, red is occupied. |
| **5** | **On the runway**: the strip is inside the red. |
| **6** | **On the ground, already moving**: START UP, PUSH, TAXI, and the arrivals that have vacated the runway. |
| **7** | **On the ground, parked**: by departure time. |
| **8** | **CLR**: green when the clearance has been given. |
| **9** | Pull the corner to change the size. |

### What each strip says

![A departure strip](images/rsq-strip-numbered.png)

| No. | What it is |
|---|---|
| **1** | Callsign, aircraft type and wake category. |
| **2** | Destination and stand. In an arrival it is the origin. |
| **3** | SID and runway. In an arrival it is the STAR. |
| **4** | Requested level and, below it, the cleared one. |
| **5** | Squawk and, below it, the QNH. |
| **6** | Departure time and the **CLR** button. In an arrival it is the landing time, with **V** and **L**. |
| **7** | Cell for the letter. |

What is still missing appears in grey, with its name: `ST`, `SID`, `RWY`, `CFL`, `SSR`.

| Colour | Who it is |
|---|---|
| Blue | Departure. |
| Yellow | Arrival. |
| Flashing red | The aircraft that caused the alert. |

## Step by step

### Giving the clearance

1. Look for the aircraft in the lower part. It enters by itself as soon as it sends its flight plan.
2. Click what is missing: **SID**, **RWY**, **CFL** or **SSR**. The list opens for you to choose.
3. Read the clearance to the pilot and click **CLR**: it turns green.

### A departure, until it is in the air

1. With **START UP**, **PUSH** or **TAXI**, the strip goes up, next to the runway.
2. With **LINE UP** or **TAKE OFF**, it goes to the runway and the line turns red. You can also drag it there.
3. When it takes off, it goes to the upper part by itself and the line turns yellow again.

### An arrival

1. It enters at the top when the tower assumes the flight, or by itself at 10 NM on final.
2. Press **L** when you clear it to land.
3. On landing, it goes to the runway by itself.
4. When it vacates the runway, it goes down to the ones on the ground. When it stops at the stand, it leaves the board.

If the pilot sends the flight plan of the next flight, the strip comes back, now as a departure.

### Moving a strip

1. Press the left button on the strip and drag. A copy follows the mouse.
2. Drop it where you want it. It stays in that place, and so do the ones above it.

> [!NOTE]
> Clicking a strip without dragging selects the aircraft. The right button removes the strip from the board.

### The runway alert

![The alert: the line flashes with the callsign of who entered](images/rsq-alert.png)

The alert appears in two cases: someone **enters the runway without a strip there**, or someone **lands with the runway occupied and without L switched on**. The line flashes, the callsign appears and a sound is heard.

1. First, sort it out with the pilot.
2. If the entry is accepted, drag the strip to the runway: the alert ends. For an arrival, pressing **L** is enough.
3. To stop only the sound, click the line.

> [!WARNING]
> The alert is only a help, and it sees only what VATSIM transmits. Always look at the ground radar and at the runway.

### Choosing the stand

1. Click the stand (or `ST`).
2. Choose one from the list. The occupied ones say who is there.
3. **AUTO** goes back to the automatic choice; **Write...** lets you type it.

### Many aircraft

When they do not all fit, the runway line goes up to make room below. If some are still missing, the line says how many (for example `+4`) and the mouse wheel scrolls the list.

### Size and place

Drag the board by its title bar and pull the bottom corner to change its size.

## Commands

| Command | What it does |
|---|---|
| `.LFRSEQ` | Opens or closes the board. |
| `.LFRSEQ 90` | Size of the strips, in per cent (70 to 200). |
| `.LFRSEQ 5 15` | How many strips fit above and below the line. |
| `.LFRRWY` | Switches the runway alert on or off. |
| `.LFRFINAL 10` | Distance, in NM, at which arrivals enter by themselves. With 0, they enter only when the tower assumes them. |
| `.LFRSYNC` | Switches the sharing with the other controllers on or off. |
| `.LFRTIDY` | Arranges the windows of the ground radar so that they do not cover the map or each other. |
| `.LFRAIRPORT XXXX` | Chooses the airport. |

### Shared between controllers

With the plug-in on two or more controllers of the same airport, what one changes by hand appears on the others in 1 to 3 seconds: the order, the removed strips, the letter, the stand, **V** and **L**. Whoever connects later receives the whole list.

## If something goes wrong

| Problem | What to do |
|---|---|
| A departure does not enter the board. | Check that the pilot has already sent the flight plan and that the origin is your airport. |
| I removed a strip and it does not come back. | It comes back when the ground state of the flight changes, for example with a **PUSH**. |
| The alert sounds when it should not. | Put the strip on the runway before you clear the entry, or switch the alert off with `.LFRRWY`. |
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/Runway-Sequence/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Abbreviations

| Abbreviation | Meaning |
|---|---|
| APP | Approach |
| CFL | Cleared flight level |
| EOBT | Estimated off-block time |
| QNH | Altimeter pressure setting |
| RFL | Requested flight level |
| SID | Standard instrument departure |
| STAR | Standard arrival route |
| TWR | Tower |
| VFR | Visual flight rules |

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `mod199.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh Runway-Sequence
```

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
