# QO-100

The **QO-100** panel (sidebar → *Tools*) handles the narrowband (NB) transponder of the geostationary satellite
Es'hail-2: uplink 2400.000–2400.500 MHz, downlink 10489.500–10490.000 MHz.

## Frequency and band plan
- The large number is the frequency **on the satellite (downlink)**. Below it – the uplink, i.e. downlink minus
  8089.5 MHz.
- Tuning: mouse wheel over the frequency (±10 Hz), buttons ±10 / 100 / 1000 Hz, typing a value in MHz, or clicking
  the **band plan** (beacons, CW, digital, SSB/CW according to AMSAT-DL).
- Quick buttons: CW beacon (10489.500), FT8 (10489.540), PSK beacon (10489.750), emergency frequency (10489.860),
  upper beacon (10490.000).

## Spots from the DX Cluster
QO-100 spots from all connected DX Cluster nodes appear **above the band plan** (calls) and in the list below (last
hour). The program recognizes spots given on the downlink (10489.x MHz), the uplink (2400.x MHz – converted to the
downlink) and after a 9750 MHz LNB (739.x MHz with "QO-100" in the comment). Clicking a call or double-clicking a spot
tunes QO-100 and puts the call into the log. *Get recent* asks the node for spots from the 3 cm and 13 cm bands.

## Converters
- **Receive – LNB**: LO frequency (e.g. 10057 MHz → the radio receives on 432.5 MHz; 9750 MHz → 739.5 MHz for an SDR;
  10345 MHz → 144.5 MHz). The *Common* menu fills in popular values.
- **LNB correction** (drift): tune the radio to a beacon (CW – zero beat, PSK – the middle of the signal) and click
  *This is the CW beacon* or *This is the PSK beacon* – the program works out the correction itself.
- **Transmit – upconverter**: LO (e.g. 2256 MHz – transmitting from 2 m; 1968 MHz – from 70 cm; 0 – the radio
  transmits directly on 2.4 GHz, e.g. IC-905) and a correction – when your own signal comes back shifted, enter the
  shift.
- The panel shows the frequencies on which the radio receives and transmits.

## Radio control
*Control radio* sets the radio over CAT using the same path as satellite tracking:
- **Split** – receive on VFO A, transmit on VFO B,
- **Satellite mode** – MAIN transmits, SUB receives (IC-9700 and similar, full duplex),
- **Two radios** – the second radio, connected in the background, transmits,
- **Receive only**.

Mode: USB, CW or DATA-U (FT8 and other digital modes). *Radio knob tunes QO-100* – tuning with the receive knob
changes the frequency on the satellite, and transmit follows it (except in MAIN/SUB satellite mode).

## WebSDR and audio for the decoders
- **Listen to WebSDR** – the BATC / AMSAT-UK WebSDR at Goonhilly, with audio right away; *Follow QO-100 frequency*
  tunes it together with the panel. It keeps playing when you switch to another panel (e.g. SSTV, FT8) – only
  **Stop WebSDR** stops it. *Open in browser* opens it on the same frequency.
- **Pictures (SSTV) from QO-100**: *Listen to WebSDR* + *WebSDR audio → decoders*, then the **SSTV** panel – it
  decodes pictures from the satellite just as from the radio (with your own LNB reception the radio audio is enough).
- Audio from the radio (LNB + radio) goes to FT8, CW, RTTY, PSK and SSTV as usual.
- **WebSDR audio → decoders** (without your own reception): you need the **BlackHole 2ch** audio loopback device
  (free: existential.audio/blackhole or `brew install blackhole-2ch`). When on, the WebSDR plays through BlackHole,
  you hear it in the QSO Studio monitor on your usual speakers, and the FT8, CW, RTTY, PSK and SSTV decoders get its
  audio. Turning it off restores the system output and the radio audio.

## Log
*QSOs via QO-100* – QSOs from the entry form, FT8, RTTY, PSK and SSTV get `PROP_MODE=SAT`, `SAT_NAME=QO-100`,
`SAT_MODE=S/X`, `FREQ` = 2.4 GHz transmit (13 cm band) and `FREQ_RX` = 10 GHz receive (3 cm) – as LoTW requires.
It also works without a connected radio (listening through the WebSDR).

## WB transponder (DATV)
The switch at the top of the panel: **NB** (narrowband – SSB, CW, digital) or **WB** (wideband – DATV DVB-S2).

The WB tab shows the **live 10490.5–10499.5 MHz spectrum** from the BATC / AMSAT-UK monitor at Goonhilly (the
connection runs only while the tab is open). Below the spectrum is the BATC V3 channel plan: beacon 10491.5 MHz
(1500 kS), wide channels (1000/1500 kS), narrow ones every 0.5 MHz (500/333/250 kS) and very narrow ones every
0.25 MHz (125/66/33 kS). The program detects signals by itself and shows their frequency and symbol rate (the method
from QO-100 WB Quick Tune, M0DTS).

Clicking a signal selects it; clicking an empty spot selects the nearest channel from the plan. The *Selected signal*
panel shows the transmit frequency (2.4 GHz) and the frequency after the LNB (LO from the converters section of the
NB tab, with calibration).

**DATV tuner**: with *Tune receiver when a signal is selected* on, the program sends a UDP command to **MiniTioune**
(`[GlobalMsg],Freq=…,Srate=…`, socket A/B) or **WinterHill** (`[to@wh] rcv=0,freq=…`) – address and port in the
panel. In MiniTioune, UDP control must be enabled in the ini file.

**Log**: the *DATV contacts via QO-100* switch saves QSOs with mode **ATV**, FREQ = 2.4 GHz transmit,
FREQ_RX = the selected 10 GHz signal (it turns off NB QSO logging and vice versa).

Before transmitting DATV, announce yourself in the BATC WB chat (the *WB chat (BATC)* link below the spectrum).
