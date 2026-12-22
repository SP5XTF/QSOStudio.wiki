# Contests

Menu **Log → Contest**.

| Contest | Exchange |
|---|---|
| CQ World Wide DX | RST + CQ zone (Poland: 15) |
| CQ WPX | RST + serial number |
| IARU HF World Championship | RST + ITU zone (Poland: 28) or society abbreviation |
| SP DX Contest | RST + serial number / province letter |
| ARRL International DX | RST + power / state or province |
| General contest | RST + serial number |

**Weekly CW mini-contests** (menu *New contest… → Weekly CW mini-contests*), each session is a separate log:

| Contest | When (UTC) | Exchange | Score |
|---|---|---|---|
| CWops Test (CWT) | Wed 13:00, 19:00; Thu 03:00, 07:00 | name + CWops number (non-members: name + state / province / country prefix) | QSOs (once per band) × different calls |
| K1USN Slow Speed Test (SST) | Fri 20:00, Mon 00:00 | name + state / province / country | QSOs (once per band) × states, provinces and countries |
| ICWC Medium Speed Test (MST) | Mon 13:00, 19:00; Tue 03:00 | name + serial number from 1 | QSOs (once per band) × different calls |
| Tuesday's Telegraphy Contest (TTC, SPCWC) | Tue 19:30–20:29, 4 periods of 15 min, 80 and 40 m | RST + serial number from 001 | QSOs (once per band in each period) × different calls |

- CWT, SST and MST: **Name** and exchange fields, no RST. *My exchange* – e.g. `MIREK 1234` (CWT), `MIREK SP` (SST),
  `MIREK` (MST – the number is added automatically). By default the name comes from the Station profile.
- **Call history**: the name and exchange of a station from previous weeks (separately for each contest) are filled in
  automatically after you type the call – you can correct them.
- TTC: the same station can be worked once per band in each 15-minute period (I 19:30, II 19:45, III 20:00,
  IV 20:15 UTC); the header shows the current period and the time to its end, e.g. "Period II · 06:12". QSOs outside
  80 and 40 m are marked.
- CWT, SST and MST scores are reported at 3830scores.com (no log); TTC – a Cabrillo log (`TTC-SPCWC`) uploaded at
  spcwc.pl/upload by Wednesday 16:00 UTC. The CWT / SST / MST Cabrillo has an exchange without RST (as in N1MM).

- **New contest…** – numbering from 001, score from zero; previous contests stay in a separate file
  (*Previous contests…*).
- Entry: **Enter** saves, **Esc** clears. A dupe is marked; a second Enter saves it anyway (0 points).
- Live: points, new multipliers, rate, score.
- DX Cluster and POTA spots already worked in this contest on this band are marked.
- **Cabrillo header…** and **Export Cabrillo…** – the file to send to the organizer.
- **Add to logbook…** – contest QSOs are kept in a separate log; this copies them to the main log without dupes.

Scoring needs the country database – before a big contest click *Update country database*.
