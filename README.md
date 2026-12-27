# Runway Sequence

Electronic strips for the tower, in EuroScope.

**English** · [Português](README.pt.md) · [Download](download) · [Manual in PDF](manual/Runway-Sequence-Manual-EN.pdf)

![Runway Sequence](images/rsq-board.png)

## Install and use, in short

1. Download [`Runway-Sequence-Setup.exe`](download/Runway-Sequence-Setup.exe?raw=true), close EuroScope and open the installer. Choose the **Plugins** folder of the package of your vACC.
2. Open EuroScope: **OTHER SET** > **Plug-ins...** > **Load** > **Runway-Sequence.dll**. In the same window, move your displays to the list **Allowed to draw on types**.
3. The window appears on the radar. Type `.LFRSEQ` and press <kbd>Enter</kbd> to close it or open it again.

## Introduction

### What it is

**Runway Sequence** is a board of electronic strips for the tower position. Every aircraft and every vehicle has a strip, and the board shows at a glance who is in the air, who is on the runway and who is on the ground.

### What it is for

- Always knowing whether the runway is free (yellow bar) or occupied (red bar).
- Putting arrivals and departures in order, by dragging the strips.
- Being warned, with a sound, when someone enters the runway without a strip there.
- Seeing the same list as the other controllers who also have the plug-in.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.
- A tower or ground position. The plug-in also works when connected as an observer, but then the strips move only on your screen.

## Installation

### What there is to download

