# Migrating from FT710Control

QSO Studio grew out of FT710Control (control of the Yaesu FT-710); its working version was called MacLogger.

## What happens on first launch
- **Data** – the folder `~/Library/Application Support/MacLogger`, or `FT710Control` if that one does not exist, is
  copied to `~/Library/Application Support/QSO Studio`: the log, contests, SWR sweeps, the country database.
- **Settings** – call, locator, station profile, cluster, alerts, online services, radios (from MacLogger).
- **Passwords** – looked up under the old name in the keychain on first use and moved over. macOS may ask for
  permission once.

The old folders are left untouched. From then on each program has a **separate log** – a QSO saved in one does not
appear in the other. QSOs from both programs still go to the online services (LoTW, QRZ…).

## What QSO Studio does not have
The FT-710 settings panel (DSP, filters, AGC) and remote operation through a web browser. CAT Share has been in QSO
Studio since 0.9.9 (Configuration → CAT Share) and works with any radio. The FT-710 RF scope (FT4222) has been in QSO
Studio since 0.9.5 – [[Tools]] → RF scope.
Use FT710Control for those functions.

## Log compatibility
The ADIF fields `APP_FT710CONTROL_*` (upload status for Cloudlog, WRL, Club Log) keep their old name – that way
copied QSOs are not uploaded again.
