# Tools

## RF scope (radio waterfall)
Menu **Tools → RF scope (radio waterfall)** – a panel at the bottom of the window or in a separate window. It shows the
spectrum and waterfall from the radio itself (span as on the radio's screen), with a red VFO line, an MHz axis, the
band plan and calls from the DX Cluster and POTA. **Click** tunes the radio, the **wheel** tunes in steps (step
selection in the scope bar), **dragging** or scrolling sideways on the trackpad pans the spectrum. Span and mode
(centre / fixed) are set in the radio.

The source is chosen automatically from the active radio (Configuration → Spectrum and waterfall → *Data source*):

| Radio | How | Requirements |
|---|---|---|
| **Icom IC-7300, IC-7300MK2** (also IC-705, IC-9700, IC-7610, IC-905) | spectrum data over CI-V (command 27) on the CAT port | a profile with the **Icom CI-V** protocol (not Hamlib), ideally **115200 Bd** in the profile and in the radio's menu *CI-V USB Baud Rate* |
| **Yaesu FT-710** | the built-in FT4222 USB chip – picture and settings as in FT710Control | USB cable, in the radio **SCU-LAN10 = ON**; the FTDI drivers are inside the app (nothing to install) |

The FT-710 and Icom have separate appearance settings (Floor, Contrast, Gamma, Smoothing); the FT-710 by default as in
FT710Control – one waterfall row per frame from the radio. The FTDI drivers (D2XX, LibFT4222) are built into the app
from the .dmg (the FTDI licence is in the .dmg image and in the app); drivers installed separately in /usr/local/lib
work too.

**Scope appearance** (the bar above the scope): *Floor* (Auto or manual – black level), *Contrast* (dB range from
floor to white), *Gamma* (to the left – weak signals brighter, to the right – darker noise), *Smoothing* (averaging
over time – a calmer line and a less grainy waterfall), *Waterfall* – scroll speed as in the radio (fast 2.5 s /
medium 5 s / slow 10 s / very slow 20 s for the full height). The picture refreshes at the screen rate, smoothly
between frames from the radio. Changes apply to the whole picture at once and are remembered.

**Icom – scope speed** (scope bar or Configuration → Spectrum and waterfall): *fast* gives the smoothest picture but
clogs the CI-V link and the radio reacts more slowly to tuning; *medium* (default) is usually the best compromise.
With a large delay set *slow* and check that the port runs at 115200 Bd.

The radio sends the spectrum only while the scope panel is open – closing the panel frees the CI-V port.
With several radios at once the scope shows the active radio and switches together with it. Appearance (palette,
2D/3D, speed, spectrum line, spots on the scope): **Configuration → Spectrum and waterfall**.
In the 2D view the line between the spectrum and the waterfall can be **dragged** (↕ cursor) – double-click restores
30%. In the 3D view, when retuning, the history moves together with the band, so signals run straight into the depth.
The **Yaesu style** button sets the *Yaesu* palette and a light-blue spectrum line – the look of the FT-710 and FTDX10.

Call labels (DX Cluster, POTA) above the spectrum: hovering turns the cursor into a hand and highlights the label,
clicking anywhere on the label tunes to the spot. Clicking the spectrum outside a label tunes to the frequency under
the cursor.

## Antenna SWR sweep
Menu **Tools → Antenna SWR sweep…** (⌥⌘S). The program tunes the radio across the band and transmits a short carrier at
low power, reading the SWR at each point. The carrier:
- **FM (no audio)** – default; a carrier from PTT alone, without any audio settings in the radio.
- **DATA + tone** – a 1500 Hz tone over USB in DATA-U (like *Tune* in WSJT-X); needs the DATA modulation source = USB in
  the radio, otherwise the radio transmits at 0 W.

- Bands 160 m – 23 cm (within the radio's range), power 1–10 W, optionally with the tuner off (to measure the antenna
  alone).
- Result: the SWR curve, the lowest SWR and its frequency; sweeps are saved for comparison.
- **Carrier test** – 3 s of transmitting with a live reading, to check the settings before a sweep.
- Protection: requires *Enable TX*, stops at SWR > 5, no power, withdrawn permission or a disconnected radio.
- After the sweep the program restores the frequency, mode, power and tuner.

Requirements: the **To radio (TX)** device in the Audio settings, DATA modulation source = USB in the radio.
On Kenwood select the SWR meter in the radio.

## Propagation
Menu **Tools → Propagation**:
- solar and geomagnetic indices (SFI, sunspots, A, K, flares, solar wind, Bz, protons) with descriptions,
- day/night and the grey line at your QTH (from the locator),
- NOAA maps with zoom,
- PSKReporter reports – where stations from your area, and you, are heard,
- band activity from the DX Cluster.

Sources: N0NBH (hamqsl.com), NOAA SWPC, PSKReporter, DX Cluster.

### Path prediction
Below *YOUR QTH* there is the **Path prediction**: a grid of UTC hours × bands (80–6 m) with the QSO reliability –
from dark (path closed) through blue and green to yellow (almost certain). The *MUF* row shows the maximum usable
frequency of the path for each hour, the frame – the current hour.
- Station: the call typed in the log form (position from QRZ / locator), or a call or locator typed here (for a call
  alone – the centre of the country from cty.dat).
- Settings: short / long path, today / tomorrow, mode (SSB, CW, FT8), power, antenna gain, noise at the receiver.
  SFI is taken from the solar data (HamQSL).
- Hover over a cell: reliability, SNR, signal strength in S units and MUF; next to it – "Best now" and the SP/LP
  rotator buttons.

This is a simplified model (F2 and E layers, D-layer absorption, ITU-R P.372 noise, day-to-day spread) – good for
choosing the band and the hour, not for exact signal levels. VOACAP Online gives an exact prediction (link in the
panel).

## Who hears me
Menu **Tools → Who hears me…** (⌥⌘H). Stations that received your call – from **PSKReporter** (FT8, FT4, other digital
modes) and the **Reverse Beacon Network** (CW, RTTY) – on a map with the grey line, with band, SNR and time.
Band filter. Works without a radio (needs your call and locator from the Station profile).
RBN works live (telnet.reversebeacon.net) while the window is open – the *Live RBN* switch; the skimmer position is
the centre of its country (RBN does not give a locator).

The **PSKReporter** and **RBN** switches (with the number of receivers) choose which sources are shown on the map and
in the list – you can view them separately; in the list a **P** (PSKReporter) or **R** (RBN) marker.
On the *Satellite* map only the names of large cities are shown by default (the *Major cities only* switch).
The **Calls on the map** switch adds labels with the receiver's call next to the dots (optionally *with dB report*).
Labels do not overlap: when there is not enough room, the one with the stronger signal stays, and more appear as you
zoom in. Receiver dots are always visible; clicking a dot or a label shows the band, mode and SNR.

## Antenna rotator
**Configuration → Rotator**: two ways to connect.
- **rotctld (network)** – Hamlib `rotctld` (127.0.0.1:4533 by default), e.g.
  `rotctld -m 603 -r /dev/cu.usbserial-XXXX -s 9600`, also on another computer or a Raspberry Pi.
- **Direct (serial port)** – the built-in Hamlib controls the rotator through the Mac's serial port, without rotctld:
  Yaesu GS-232A/B, SPID Rot2Prog / Rot1Prog / MD-01, EasyComm I–III, Hy-Gain DCU-1, Green Heron RT-21, ERC, RotorCard,
  SARtek, M2 RC2800, HD-1780, Prosistel. The rotator port must be different from the radio's CAT port.
- *Heading offset* – when the rotator's "0°" does not point north; *Rotation range* 360° or 450° (with overlap – the
  shorter way is chosen).

Rotating: the **SP** / **LP** buttons next to the bearing in the log form and in the station card, the **Rotator**
panel (the *Tools* group) with a compass rose – clicking the rose turns the antenna (in 5° steps), a heading field,
buttons 0–315°, short / long path to the station from the form, *Stop* (⌘.) and *Park*. In the ON4KST chat – turning to
the bearing of a station from the list.
