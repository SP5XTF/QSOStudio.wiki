# Troubleshooting

For any radio problem, start with **Radio → CAT log**: after connecting it shows the commands sent and the first
30 replies from the radio.

## How to report a problem (tester report)
**Help → Tester report…** creates one ZIP package to send to the author (e-mail, WhatsApp or an
[Issue](https://github.com/SP5XTF/QSOStudio/issues)):
1. Under *What happened?* describe what you were doing, what you expected and what happened instead – ideally with
   the approximate time.
2. Leave *Crash reports* (if the program quit) and *Screenshot of the program window* ticked.
3. **Save report…** – the file goes to the Desktop by default.

The package contains: the description, environment details (program version, macOS, Mac model, radios and ports,
audio devices, module status), the program log, the CAT log, Hamlib messages, macOS crash reports from the last
7 days and freeze snapshots. The list of files is visible before saving. **Passwords, tokens and keys are masked**,
and your logbook is not included.

The logs are in `~/Library/Logs/QSO Studio` (*Help → Show program logs*): `qsostudio.log` – program events (radio,
PTT, audio, modes, cluster, chat, rotator, QO-100, uploads to online services, freezes), `cat.log` – communication
with the radio, `hamlib.log` – messages from the built-in Hamlib, `zawieszenie-<time>.txt` – a snapshot of what the
program was doing when its window stopped responding for more than 5 seconds. Older entries are removed automatically
(a few MB in total).

If the program freezes, wait about 10 seconds before force-quitting it, so the freeze snapshot can be written.

## The radio does not connect
| Symptom | What to check |
|---|---|
| "Choose the radio's serial port" | the port in the radio profile (Radios window, *Refresh*) |
| "Waiting for the radio … (port …)" | radio off or USB cable unplugged – the program retries every 5 s |
| "port in use by another program" | WSJT-X, FT710Control, flrig or rigctld has the same port open – close it or use [CAT2RIG](Radios#one-radio-for-qso-studio-and-wsjt-x--cat2rig) for both programs |
| "rigctld closed the connection" / "rigctld unavailable" | `rigctld` is not running – start it before *Connect* ([[Radios]]) |

## "The Hamlib library is not available"
The app was built without Hamlib (`SKIP_HAMLIB=1` or a failed download). Build again with
`./build_app.sh --install` with internet access, or install `brew install hamlib`. Errors from Hamlib itself
(e.g. "Communication timed out") are in `~/Library/Logs/QSO Studio/hamlib.log` and in the CAT log.

## Connected, but "Waiting for the radio…"
Orange dot: the port is open but the radio does not answer.
- **Speed** in the profile must match the radio's menu.
- **Icom**: CI-V address (IC-7300: 94, IC-7300MK2: **B6**, IC-9700: A2). The CAT log shows "Radio answers from CI-V
  address …" if the address is different. Turn on *CI-V Transceive* in the radio.
- **Yaesu**: the right port of the pair (usually the first one, Enhanced). If **CAT RTS** is on in the radio's menu,
  tick *RTS/CTS flow control* in the profile (or turn CAT RTS off in the radio).
- **Yaesu FTDX5000/3000/1200, FT-2000, FT-950, FT-450**: *Frequency digits* = 8 (set automatically for these models).
- **FT-817/857/897**: speed as CAT RATE in the radio's menu (usually 4800), 2 stop bits.
- **Kenwood TS-480/TS-2000**: turn off *DATA modes* in the profile if the radio answers `?`.

## Mode in the program differs from the radio
Frequency and mode come from reading the radio. If the program shows e.g. DATA-U while the radio is on USB, check the
CAT log – the radio may have stopped answering (then you see the last mode set). Icom and Kenwood: DATA mode is read
with a separate command (`1A 06`, `DA`) – turn off *DATA modes* in the profile if the radio does not support it.

## PTT does not work on an older Icom
IC-706, IC-718, IC-746PRO, IC-756PROIII and Xiegu X108G have no PTT over CI-V – use PTT from the microphone or an RTS/DTR
line of the interface (e.g. in WSJT-X).

## No SWR or power reading
- Meters are read only while transmitting (S-meter – while receiving).
- **Kenwood**: select the SWR meter in the radio. **Elecraft** does not report output power – you see the set power.
- If the readings differ from the radio, report a few pairs of readings (radio / program) – we will adjust the table.

## "No country database (cty.dat)"
The program downloads the database by itself (internet required). Click *Download country database* in the station
card or *Update country database* in the Contest panel.

## The FT8 / CW waterfall does not move
- Audio: the **From radio (RX)** device = the radio's USB codec, *Decoding* ticked.
- macOS: System Settings → Privacy → **Microphone** – allow QSO Studio.

## The radio does not transmit
- Is **Enable TX** ticked?
- Digital modes: in the radio, DATA modulation source = USB, USB input level; in the program, *TX level*.
- PTT key: space does not work in a text field – click the log table or use an F key.

## The program freezes or is slow
- If macOS asks for keychain access after an update, click **Always Allow** – the program reads passwords at startup.
- Send a tester report: the program log shows "[Zawieszenie]" (freeze) entries and the snapshots show where the
  program was stuck.

## The window does not fit on the screen
Hide the bottom panel (double-click its handle or *Panel* in the toolbar) or the station card. The panel takes at most
40 % of the window height.

## Reporting bugs
[New issue](../issues/new/choose) with the program version (Configuration → Program), radio model, connection method
and the CAT log contents. Cover other stations' personal data in screenshots.
