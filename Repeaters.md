# Repeaters

The **Repeaters** panel (*Tools* menu) – a repeater database with a map, radio tuning over CAT and logging QSOs
"via repeater".

## Data sources
| Source | Coverage | How |
|---|---|---|
| **przemienniki.net** | Poland | RXF export – with the administrator's (SQ5LWN) permission |
| **HearHam** (hearham.com) | worldwide (mostly USA, part of Europe) | free JSON API |
| **File** | any | import of CHIRP CSV, KML, GPX |

The databases are downloaded when the panel is first opened and refreshed weekly (the ⟳ button – right away); they
are stored on disk, so the list and map work without internet. The **Sources** menu turns sources on and off and
shows how many repeaters each has.

**Importing a file** – *Import…*:
- **CHIRP CSV** – e.g. an export from RepeaterBook (website → CHIRP export), przemienniki.net or a file from CHIRP.
  CHIRP does not store the location, so such repeaters are on the list, but on the map only when the comment
  contains a locator.
- **KML / GPX** – map points; frequency, offset and tone are taken from the point's name or description
  (e.g. "SR5W 145.650 -0.6 88.5").

RepeaterBook is not downloaded automatically – since 2026 its API requires permission and a token; RepeaterBook data
can be loaded as a CHIRP CSV file.

## List and map
- Filters: band (2 m, 70 cm, other), mode (FM, DMR, C4FM, D-STAR, EchoLink), **radius** from your locator
  (25–500 km or all), *Working only*, *Favourites* (star) and search by call, QTH or frequency (search ignores the
  radius limit).
- The list is sorted by distance; each row shows call, mode, QTH, output, offset, tone and distance.
- The map groups nearby points (number in a circle – click to zoom in); 2 m – blue, 70 cm – orange, your station –
  a green house. Clicking a point selects the repeater on the list.

## Tuning the radio
- **Listen** – radio on the repeater output, FM, simplex, no tone.
- **Set up to work** – the way you set up a repeater in the radio: receive on the output, **duplex DUP− / DUP+**
  with the repeater offset and tone with **FM-TSQ** squelch (the radio sends the tone and opens the squelch only on
  that tone). Cross-band repeater (offset over 20 MHz) – split VFO A/B.
- **Done** – simplex without tone.

| Radio | Duplex | Offset | Tone |
|---|---|---|---|
| Icom (CI-V) | 0F 11 / 0F 12 | 0D | 1B 00 / 1B 01, TSQL 16 43 01 |
| Yaesu (FT-991A, FT-710…) | OS0 | from the radio settings (ARS / band menu) | CN, CT01 (TSQL) |
| Kenwood | OS | OF | CN, CT1 (TSQL) |
| FT-817 / 857 / 897 | 09 | F9 | 0B, 0A 2A (TSQL) |
| Hamlib / rigctld (CAT2RIG) | R | O | ctcss_sql, TSQL |

Digital repeaters (DMR, C4FM, D-STAR) – over CAT only listening on the output in FM; set the digital mode in the radio.

## Log
*QSOs from the entry form via this repeater* – saved QSOs get **PROP_MODE=RPT** and "via CALL" in the comment.

**Double-click** a repeater in the list or its pin on the map to set it in the radio right away (like *Set up to
work*); right-click in the list – menu.

With several radios the repeater goes to the radio that has that band (e.g. 70 cm – IC-706, not FT-710), just like
when tuning.
