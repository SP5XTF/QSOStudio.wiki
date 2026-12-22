# Radios

The **Radios** window (⌥⌘R, the Radio menu or the ⚙ button in the radio bar). You can save several radios (e.g. HF and
VHF/UHF) and switch between them with the list in the radio bar. The active radio's name goes into the ADIF field
`MY_RIG`.

## Adding a radio
1. **Add radio** → choose the model from the list. The program sets the protocol, speed, CI-V address, band range and
   power.
2. Choose the **port** (the *Refresh* button, if the radio was plugged in after the window was opened).
3. **Save and connect**.

With automatic connection on, the program connects to the active radio at startup and retries every 5 s while the
radio is off.

## Supported radios

| Protocol | Models with ready-made settings |
|---|---|
| **Yaesu** (text CAT) | FT-710 ✓, FTX-1 (Field and Optima – SPA-1 detected automatically), FTDX10, FTDX101D/MP, FT-991/991A, FT-891, FTDX3000/5000, FTDX1200, FT-2000, FT-950, FT-450D |
| **Yaesu** (binary CAT) | FT-817/818, FT-857/857D, FT-897/897D |
| **Kenwood** | TS-590S/SG, TS-890S, TS-990S, TS-480, TS-2000; TS-480 emulation: QRP Labs QDX/QCX/QMX, (tr)uSDX |
| **Elecraft** | K2, K3/K3S, K4, KX3/KX2 |
| **Icom CI-V** | IC-7300, IC-7300MK2, IC-7610, IC-705, IC-9700 ✓, IC-905, IC-7100, IC-9100, IC-7851, IC-7600, IC-7410, IC-7200, IC-910H, IC-7000, IC-756PROIII, IC-746PRO, IC-718, IC-706MKIIG ✓ |
| **Xiegu** (CI-V) | G90, X6100, X5105, X108G |
| **Built-in Hamlib** | more than 300 Hamlib radios without a separate program (FT-847, TS-850, IC-7851, SDRs…) |
| **Hamlib rigctld / CAT2RIG** | a radio shared over the network (e.g. together with WSJT-X) |

