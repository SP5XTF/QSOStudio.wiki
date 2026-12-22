# Satellites

The **Tools → Satellites** panel (at the bottom of the window or in a separate window). The calculations need the
**station locator** (Configuration → Station).

## Data
- **Orbits** – CelesTrak, the amateur satellites group; downloaded when first opened and then once a day (the ↻ button
  – right away). Without internet the program uses the last downloaded data.
- **Transmitters, repeaters and transponders** – SatNOGS DB (CC BY-SA data).
- Calculations: SGP4 for low orbits (all amateur LEO satellites). Satellites in deep-space orbits (e.g. the
  geostationary QO-100) are not calculated.

## Panel
- **Passes** – favourite satellites in the next 24 hours: start, duration, direction (east → west…), maximum
  elevation (green from 45°, yellow from 20°) and a countdown. A filter for the minimum pass elevation.
- **Satellites** – all satellites with search; the star adds to favourites (the pass list), a green number – the
  satellite is above the horizon now, ⇅ – it has a repeater or transponder.
- **Map** – the satellite track (45 min back, 100 min ahead), the footprint circle (from there the satellite is above
  the horizon) and an inner dashed circle – the satellite at least 10° above the horizon (the practical QSO range), the
  live position, your station, the Sun and night. Two views:
  - **World map** (default) – the whole Earth at once, the base map repeated horizontally, the track crosses the 180°
    meridian without breaks. Zoom: + / − / ⟲ (whole Earth), mouse wheel, pinch; pan – drag or two fingers on the
    trackpad.
  - **Globe** – the MapKit globe with terrain relief; panning does not change the zoom.
  - After choosing another satellite from the list, the map moves to it (the zoom stays).
- **Live** – azimuth, elevation, range, range rate.
- **Current / next pass** – times, AOS → LOS directions and a polar plot (centre – overhead, circle – horizon, north
  at the top; yellow dot – now).
- **Frequencies and Doppler** – for the chosen transmitter: receive and transmit, nominal and with the Doppler
  correction (on 70 cm up to about ±10 kHz).

## Tracking with the radio (CAT)
The **Radio** field in the panel: the **Track Doppler with the radio** switch sets the chosen transmitter's
frequencies with the Doppler correction in the radio every second. While tracking you can browse the satellite list –
the radio stays on the tracked satellite (the label *The radio is tracking …*). In the satellite and pass lists:
**click** – preview on the map, **double-click** – start tracking with the radio right away (or switch tracking). The
tracked satellite has a strong blue background, the previewed one – a light one.

**Radio for satellites** (with several radios): the *Radio* field in the panel – the chosen radio becomes the active
one when tracking starts. *Active* – the current radio, and if it does not have the satellite's band, the first one
that has it. Tracking does not start on a radio without the satellite's band (e.g. FT-710 and 2 m / 70 cm), and
changing the active radio while tracking turns it off.

**Monitoring with the IC-9700:** over USB the radio gives stereo – left channel MAIN, right SUB. In satellite mode
reception is on SUB, so setting **Radio channel** (Audio) to *Auto* switches monitoring, the spectrum and the decoders
to SUB while tracking. You can also choose left, right or both permanently.

Setups:

| Setup | How it works | Radios |
|---|---|---|
| **Receive only** | correction on receive only (e.g. listening to the ISS, telemetry satellites, SSTV) | any radio with CAT |
| **Half duplex: split VFO A/B** | receive on VFO A, transmit on VFO B; split turned on over CAT – also between bands (2 m ⇄ 70 cm) | IC-706MKIIG, IC-7100, IC-705, FT-817/857/897, FT-991A, TS-2000, radios through Hamlib |
| **Full duplex: satellite mode MAIN/SUB** | the radio's satellite mode, MAIN transmits, SUB receives – you hear your own signal from the satellite | IC-9700, IC-910H, IC-9100 (CI-V or Hamlib) |
| **Two radios** | the active radio receives, the second one (connected in the background) transmits | any two radios; turn on *several radios at once* in Radios |

- **IC-9700, IC-910H, IC-9100**: choosing *half duplex (split)* works through the radio's satellite mode – MAIN
  transmits, SUB receives (ordinary VFO A/B split in these radios works only within one band).
- **FM (SO-50, AO-91, PO-101, ISS)** – the radio is retuned every **FM step** (1 kHz by default), not every second.
  **CTCSS** – the repeater's transmit tone (SO-50 and AO-91 – 67 Hz, PO-101 – 141.3 Hz); the program suggests the known
  tone and remembers the chosen one for the satellite. The tone goes to the transmit VFO / receiver.
- **Linear transponders (RS-44, AO-7, FO-29…)** – correction every 10 Hz. With *Receive knob moves the uplink* on,
  you tune with the knob on receive, and the program moves transmit to the same place in the transponder (in an
  inverting one – in the opposite direction); *Transponder centre* returns to the middle of the passband.
- **IC-706MKIIG, older Icoms, FT-817/857/897** have no command that sets the transmit VFO without switching – to set
  transmit, the radio briefly switches to VFO B. That is why receive is corrected every 10 Hz (without switching), and
  transmit only after a change of the **transmit step** (250 Hz by default; 50 Hz – 1 kHz). IC-7300, IC-705, IC-9700,
  Yaesu FT-991A and Kenwood set VFO B directly (transmit every 20 Hz).
- Modes: FM – FM; inverting transponder – receive USB, transmit LSB; non-inverting – USB/USB.
- With tracking on, the log saves the nominal frequencies (on the satellite), also after tuning with the knob.
- Commands: Icom – 0F (split), 25 (transmit VFO in newer radios) or VFO switching (older ones, e.g. IC-706MKIIG),
  16 5A (satellite mode), 1B 00 / 16 42 (CTCSS); Yaesu – FB, ST, CN/CT; FT-817/857/897 – 02/82, 81, 0A/0B;
  Kenwood – FB, FR/FT, TN/TO; Hamlib – split, SATMODE, ctcss_tone.
- When tracking is turned off, the program turns off split / satellite mode and the CTCSS tone.
- **rigctld / CAT2RIG**: when the server does not know the split commands (S, I, X) or tone commands (C, U TONE) and
  answers RPRT -11, the program switches to VFO switching (V VFOB → frequency → V VFOA) – then turn **SPLIT** and the
  CTCSS tone on in the radio. Full split over CAT is available with the built-in Hamlib or a server that supports these
  commands.
- This is the first version of radio control – please report how your radio behaves (especially CTCSS tones in Yaesu
  and Kenwood, and satellite mode in the IC-910H).

## Alerts
Before a pass of a favourite satellite the program can give an alert (sound and notification) – **Spots → Alerts →
settings**: *Satellite pass*, how many minutes before and from what elevation.

## Log
In the **Log** field of the panel: **This satellite** fills in the name (SAT_NAME, e.g. SO-50), mode (SAT_MODE, e.g.
V/U) and frequencies of the chosen transmitter, and the **Log form QSOs as satellite QSOs** switch makes QSOs saved
from the form get PROP_MODE=SAT, SAT_NAME, SAT_MODE, FREQ (transmit to the satellite) and FREQ_RX / BAND_RX (receive) –
as LoTW requires. When you finish working through the satellite, turn the switch off.