Everything is on the project page, in the folder [`download`](download). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Runway-Sequence-Setup.exe`](download/Runway-Sequence-Setup.exe?raw=true) | Installer. This is the easiest way. |
| [`Runway-Sequence.zip`](download/Runway-Sequence.zip?raw=true) | The plug-in, this manual and the licences, to copy by hand. |
| [`Runway-Sequence.dll`](download/Runway-Sequence.dll?raw=true) | Only the plug-in. |

### With the installer

1. Close EuroScope.
2. Open **Runway-Sequence-Setup.exe**. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends.

### By hand

1. Close EuroScope.
2. Copy **Runway-Sequence.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### Loading the plug-in in EuroScope

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **Runway-Sequence.dll**.
3. Click **Runway Sequence** in the list at the top. Below it, move the displays where you want to see it (for example, **Ground Radar display**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** close EuroScope and install over it, or replace **Runway-Sequence.dll** with the new one. The positions of the windows are kept.

**To remove:** in **OTHER SET** > **Plug-ins...**, select **Runway Sequence**, press **Unload** and delete the file. EuroScope goes back to what it was: none of its files are changed.

### Which airport

The plug-in works with the airport of your callsign: with `LPPT_TWR` it is Lisbon, with `EGLL_GND` it is Heathrow. If the callsign does not tell (at a centre, for example), it uses the airport of the active runway in EuroScope.

To choose by hand, type `.LFRAIRPORT` and the ICAO code, for example `.LFRAIRPORT EGLL`. `.LFRAIRPORT` alone goes back to automatic.

The strips serve **one runway at a time**: the one that is active in EuroScope.

## The board

### The three parts

![The strip board](images/rsq-board-numbered.png)

| No. | What it is |
|---|---|
| **1** | **Airborne**: who is in the air. Arrivals, and departures that have already taken off. |
| **2** | A **strip**. Drag it to move it. |
| **3** | **Stand** of the arrival: click to choose another one. |
| **4** | **V** is visual approach and **L** is cleared to land. They turn green when you switch them on. |
| **5** | Free cell: click and type a letter (for example `E`, `W` or `L`). |
| **6** | **Runway**: yellow is free, red is occupied. The strips of who is on the runway are just below it. |
| **7** | Green strip of a **vehicle**. |
| **8** | **On Ground**: who is on the ground, off the runway. |
| **9** | Pull the corner to change the size. |

### What each strip says

![A departure strip](images/rsq-strip-numbered.png)

| No. | What it is |
|---|---|
| **1** | Origin, callsign and destination. |
| **2** | Aircraft type and wake category, squawk and flight plan speed. |
| **3** | Levels: at the top the present one, with the arrow (up is departure, down is arrival); in large letters the cleared one; at the bottom the requested one. |
| **4** | Departure: runway, stand and QNH. `ST` means that it does not have a stand yet. |
| **5** | **CLR**, the clearance: click to mark it as given (it turns beige). Below it, the SID. |
| **6** | Free cells, for the letters you want. |
| **7** | Three points of the route, with the time at each one. The EOBT is in green. |
| **8** | Arrival: runway, stand and QNH. In a departure it stays grey. |
| **9** | Code of the controller who has the aircraft and, above it, the flight rules when it is not IFR from start to end: `V`, `Y` or `Z`. |

| Colour | Who it is |
|---|---|
| Blue | Departure. |
| Teal and beige | Arrival. |
| Yellow | Local flight: leaves from and arrives at the same airport. |
| Green | Vehicle. |

## Step by step

### Moving a strip

1. Press the left button on the strip and drag. A copy follows the mouse.
2. Drop it in the new place: another position of the list, the **Runway** bar or another part of the board.

> [!NOTE]
> Clicking a strip without dragging selects the aircraft. The right button removes the strip from the board.

### A departure, from start to end

1. When you set **PUSH** or **TAXI**, or when the tower assumes the flight, the strip enters **On Ground** by itself.
2. Clearance given? Click **CLR**.
3. For line-up, set the state **LINE UP** or **TAKE OFF** (or drag the strip to the runway). The bar turns red.
4. When the aircraft takes off, the strip moves to **Airborne** by itself and the bar turns yellow again.

### An arrival

1. The strip enters **Airborne** when the tower assumes the flight, or by itself at 10 NM on final.
2. Press **L** when you clear it to land.
3. On landing, the strip moves to the runway by itself.
4. When the aircraft vacates the runway, it moves to **On Ground**. When it stops at the stand, it leaves the board.

### Runway inspection with the follow me car

![The vehicle on the runway: the bar turns red](images/rsq-vehicle.png)

1. Right-click **Airborne**, **On Ground** or the runway bar.
2. Type the name of the vehicle and what it will do, for example `NAVMAN1 follow me`, and press <kbd>Enter</kbd>.
3. When you clear it to enter, drag its strip to the **Runway** bar.
4. At the end, drag it to **On Ground**, or remove it with the right button.

### The runway alert

![The alert: the bar flashes with the callsign of who entered](images/rsq-alert.png)

The alert appears in two cases: someone **enters the runway without a strip there**, or someone **is about to land with the runway occupied**. The bar flashes, the callsign appears and a sound is heard.

1. First, sort it out with the pilot or the vehicle.
2. If the entry is accepted, drag the strip to the runway: the alert ends.
3. To stop only the sound, click the bar.

> [!WARNING]
> The alert is only a help, and it sees only what VATSIM transmits. Always look at the ground radar and at the runway.

### Choosing the stand

1. Click the stand box (or `ST`).
2. Choose one from the list. The occupied ones say who is there.
3. **AUTO** goes back to the automatic choice; **Write...** lets you type it.

### Size and place

Drag the board by its title bar and pull the bottom corner to change its size. With many strips, the board shrinks by itself so that it does not cover the other windows. If they still do not all fit, `+2` (or another number) appears to the right of **On Ground**.

## Commands

| Command | What it does |
|---|---|
| `.LFRSEQ` | Opens or closes the board. |
| `.LFRSEQ 90` | Size of the strips, in per cent (60 to 200). |
| `.LFRRWY` | Switches the runway alert on or off. |
| `.LFRFINAL 10` | Distance, in NM, at which arrivals enter by themselves. With 0, they enter only when the tower assumes them. |
| `.LFRTIDY` | Arranges the windows of the ground radar so that they do not cover the map or each other. |
| `.LFRAIRPORT XXXX` | Chooses the airport. |

### Shared between controllers

With the plug-in on two or more controllers of the same airport, what one changes by hand appears on the others in 1 to 3 seconds: the order, the removed strips, the letter, the stand, **V**, **L** and the vehicles. Whoever connects later receives the whole list.

## If something goes wrong

| Problem | What to do |
|---|---|
| A departure does not enter the board. | It needs a ground state (**PUSH**, **TAXI**, **LINE UP** or **TAKE OFF**), or to be assumed by the tower. |
| I removed a strip and it does not come back. | It comes back when the ground state of the flight changes, for example with a new **PUSH**. |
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
| FOD | Foreign object debris |
| QNH | Altimeter pressure setting |
| RFL | Requested flight level |
| SID | Standard instrument departure |
| TWR | Tower |
| VFR | Visual flight rules |

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `mod199.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh Runway-Sequence
```

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
