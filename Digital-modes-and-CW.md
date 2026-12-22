# Digital modes and CW

All modes use audio from the radio's USB codec (or an audio interface) and PTT over CAT. Transmitting works only with
**Enable TX** ticked – see [[Transmitting and safety]].

## Audio
Menu **Radio → Audio** or Configuration → *Audio*.
- **From radio (RX)** – the radio's USB codec (e.g. *USB Audio CODEC*). Without it the decoders and waterfalls stand still.
- **Radio channel** – radios with two receivers (IC-9700) give stereo over USB: left channel MAIN, right SUB. *Auto*:
  MAIN, and while tracking a satellite in satellite mode – SUB.
- **Speakers / headphones** – monitoring on the Mac, with noise reduction (including RNNoise), ANF, NB, an equalizer
  and an APF for CW.
- **To radio (TX)** and **Send Mac audio to the radio over USB** – transmitting voice from the Mac microphone.
- **Save settings** – the program will start with these devices.
- **The headphones menu in the toolbar** (next to the volume) – quick change of the monitor output without stopping
  monitoring; lower in that menu the radio input and output (remembered for each radio).

In the radio, set the modulation source for DATA modes to **USB** (Yaesu: DATA MOD SOURCE = REAR/USB, Icom:
DATA MOD = USB).

**Audio spectrum** (Radio menu) shows the receiver's audio passband with a waterfall. Waterfall appearance:
Configuration → *Spectrum and waterfall*.

## FT8 / FT4
- Tick **Decoding**, choose the depth (Fast / Normal / Deep).
- When the FT8 panel opens, **the log in the middle of the window is replaced by a large waterfall** (as in
  FT710Control); the log comes back when you choose another panel or with the *Log* button. The *Waterfall* switch in
  the panel: *In the centre*, *In the panel* (above the lists, height changed with the handle), *Hidden*. FT8 QSOs are
  saved to the log automatically.
- Waterfall: **left button** – receive frequency, **right button** or **Shift+click** – transmit frequency.
- Band activity column and receive frequency column, message highlighting as in WSJT-X (new entity, already in the log
  on this band…), *Only CQ and to me*.
- Transmitting: Tx1–Tx6, *Generate*, auto-sequence, *TX level* (set it so that ALC barely moves; remembered separately
  for each radio and band, as in WSJT-X – the band name is shown next to the slider).
  Next to the slider is the radio's **ALC meter** (read over CAT while transmitting: Yaesu, Icom, Hamlib, Kenwood) –
  green below the mark means a good drive level, yellow/red: reduce *TX level*. After transmitting the last value stays
  (dimmed) – useful when operating remotely.
- The **clock** must be accurate (±1 s) – the *Check clock* button.
- Reporting to **PSKReporter** (Configuration → *FT8/FT4*).
- Dial frequencies: HF, 6 m, 4 m, 2 m (144.174), 70 cm (432.174), 23 cm (1296.174).

**Stations already worked** – a decode of a station you have a QSO with in the main log **on this band and in the same
mode** (FT8 separate from FT4) is grey, and its CQ does not get a green background (as in JTDX). The same station on
another band or in the other mode is not grey. Tooltip: "Already in the log on this band in FT8/FT4".

**Tune** – as in WSJT-X: a continuous tone on the transmit frequency at the set *TX level* – for tuning a tuner or
antenna and setting ALC (the level slider works live). It turns off with another click, by itself after 2 minutes,
when a message is transmitted or when *Enable TX* is withdrawn.

**Starting to transmit mid-cycle** – as in WSJT-X: turning transmit on in "your" cycle transmits right away
(FT8 up to 7 s after the start of the cycle, FT4 up to 2.5 s), with the start of the message cut off – the rest is in
the right place, so the other station has a chance to decode it (the later, the smaller). The status shows how late
the start was.

