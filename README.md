# Runway Sequence

Electronic strips for the tower, in EuroScope.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/Runway-Sequence/releases/latest) · [Manual in PDF](manual/Runway-Sequence-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Runway-Sequence/total?label=downloads)

![Runway Sequence](images/rsq-board.png)

## Install and use, in short

1. Download [`Runway-Sequence-Quick.exe`](https://github.com/pmlgdfp/Runway-Sequence/releases/latest/download/Runway-Sequence-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
2. Open EuroScope: it is already on.
3. The two lists appear on the radar. Type `.LFRSEQ` and press <kbd>Enter</kbd> to close or open **RWY Sequence**, and `.LFRDSEQ` for **DEP Sequence**.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

## Introduction

### What it is

**Runway Sequence** gives the tower two lists of electronic strips, side by side. Every aircraft has a strip.

- **DEP Sequence**: the parked departures, with a flight plan, waiting for the clearance or for the push.
- **RWY Sequence**: the moving aircraft. The departures after the push and the arrivals, from final to the stand. The red strip is the runway.

### What it is for

- Seeing at once who already has the clearance and who does not.
- Knowing by the colour whether a flight with a **CTOT** still has to wait or can go.
- Following each aircraft from the push until take-off, and from final to the stand.
- Putting arrivals and departures in order, by dragging the strips.
- Seeing the same lists as the other controllers who also have the plug-in.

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

## The two lists

### The parts

![DEP Sequence, on the left, and RWY Sequence, on the right](images/rsq-board-numbered.png)

| No. | What it is |
|---|---|
| **1** | **By departure time**, with or without clearance. |
| **2** | **CTOT**, in place of the departure time. The colour says whether it is time. |
| **3** | **CLR**: click it when you give the clearance. It turns green. |
| **4** | Cell for a letter of yours, for example the direction of the push or the taxi route (`E`, `W`). |
| **5** | **Above the red strip**: on the runway or in the air. There can be several; the one closest to the red strip is the next one. |
| **6** | **The red strip is the runway.** |
| **7** | **Below the red strip**: on the ground, moving. |
| **8** | Pull the corner to change the size. Both lists have one. |

### What each strip says

![At the top, a departure in the DEP Sequence. At the bottom, an arrival](images/rsq-strip-numbered.png)

| No. | What it is |
|---|---|
| **1** | Callsign, aircraft type and wake category. Clicking the **type** opens the flight plan. |
| **2** | Destination and stand. In an arrival it is the origin. Clicking the **destination** opens the flight plan too. |
| **3** | SID and runway. Clicking the **SID** opens the list. It can say **RWY HDG**, a heading (`HDG 230`) or a point (`DCT EVURA`). In an arrival it is the STAR and in a VFR flight it is the point or the circuit. |
| **4** | Requested level and squawk. In an arrival it is the cleared level. |
| **5** | Departure time or **CTOT** and, in the DEP Sequence, the **CLR** button. In an arrival it is the landing time. |
| **6** | Cell for the letter. Click it and type; the right button clears it. |

Departures are **blue** and arrivals are **yellow**.

## Step by step

### Giving the clearance

1. Look for the aircraft in the **DEP Sequence**. It enters by itself as soon as it sends its flight plan.
2. If something is missing, click the place of the **SID**, the **runway** or the **squawk**, even if it is empty, and choose from the list.
3. Read the clearance to the pilot and click **CLR**.

### The SID, RWY HDG and the route

Click the **SID** of a departure, in either list. The list of the SIDs of its runway opens.

![The list that opens when you click the SID and, beside it, the one that HDG... opens](images/rsq-sid.png)

- **A SID**: it goes into the flight plan, as in the EuroScope list.
- **RWY HDG**: the strip says **RWY HDG** instead of the SID, also on the other controllers with the plug-in. In EuroScope the heading of the runway is assigned, for those who do not have it. It goes away when you choose a SID, when the runway changes or when the approach gives another heading or a direct.
- **HDG...** and **DCT...**: a heading, or a point, for after take-off. The strip says, for example, `HDG 230` or `DCT EVURA` until the aircraft takes off, and it is assigned in EuroScope too. To remove it, open the same list and choose `---`.
- **Edit route...**: opens the flight plan of EuroScope, where you change the route.

After take-off, with **Radar Labels** and **Routes and Vectors** (or with **LPPC Tools**), the label goes on saying **RWY HDG** and the route is just the line ahead of the runway, with the times.

![A departure with RWY HDG, already in the air](images/rsq-hdg.png)

In a **VFR** flight, that cell shows the first point of the flight plan. Click it to choose **CIRCUIT** or a point, or **Write...** to type it yourself. **AUTO** goes back to the flight plan.

Clicking the **aircraft type** or the **destination** opens the flight plan straight away. With the mouse over them, the route appears on the bottom line of EuroScope.

### The CTOT

When a flight has a **CTOT**, it takes the place of the departure time, with a **C** in front (for example `C1143`). The strip is placed by the time at which it has to leave the stand.

| Colour | DEP Sequence | RWY Sequence |
|---|---|---|
| **Yellow** | Too early for the push. | Too early for take-off. |
| **Green** | Time to push. | Time to take off. |
| **Red** | Running out, or already gone. | Running out, or already gone. |

The take-off can be from 5 minutes before to 10 minutes after the CTOT. It turns red in the last 3 minutes. In the DEP Sequence, the colour already includes the taxi time.

The plug-in reads the CTOTs of the network from `viff-system.network`, once a minute, while you are connected.

### A departure, from the push to the air

1. Set the **PUSH** state in EuroScope, as always, or drag the strip onto the **RWY Sequence**: the **PUSH** state is set for you. The strip goes from one list to the other and takes its letter with it.
2. With **TAXI**, it stays below the red strip. Drag the strips to put them in the order in which they will leave.
3. With **LINE UP** or **TAKE OFF**, it goes above the red strip by itself. The other way round works too: drag it up and it gets **LINE UP**; drag it down and it goes back to **TAXI**.
4. After take-off, it leaves the list when the approach assumes the flight.

Above the red strip, the departures can have the **T/O** button. Click it when you clear the take-off: it turns green and the state becomes **TAKE OFF**. Another click goes back to **LINE UP**. The button appears by itself where Ground Radar has the runway alerts on (**CBM** on its bar) or with `.LFRVL`.

![A departure cleared for take-off](images/rsq-to.png)

The alerts of Ground Radar use these states. When they are right, **NO TOF CLR** appears only on an aircraft that takes off without a clearance.

A departure that returns to the stand goes back to the **DEP Sequence** 5 seconds later.

### Line up behind

With one aircraft on final and another one waiting, you can already give the **line up behind**. Drag the departure above the red strip and drop it **behind the arrival**, that is, above its strip.

![SAS2812 lines up after TAP1907 has landed](images/rsq-behind.png)

- The strip says **BEHIND** and the state is still **TAXI**.
- When the arrival has landed and passed the waiting aircraft, or has vacated the runway, that aircraft gets **LINE UP** by itself.
- If the arrival goes around, the strip still says **BEHIND** and you decide.
- Behind another departure it is the same: it gets **LINE UP** when the one ahead is already taking off.
- To line up before the arrival, drop the strip closer to the red one.

### An arrival

1. It enters the **RWY Sequence** by itself, above the red strip, shortly before it reaches final. A VFR flight enters when the tower assumes it.
2. When it vacates the runway, drag the strip below the red one.
3. It leaves by itself 5 seconds after it enters the stand.

To change the **stand**, click it and choose one from the list. The occupied ones say who is there. **AUTO** goes back to the automatic choice and **Write...** lets you type it. Any controller with the plug-in can change it, here or in the menu of Ground Radar, even if another controller has assumed the flight.

The arrivals can also have two buttons: **V**, visual approach, and **L**, cleared to land. They turn green when you switch them on. Type `.LFRVL` to put them there, and again to take them out.

![An arrival with **L** switched on](images/rsq-vl.png)

### Moving a strip

1. Press the left button on any part of the strip, except the cell for the letter, and drag. A white line shows where it will go.
2. Drop it. In the **DEP Sequence**, the others stay in order of departure time.

> [!NOTE]
> Clicking the callsign without dragging only selects the aircraft. The right button on the callsign removes the strip from the list: it comes back when the ground state of the flight changes.

### Size, place and many aircraft

Drag each list by its title bar. Pull the bottom corner: sideways it changes the size of the strips in both lists, downwards it changes how many fit.

When the strips at the bottom do not fit, the red one goes up to make room; when the ones at the top do not fit, it goes down. If some are still missing, the title bar says how many (for example `+4`). Click it to see the next ones.

## Commands

| Command | What it does |
|---|---|
| `.LFRSEQ` | Opens or closes the RWY Sequence. |
| `.LFRDSEQ` | Opens or closes the DEP Sequence. |
| `.LFRSEQ 90` | Size of the strips of both lists, in per cent (70 to 200). |
| `.LFRSEQ 6 14` | How many strips fit above and below the red one. |
| `.LFRDSEQ 12` | How many strips fit in the DEP Sequence (3 to 30). |
| `.LFRVL` | Puts the **V** and **L** buttons on the arrivals and **T/O** on the departures, or takes them out. |
| `.LFRFINAL 10` | Up to what distance, in NM, arrivals on final enter by themselves. With 0, they enter only when the tower assumes them. |
| `.LFRSYNC` | Switches the sharing with the other controllers on or off. |
| `.LFRTIDY` | Arranges the windows of the ground radar so that they do not cover the map or each other. |
| `.LFRAIRPORT XXXX` | Chooses the airport. |

## With other controllers

When more than one controller of the airport has the plug-in, each one moves only its own strips. You see the strips of the others, but you cannot drag them or write on them, except for the stand of an arrival.

| Position | Moves |
|---|---|
| **GND** | The **DEP Sequence** and what is below the red strip. It never puts strips above it. |
| **TWR**, with GND online | What is above the red strip. It pulls the departures up and sends the arrivals down. |
| **TWR**, without GND | Everything. |
| **APP**, **CTR** and others above | Everything, when there is nobody below them. |

A position without the plug-in, or with the lists closed, does not count: in that case, GND can also take the arrivals down.

What one changes by hand in the two lists appears on the others in 1 to 3 seconds: the order, the removed strips, the letter, the stand, **RWY HDG**, the heading or the point, **V**, **L** and **T/O**. Whoever connects later receives everything.

The clearance, the SID, the runway, the squawk and the **PUSH**, **TAXI** and **LINE UP** states are the ones of EuroScope: every controller sees them, with or without the plug-in.

## If something goes wrong

| Problem | What to do |
|---|---|
| A departure does not appear in the DEP Sequence. | Check that the pilot has already sent the flight plan and that the origin is your airport. If it already has **PUSH** or **TAXI**, it is in the RWY Sequence. |
| I cannot drag a strip. | Move the mouse over it: it says who can move it. With GND and TWR online, each one moves only its own strips. To move everything on your screen only, type `.LFRSYNC`. |
| I dragged the strip to the RWY Sequence and it did not go. | Another controller has the flight assumed. Only that controller can set **PUSH**. |
| I do not see any CTOT. | It appears only on the flights that the network gave one to. On many days there are none. |
| I removed a strip and it does not come back. | It comes back when the ground state of the flight changes, for example with a **PUSH**. |
| I still see the old list, with a yellow line. | You have another tool of this family in an older version. Install the new version of all the ones you use. |
| I see only one of the lists. | Type `.LFRSEQ` for the RWY Sequence or `.LFRDSEQ` for the DEP Sequence. |
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/Runway-Sequence/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Abbreviations

| Abbreviation | Meaning |
|---|---|
| CTOT | Calculated take-off time (slot) |
| EOBT | Estimated off-block time |
| SID | Standard instrument departure |
| STAR | Standard arrival route |
| TWR | Tower |
| VFR | Visual flight rules |

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `core/parts.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh Runway-Sequence
```

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
