# Spots: DX Cluster and POTA

## DX Cluster
Menu **Spots → DX Cluster**. Ready-made nodes (among them `dxcluster.pl:7300`), login with your call from the
Station profile, automatic connection at startup, hiding stations already worked on this band.

**Extra nodes (up to 3)** – the *Extra nodes* button next to *Connect* (also Settings → DX Cluster): e.g. RBN CW,
RBN FT8 and a second DXSpider at the same time. Each has its own address, port, call, password, a *Connect* button and
a *Connect automatically* option (connect at startup).
Spots from all nodes go into one list – the same call on the same frequency (±1 kHz) within 10 minutes is one spot.
The console, commands and spots you send apply to the main node.

**Filters – multi-select tiles:**
- **Bands**: *All*, *Mine* (the radio's band) or any bands at once – e.g. only 20, 17, 15, 12 and 10 m for your antenna.
- **Modes**: *CW*, *Phone*, *Digital* – e.g. only CW + phone; the *digital* menu narrows it down to FT8, FT4, RTTY…
- **Continents**: where the spotter is (e.g. only spots from Europe – what can be heard here) and where the DX station is.
- The selection is remembered; the "x of y spots" counter shows how many spots were filtered out.

- **Clicking a spot** tunes the radio and puts the call into the form (the *Click tunes the radio* switch; when off,
  a click only fills in the call). **Double-click** or the **↑↓ arrows** in the list always tune the radio
  (in digital modes – to the FT8/FT4 dial frequency).
- **Set the mode when tuning** – the mode follows the band plan: CW and DATA in their segments, phone LSB below
  10 MHz and USB above, **FM** in the repeater and simplex segments on 10 m, 6 m, 4 m, 2 m, 70 cm and 23 cm.
- Spots outside the radio's range do not retune it, but the call goes into the form.
- The node console lets you send commands (e.g. `sh/dx 20`). To spot your own QSO, use the right-click menu in the
  log → *Send SPOT…*.

## POTA
Menu **Spots → POTA**. Active activations from the public pota.app API, refreshed automatically. A click tunes the
radio and fills in the call and park reference – the saved QSO has the fields `SIG=POTA`, `SIG_INFO`, `POTA_REF`.
Bands are selected with tiles as in the DX Cluster – several at once (e.g. 20–6 m); each band shows its spot count.
The ↑↓ arrows in the list tune the radio right away.

## SOTA and WWFF
The **POTA / SOTA / WWFF** tab shows, besides POTA parks, also spots of **SOTA summits** (SOTAwatch) and **WWFF areas**
(Spotline) from the last hour – the *SOTA* and *WWFF* switches below the filters. The program (POTA / SOTA / WWFF) is
shown as a coloured label next to the reference; the *Source* filter narrows the list to one program, and *Program*
to a country / association (SP, SPFF, SP/BZ…).
A click tunes the radio and puts the call into the form, and the reference is saved in the QSO:
POTA – `SIG=POTA`, `POTA_REF`; SOTA – `SOTA_REF`; WWFF – `SIG=WWFF`, `WWFF_REF`.
"New" (purple reference) is worked out from the log for each program. SOTA/WWFF spots also appear on the bandmap and
in alerts.

## ON4KST chat
The **ON4KST chat** panel (the *Spots* group) – the VHF and microwave chat (www.on4kst.org). Choose a room (50/70 MHz,
144/432 MHz, microwaves, EME…), enter the call and password of your ON4KST account (the password goes to the keychain)
and *Connect*. The locator from the station profile is sent to the chat (`/set qra`).
- Messages with your call are red; they play the alert sound and show a macOS notification (*Sound on my call*).
- The list of stations with locator, distance and bearing (sorted by distance); a grey call – station away.
- Double-click a station – a message to that station only (`/cq CALL`); right-click – the call to the log form or
  turning the antenna to the station's bearing (when a rotator is connected).
- Text starting with `/` is sent as a server command (e.g. `/sh us`).

## Bandmap
Menu **Spots → Bandmap**. A vertical scale of the band the radio is on, with a coloured band plan (simplified IARU
Region 1: CW, digital modes, phone, FM, beacons, satellites), a red line at the radio's frequency and spots from the
DX Cluster (coloured by mode) and POTA (green). Spots older than 15 minutes are dimmed.

- **Clicking a spot** – tuning and the call to the form (as in the cluster or POTA panel).
- **Clicking the scale** – tunes the radio to that frequency.
- **Mouse wheel** scrolls the view (turns off *Follow radio*); range from 25 kHz to the whole band; on VHF 500 kHz by
  default.
- You can choose a band other than the radio's; *Spots from* – how old spots to show (10 min – 2 h).
- **Part** – *Whole band*, *CW*, *Digital* or *Phone*: the chosen segment of the band plan over the full height, e.g.
  just the CW segment, where the spots are not squeezed together.

The band plan is a guide only – the current IARU / national society band plan applies.

## Alerts
Menu **Spots → Alerts** (the bell in the panel header). Types: watched call, new DXCC entity, unconfirmed entity (also
per band), new POTA park, someone is calling me (FT8), new QSL confirmations. Sources: DX Cluster, FT8/FT4, POTA, QSL.
An alert can play a sound and show a macOS notification; clicking an alert works like clicking a spot.

**Satellite pass** – an alert before the start of a pass of a favourite satellite (star in the Satellites panel): in the
alert settings, how many minutes in advance (2–30, default 5) and from what maximum elevation (10°–60°, default 20° –
the higher, the closer overhead). The alert gives the time, elevation, direction, duration and frequency; clicking it
opens the Satellites panel with that satellite. One alert per pass.
