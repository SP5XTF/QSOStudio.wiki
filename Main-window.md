# Main window

```
┌──────────┬────────────────────────────────────────────────────────┬─────────┐
│          │ Radio bar: radio, mode, VFO │ frequency │ S-meter      │ TX      │
│  Menu    ├──────────────────────────────────────────┬─────────────┴─────────┤
│ (side-   │ New QSO form              │ Station info │                       │
│  bar)    ├──────────────────────────────────────────┤  Station card with map│
│          │ Log (table)                              │                       │
│          ├──────────────────────────────────────────┴───────────────────────┤
│          │ Function panel: DX Cluster, POTA, FT8, CW…                        │
└──────────┴──────────────────────────────────────────────────────────────────┘
```

## Menu (sidebar)
| Section | Items |
|---|---|
| Log | Log, Add QSO, Contest, Statistics, QSO map, Awards, QSL confirmations, Print QSL, Online services |
| File | Import / export ADIF, Back up now, Restore from backup |
| Spots | DX Cluster, POTA / SOTA / WWFF, Bandmap, ON4KST chat, Alerts |
| Modes | FT8/FT4, CW, RTTY, PSK31/63, SSTV, Voice keyer |
| Tools | RF scope (radio waterfall), Satellites, QO-100, Repeaters, Rotator, Propagation, Who hears me, Antenna SWR sweep, Audio spectrum |
| Presets | Station profile, Radios, Audio, CAT log, Configuration |

Items work in three ways: a **panel** opens at the bottom of the window (e.g. DX Cluster, FT8), a **log command**
opens a sheet (e.g. Statistics, Import ADIF), a **window** opens separately (e.g. Radios, SWR sweep).
Clicking **Log** hides the bottom panel. At the bottom of the sidebar are the active radio, frequency and UTC clock.

## Radio bar
- **Left part**: radio selection, *Connect/Disconnect*, settings, band, mode, **VFO A/B**, **MAIN/SUB** and **⇅**
  (swap receivers), connection status. Dot: green – connected, orange – waiting for a reading, grey – none.
- **Middle**: the frequency. The mouse wheel over a digit tunes by that digit's value. Below it an entry field:
  `7.074`, `144.300`, `1296.200` (MHz with a dot), `14074` (kHz), `7074000` (Hz).
- **Right part**: the meter – S-meter while receiving, power (W) and SWR while transmitting. The dashed needle shows
  the signal peak; set the hold time with a **right-click** on the meter (1–5 s or until PTT is pressed).
- **Band buttons** 160 m – 23 cm remember the last frequency and mode on each band.
- Next to it: the **TX panel** – see [[Transmitting and safety]].

Without a radio (*No radio (manual)*) the frequency and mode from the bar go into the log just as from a radio.

## New QSO form
1. Mode, band/frequency, **call**, RST sent and received.
2. Name, QTH, locator.
3. Start time (UTC) with ▶ "now", duration with ■ (stops the QSO end time), *Save*, *Clear*, *Web* (QRZ.com),
   *Add manually…* (a QSO with a different date, from another radio).
4. Notes.

The **station info** box next to it: flag and country, continent, CQ/ITU zones, distance, bearing (short and long
path), the station's local time, "New station" or the number of earlier QSOs. After three characters are typed, the
log table is filtered to that call.

## Log
Search (call, country, name), band, mode and period filters, confirmed/unconfirmed. Double-click edits, the right-click
menu offers, among other things, preparing a DX Cluster spot. The log file path: tooltip of the QSO counter.

## Station card
Data from QRZ/HamQTH, photo (hover – enlarge), path map. Change its width with the **handle on the left** (double-click
– default), hide the card with the toolbar button.
The card can be detached to a **separate window** (e.g. a big map on a second monitor): the detach button in the card
header or *Tools → Station card in a separate window*. Closing that window or *Back to main window* returns the card to
the main window; the *Station card* toolbar button opens the detached window. The same applies to the Log in a
separate window.

## Function panel
The **handle above the panel** changes its height, double-click or ⌄ hides the panel. The panel takes at most 40 % of
the window height; on a small screen the log shrinks first. The *Panel* toolbar button shows and hides the panel.

## Appearance
Dark theme. On macOS 26 (built with Xcode 26) the cards use the system glass, on older systems a blurred background.
The log can also be opened in a separate window (⌥⌘L), e.g. on a second monitor.

## Panels in separate windows
Spots (DX Cluster, POTA), Bandmap, Alerts, Propagation and Audio spectrum open as **separate windows** by default –
you can place them next to the main window or on a second monitor. The other panels (FT8, CW, RTTY, PSK, SSTV,
Contest, Audio) appear at the bottom of the main window.

- **Detach**: the button with a small window in the panel header, or right-click the item in the sidebar →
  *Open in a separate window*.
- **Attach**: in the panel window the *Back to main window* button, or right-click → *Show at the bottom of the main
  window*.
- All settings at once: **Configuration → Program → Panels in separate windows**.
- FT8 in a separate window shows the waterfall above the lists (the main window keeps the log).

## Log and station card in separate windows
In the top right corner of the log and the bottom right corner of the station card (QRZ, map) there is a small ⧉
button – it moves them to a separate window (the log also with the *Logbook in a separate window* toolbar button). The
main window keeps the radio and the form, and you place the log, map and panels (FT8, CW, Satellites…) wherever you
like – e.g. on a second monitor. Detached windows open together with the program; the **Back to main window** button
(in the log / card window or in the bar where the log was) returns them to the main window. A QSO selected in the
detached log is shown in the station card.

## Tabs and window layouts
Panel and tool windows (FT8, DX Cluster, RF scope, Satellites, Log, Station card, Who hears me, SWR sweep, CAT log…)
can be **grouped into tabs** – like tabs in Finder or Safari:

- **Drag** a window by its tab (the bar below the title) onto another window's tab bar – you get one window with tabs.
  A tab dragged out of the window becomes a separate window again.
- The tab menu (the ⧉ icon in the window header): *Attach as a tab to…*, *Detach this tab*, *Merge all windows into
  tabs*, *Split all tabs*, show / hide the tab bar.
- **Window → Merge all windows into tabs** (⌥⌘G), **Split all tabs**.
- **Window → Tab bar in panel windows** – the tab bar is visible also with a single window (needed for dragging);
  when off, you join windows from the tab menu. The main window does not join tabs.

**Window layouts** (*Window → Window layouts*) remember the whole desktop under a name, e.g. *FT8*, *CW contest*,
*Satellites*:

- *Save current layout…* – which panels are in separate windows, which windows are open, their position and size
  (also on a second monitor), tab groups (order and selected tab) and the main window: position, bottom panel, its
  height and the station card. The same name replaces the saved layout.
- Switching: choose from the menu or **⌥⌘1 … ⌥⌘9** (order in the list). Windows not in the layout close, missing
  ones open, then positions and tabs are restored.
- *Replace with current layout*, *Delete layout*.
- *Restore last layout at launch* – the layout saved when the program quits comes back at the next launch (with tabs).