**Your own signal on the waterfall** – while transmitting, the radio returns the TX signal over USB (or silence instead
of noise), so your own signal is much brighter and wider than others. On the waterfall this is normal; on the air what
counts is ALC: while transmitting FT8 the ALC meter should stay at zero – if it moves, reduce *TX level* (or the USB
level in the radio's menu), because overdriving widens the signal on the air.

**TX level and ALC in RTTY, PSK and SSTV** – the transmit panel of each of these modes has the same *TX level* slider in
dB (0 … -20 dB, mouse wheel in 0.5 dB steps) and the radio's ALC meter. Same rule as for FT8: ALC should barely move.

**CW: power and ALC** – CW keys the radio, so instead of an audio level the CW transmit panel has a **Power** slider
(W, set over CAT) and an ALC meter.

If you prefer WSJT-X, QSO Studio receives QSOs from it over UDP (port 2237) – see [[Log and services]].

## CW
Configuration → *CW – keying*:
- **DTR/RTS line (serial port)** – works with any radio, the most accurate timing. The keying port must be a different
  port than CAT (e.g. the second Yaesu port; Icom IC-7300MK2 / IC-705 / IC-9700 – port **B**, usually
  `cu.usbmodem…3`, with CAT on `…1`). In the radio: CW mode, BK-IN, keying from the USB port (DTR or RTS; Icom:
  *USB Keying (CW) = USB (B) DTR*).
- **Sidetone on the Mac** – the tone of your own keying in the Mac speakers / headphones (the radio gives no audio over
  USB while transmitting); pitch and volume in the CW panel.
- **Radio keyer over CAT** – FT-710 (KM memory), Kenwood/Elecraft (`KY`), Icom (`17`), Hamlib (`send_morse`).

The CW panel has a decoder with a spectrum (automatic tone detection, optionally – off by default – a language model
that resolves ambiguous characters), APF, macros and speed. For the FT-710 the *Check radio* and *Fix settings* buttons
set up the radio's menu. On Icoms *Check radio* reads BK-IN (semi / full), and *Fix settings* turns on semi BK-IN.

## RTTY, PSK31/63
Decoding and transmitting from USB audio: RTTY 45.45 / 50 / 75 Bd, PSK31 and PSK63. Macros, QSO entry from the mode
panel.

## SSTV
Receiving and transmitting pictures in the Martin, Scottie, Robot 36 and PD modes. Received pictures are saved in
*Pictures / QSO Studio SSTV*.

## Voice keyer (DVK)
The **Voice keyer** panel (the *Modes* group): six memories with voice messages (CQ, report, TU/QRZ…).
- Recording (●) from the microphone chosen in the AUDIO tab (*Microphone (TX)*), up to 60 s; ▶ on the Mac – listen
  without transmitting.
- **Send** (⌥1…⌥6): PTT over CAT and audio to *To radio (TX)*; ↻ – repeat (CQ) with the set pause;
  **Stop** or Esc ends it. Requires TX permission in the radio bar.
- *TX level* in dB and the ALC meter – on voice peaks ALC should only move slightly. *Monitor* – you also hear the
  message on the Mac.
- In the radio the SSB modulation source must be the USB / rear input (e.g. Yaesu `SSB MOD SOURCE = REAR`, Icom
  `DATA OFF MOD = USB`).
- Double-click renames a memory; the files are in `~/Library/Application Support/QSO Studio/DVK`.

## GridTracker and JTAlert
QSO Studio can pretend to be WSJT-X for other programs – it sends UDP messages in its format.

1. **Configuration → FT8/FT4** → tick *Send decodes and QSOs to GridTracker / JTAlert (UDP like WSJT-X)*. Address
   `127.0.0.1`, port **2238** (default).
2. **GridTracker** → Settings → *General* (WSJT-X/JTDX) → **UDP Port: 2238** (the same as in QSO Studio).
   Keep port 2237 for receiving QSOs from WSJT-X/JTDX in QSO Studio, if you use it.
3. Turn on FT8/FT4 decoding in QSO Studio – after the first cycle GridTracker shows a "QSO Studio" instance, the radio
   frequency and the stations on the map.

What gets through: status (frequency, mode, DX, transmitting), every FT8/FT4 decode, saved QSOs (QSO Logged and Logged
ADIF – GridTracker marks them as worked and can forward them to LoTW, QRZ, Club Log if you set that up there). The
other way: **double-clicking a station in GridTracker** calls it in QSO Studio (like double-clicking a decode),
*Halt Tx* stops transmitting.

Note: if QSO Studio uploads your QSOs to the online services, do not turn on the same in GridTracker – they would be
uploaded twice.