✓ – tested with a real radio. The other models have settings from the manufacturer's documentation, Hamlib and the
[CAT2RIG](https://github.com/SP5XTF/CAT2RIG) project. A radio not on the list but with the same protocol usually works
with the settings of a similar model.

## Profile settings
| Field | Description |
|---|---|
| Port, speed | as in the radio's menu (CAT RATE, CI-V USB Baud Rate, COM/USB baud) |
| Stop bits | Yaesu: 2 (also works when the radio uses 1), others: 1 |
| RTS/CTS | turn on for Yaesu with **CAT RTS** on in the menu – otherwise the radio does not answer |
| Frequency digits (Yaesu) | 9 – FT-710, FTX-1, FT-991, FTDX10/101, FT-891; 8 – FTDX5000/3000/1200, FT-2000, FT-950, FT-450 |
| PTT over CI-V, power meter (Icom) | IC-706, IC-718, IC-746PRO, IC-756PROIII and X108G have no PTT over CI-V; newer models have the 15 11 power meter |
| DTR and RTS lines | **off** by default – in many radios they key the transmitter. Turn them on only for CI-V interfaces powered from the port |
| PTT via | **CAT command** (default) or a **DTR / RTS line** – a separate interface port (Digirig, SignaLink with a COM port, a PTT keying cable) or the radio's CAT port (built-in drivers, e.g. Icom with "USB SEND" = DTR). For radios without CAT PTT (IC-706, IC-718) and interfaces without CAT |
| CI-V address (Icom) | the same as in the radio: SET → Connectors → CI-V Address. Also turn on *CI-V Transceive* |
| DATA modes | Icom `1A 06`, Kenwood `DA` (turn off for TS-480/TS-2000 when the radio answers `?`) |
| Maximum power | for converting the power meter and setting the power |
| Two receivers | MAIN/SUB and ⇅ buttons (IC-9700, IC-9100, IC-910H, IC-7610, IC-7851, FTDX101, FTX-1, TS-990) |
| Band range | bands outside the range are disabled in the radio bar, and spots on them do not retune the radio |

## Ports
- **Yaesu** creates two ports (Enhanced and Standard). CAT is usually the first of the pair; the second can be used for
  CW keying with a DTR/RTS line.
- **Icom** over USB: the radio's `usbserial` or `usbmodem` port.
- **Elecraft**: the USB cable port (KXUSB / FTDI).

## CI-V addresses of popular Icom radios
| Radio | Address | Radio | Address |
|---|---|---|---|
| IC-7300 | 94 | IC-7300MK2 | **B6** |
| IC-705 | A4 | IC-9700 | A2 |
| IC-7610 | 98 | IC-905 | AC |
| IC-7100 | 88 | IC-9100 | 7C |

If the radio answers from an address other than the one in the profile, the **CAT log** shows a message with the
correct address.

Icom radios without a built-in tuner (IC-9700, IC-705, IC-905) reject the tuner query (`1C 01`); after the first
refusal the program stops asking about the tuner.

## Built-in Hamlib
For a radio not on the list choose *Add radio → Any radio via built-in Hamlib*:
1. Type the model name or number in the search field (e.g. `IC-7851`, `FT-847`, `TS-850`) and select it in the list.
   The Hamlib status (*Stable*, *Beta*, *Untested*…) tells you how well the model is tested in Hamlib itself.
2. Choose the port and speed as in the radio's menu. For Icom/Xiegu enter the CI-V address.
3. *Save and connect*.

The `libhamlib` library is bundled with the app by `./build_app.sh` – there is no need to run `rigctld`. Stop bits and
RTS/CTS stay as Hamlib has them for the model until you change them in the profile. Whatever the radio reports through
Hamlib works: frequency, mode, PTT, S-meter, power and SWR, transmitter power, tuner, VFO, MAIN/SUB, CW keyer. Hamlib
messages are in `~/Library/Logs/QSO Studio/hamlib.log`.

A radio from the list (e.g. IC-7300) can also be switched to Hamlib: in the profile change *Protocol* to *Built-in
Hamlib* – the model number is set automatically.

## One radio for QSO Studio and WSJT-X – CAT2RIG
Only one program can have the radio's serial port open. For QSO Studio and WSJT-X/JTDX to control the radio at the
same time, use [CAT2RIG](https://github.com/SP5XTF/CAT2RIG) – a native CAT bridge for macOS (with built-in Hamlib):
1. In CAT2RIG choose the radio and port, start the server (TCP port `4532` by default).
2. In QSO Studio add *Other radio via Hamlib (rigctld)*: address `127.0.0.1`, port `4532`. Set the band range and power.
3. In WSJT-X: Rig *Hamlib NET rigctl*, Network Server `127.0.0.1:4532`.

Through CAT2RIG frequency, mode, PTT, S-meter and power work. SWR, tuner, VFO A/B, MAIN/SUB and the CW keyer are
available only with a direct connection to the radio or through Hamlib `rigctld`.

## Hamlib rigctld (network)
When the radio is to be shared over the network (e.g. from another computer), choose *Other radio via Hamlib
(rigctld)* and start the server:
```sh
brew install hamlib
rigctld -l                                                      # list of models and their numbers
rigctld -m <number> -r /dev/cu.usbserial-XXXX -s 38400 -t 4532
```
In the profile: address `127.0.0.1`, port `4532`. The same `rigctld` can serve WSJT-X at the same time
(Rig: *Hamlib NET rigctl*). `rigctld` must be running before you click *Connect*.

## What the program reads and sets
| | Yaesu | Kenwood | Elecraft | Icom | Hamlib |
|---|---|---|---|---|---|
| Frequency, mode | FA, MD0 | FA, MD, DA | FA, MD | 07, 05, 03, 04, 1A 06 | f, m |
| S-meter | SM0 | SM0 | SM | 15 02 | STRENGTH |
| Power / SWR (TX) | RM5 / RM6 | SM0 / RM | – / SW | 15 11 / 15 12 | RFPOWER_METER_WATTS / SWR |
| PTT | TX1/TX0 | TX1/RX (TS-480, TS-2000, emulators: TX/RX) | TX/RX | 1C 00 | T |
| VFO A/B | VS | FR/FT | FR/FT | 07 00/01 | V |
| MAIN/SUB, swap | VS, SV | CB | –, SWT11 | 07 D0/D1, 07 B0 | V Main/Sub, XCHG |
| Tuner, tuning | AC | AC | – | 1C 01 | TUNER, TUNE |

Yaesu FT-817/857/897 (binary CAT): frequency and mode (`03`), S-meter (`E7`), power (`F7`), PTT (`08`/`88`); no tuner,
VFO or CW keyer. In digital modes the program sets DIG – in the radio's menu set DIG MODE to USB.

The Icom S-meter and power calibrations come from Hamlib (IC-7300). The conversions for Kenwood and Elecraft are
approximations from the manufacturers' scales; Yaesu radios other than the FT-710 use the FT-710 tables. If the
readings differ from the radio, report a few pairs of readings.

## Several radios at once
E.g. an **FT-710** on HF (160 m – 4 m) and an **IC-706MKIIG** on 2 m / 70 cm – both radios connected at the same time.

1. In the **Radios** window add both radios, each with **its own port**.
2. In each radio's settings, in the **Bands of this radio** section, tick its bands (the *HF 160 m – 4 m* and
   *VHF/UHF 2 m / 70 cm / 23 cm* buttons tick them with one click). Without any ticked, the radio covers its whole range.
3. Tick **Several radios at once** (below the radio list) and connect the radio.

How it works:
- One radio is **active** – it has the S-meter, PTT, mode, VFO and the switched audio (the audio devices saved for the
  radio). The others are **connected in the background**: polled every second, and the radio bar shows them below the
  radio list with their current frequency (click – switch to that radio).
- A **band button**, a **spot** from the cluster/POTA/bandmap or a **typed frequency** on another radio's band switches
  the active radio by itself, without disconnecting – e.g. clicking a spot on 2 m while working on the FT-710 switches
  to the IC-706 and tunes it to the spot.
- A background radio that drops the connection right away (e.g. through `rigctld` while it is off) is retried less and
  less often, up to once every 2 minutes.
- *Disconnect* disconnects all radios; *Connect* connects the active one, and the others join in the background after a
  few seconds.
- With several radios on one port (two profiles of the same radio) only the active one is connected.
- The FT8/FT4 *TX level* is remembered separately for each radio and band – two HF radios on different antennas keep
  their own settings.

## CAT Share (WSJT-X, JTDX, loggers)
Configuration → **CAT Share** – as in FT710Control: a server compatible with Hamlib rigctld on 127.0.0.1:4532. Other
programs control QSO Studio's **active radio** (any model), and only QSO Studio holds the serial port.

- WSJT-X → Settings → Radio: Rig **Hamlib NET rigctl**, Network Server **127.0.0.1:4532**, PTT Method: CAT,
  Mode: Data/Pkt, Split Operation: **Fake It** (the radio's split is not shared).
- PTT works only with **"Allow PTT"** on; disconnecting a program always sends TX0.
- Do not run rigctld or FT710Control's CAT Share on the same port at the same time.

### Yaesu FTX-1
One model for both versions: **Field** (the head alone, up to 10 W) and **Optima** (head + SPA-1 amplifier: 100 W and
an antenna tuner). The program recognizes the SPA-1 from the radio's reply and only then handles the tuner and *Tune*.
Over USB the radio provides two ports: **CAT-1 (Enhanced COM)** – choose it as the CAT port (38400 bps, menu
*CAT-1 RATE*), and CAT-2 (Standard COM) – for PTT / CW keying with a DTR / RTS line (*PTT via* → separate port). CAT
works from firmware MAIN 1.08. Audio: the radio's USB codec (in macOS usually "USB Audio Device") as *From radio* and
*To radio*; if you hear silence, check the microphone permission for QSO Studio and the USB output level in the
radio's menu.
