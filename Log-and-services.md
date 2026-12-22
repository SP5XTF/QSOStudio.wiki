# Log and services

## Saving QSOs
- **Enter** in any field of the form or **⌘↩** saves the QSO, **Esc** clears the form.
- Frequency and mode come from the radio bar (read from the radio or typed in manually).
- **Add manually…** – a QSO with a different date or from another radio (e.g. from a trip, from 2 m / 70 cm / 23 cm).
- A POTA spot adds the park reference (fields `SIG=POTA`, `SIG_INFO`, `POTA_REF`).
- QSOs from **WSJT-X / JTDX** go into the log automatically – in WSJT-X: *Settings → Reporting → UDP Server*
  `127.0.0.1`, port `2237`, *Accept UDP requests* ticked.

## DX Stats grid
Below the form, next to the list of previous QSOs, there is a **band × mode** grid (CW, phone, digital) for the DXCC
entity of the call you typed, and a separate row for the station itself. Orange square – worked, green – confirmed
(LoTW, and eQSL and QRZ according to the settings in the confirmations window). The current band's column and the
current mode's row are outlined, and the header tells you about a **new entity**, **new band** or **new mode**. The
entity is recognized from the `cty.dat` file. The grid can be turned off in **Configuration → Program**.

## Station profiles and activities
The profile button in the toolbar switches **station profiles** – e.g. *Home*, *Allotment*, */P*, a special event call.
A profile has a call, locator, QTH, country, zones and fields saved in every QSO:
`MY_POTA_REF` (with `MY_SIG=POTA`, `MY_SIG_INFO`), `MY_SOTA_REF`, `MY_WWFF_REF`, `MY_IOTA`, `MY_RIG`, `MY_ANTENNA`.
The active profile's data is edited in the **Station profile** window (⇧⌘,); a new profile is a copy of the active one.
The first profile (*Home*) is created automatically from your existing data.

An **Activity** (*Profiles and activities…*) switches with one click the station profile, the radio (and connects it)
and the panel at the bottom of the window. Example: *POTA SP-0123* – the park profile, IC-705, POTA panel;
*Contest* – Home profile, FTDX101, Contest panel.

## Saved filters
The **Filters** menu in the log window saves the current settings (search, band, mode, period, QSL) under a name and
lets you add conditions: country, my call (`STATION_CALLSIGN`), comment, POTA/SOTA/WWFF/IOTA reference (your own or the
other station's). A filter with the same name is replaced. *Clear filters* returns to the whole log.

## Station data
QRZ.com (full data and the photo require an XML subscription) and HamQTH (free). Accounts are set in the Station
profile.

## Online services
Menu **Log → Online services…**. Each service has a **Test** button (checks the login without uploading),
**Upload pending** and **Mark all as sent** (when the log was already uploaded with another program).
New QSOs are uploaded automatically; the result is shown below the form.

| Service | What you need |
|---|---|
| **LoTW** | **TQSL** installed (`/Applications/TrustedQSL/tqsl.app`) with a certificate and station location (*From TQSL*); optionally the TQSL data folder (`.tqsl`); for downloading confirmations – the LoTW website login and password |
| **eQSL** | login and password as on eqsl.cc, optionally the QTH Nickname |
| **QRZ Logbook** | API key (QRZ: Logbook → Settings → API); uploading requires a QRZ subscription |
| **Club Log** | e-mail, application password, API key (clublog.org/requestapikey.php) |
| **HRDLog.net** | call and the Upload Code from your profile |
| **Cloudlog / Wavelog** | server address, API key (read and write), station profile ID |
| **World Radio League** | API key (Integrations → Developer API), optionally the logbook ID |

Passwords are kept in the macOS keychain.

## QSL confirmations
**Log → QSL confirmations…** downloads LoTW, eQSL and QRZ confirmations. You can turn on automatic downloading once a
day with a notification about new confirmations. Confirmations are saved in the QSO's ADIF fields.

## Printing QSL cards and labels
Paper QSLs: select QSOs in the log and choose **Add to QSL queue (paper)** from the right-click menu (`QSL_SENT=R`).
The **Print QSL** panel (the *Log* group) shows the queue (or unsent QSOs since a chosen date) and a PDF preview.
- Formats: Avery A4 labels (L7160, L7159, L7161, L7163, L7165), Avery 5160 (Letter), Brother DK-11208 roll,
  14 × 9 cm QSL card (one per page or 3 on A4 for cutting).
- QSOs with the same station (and the same `QSL_VIA` manager) go onto one card / label – up to the set number.
- *Start at position* – printing from the first free label on a partly used sheet.
- "PSE QSL" or "TNX QSL" (when the station's card has already arrived), a message (e.g. TNX QSO 73), your station data
  from the profile on the card, a QSO table and optionally a background image.
- *Print…* (scale 100%), *Save PDF…*, and after a successful print **Mark as sent** – `QSL_SENT=Y`, `QSLSDATE`,
  `QSL_SENT_VIA` (bureau, direct, manager).

## Awards, statistics, map
- **Awards**: DXCC, WAZ, WPX, VUCC, IOTA, POTA, SOTA, WWFF, PGA, with CSV export.
  POTA, SOTA, WWFF and PGA are counted from the log, the others with confirmations.
- **Statistics**: number of QSOs, stations and entities, best day, QSOs per year, bands, modes, continents and UTC
  hours; period and **mode** filter (phone, CW, all digital or FT8 / FT4 / RTTY / other).
- **QSO map**: a globe with points coloured by band. Rotating the globe (left-right and up-down) does not change the
  zoom – zoom only with the mouse wheel, pinch, double-click or the + / − buttons.

## ADIF, backups
- **Import ADIF…** shows a preview (new QSOs, duplicates) and skips duplicates.
- **ADIF export** – only selected QSOs: select rows (⌘-click, ⇧-click, ⌘A) and click **Export…** next to
  *Edit… / Delete…*, or right-click → **Export to ADIF…**. In the *File and backups* menu: **the whole log**,
  **selected** or **visible by filter** (e.g. one band, a period, unconfirmed). *Export ADIF…* in the sidebar saves the
  selection, and without a selection – the whole log.
- **Backup in iCloud Drive** (folder *QSO Studio / Kopie dziennika*): automatically after changes and manually
  (*Back up now*). **Restore from backup…** loads a log backup.
- The log file: `~/Library/Application Support/QSO Studio/logbook.json`.

The `APP_FT710CONTROL_*` ADIF fields store the upload status for Cloudlog, WRL and Club Log – the name was kept for
compatibility with logs from FT710Control.

## Generic logbooks
**Log → Generic logbooks…** – separate QSO files, e.g. for weekly net QSOs, an activation or tests that you do not want
in the main log or in QRZ / LoTW / eQSL / Club Log.

1. **New logbook** – the name (by default "Log YYYY-MM-DD") can be changed in the field at the top.
2. Turn on **Log QSOs from the main window here** – from now on the form, FT8, CW, contests and WSJT-X save to this
   log. Station data (name, QTH, locator) is fetched from QRZ / HamQTH as always and can be corrected before saving.
   In the main window an orange bar with the log name appears above the form.
3. Optionally **Add to the comment of every QSO**, e.g. "Session no. 12" – it goes into the comment of every QSO (the
   *Add to logged QSOs* button – also to the QSOs already saved).
4. After the session, **Export ADIF…** (the whole log or the selection) and **Back to the main log** in the bar in the
   main window.

QSOs in a generic logbook can be edited (double-click) and deleted. Nothing from a generic logbook is uploaded to the
online services, and nothing goes into the main log or statistics. A deleted logbook goes to the Trash.
