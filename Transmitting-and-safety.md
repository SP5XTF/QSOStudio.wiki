# Transmitting and safety

QSO Studio transmits only when you allow it.

## Enable TX
The TX panel next to the meter. After the program starts, this permission is always **off**. Without it PTT,
FT8/FT4, CW, RTTY, PSK, SSTV transmitting and the SWR sweep do not work.

## Transmitting always stops on
- withdrawing *Enable TX*,
- disconnecting the radio or losing the connection,
- quitting the program (also Ctrl+C in Terminal) – on a serial port the program sends a final receive command
  (Yaesu `TX0`, Kenwood/Elecraft `RX`, Icom `1C 00 00`),
- the **transmit time limit** (1, 3 or 5 min) – after it the program releases PTT by itself; PTT stays blocked until
  you release the button or key.

## PTT
- The **PTT** button in the TX panel – hold it to transmit.
- **PTT key** (Configuration → *Program* → *Keyboard shortcuts*): space, ` or F1–F12, hold or toggle.
  Space and ` type normally in text fields; the F keys always work.
- Voice comes from the radio's microphone. The option *Send Mac audio to the radio over USB* (Audio) sends the Mac
  microphone to the radio – then PTT works only once the audio is ready.
- The **RX/TX** indicator shows the transmit state (Yaesu, Icom and Hamlib report it themselves, also with PTT from
  the radio's microphone).

## DTR and RTS lines
In many radios and interfaces RTS or DTR keys the transmitter. That is why the program turns them **off** by default
after opening the port. Turn them on in the radio profile only for CI-V interfaces powered from the port.

## TX panel
Set power and maximum power, tuner (on/off, **Tune** – the radio briefly transmits a carrier), SWR from the current
or last transmission (orange from 2.0, red from 3.0).
