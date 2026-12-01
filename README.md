# LB7 Duramax XDF - free download for TunerPro (GM E54, 2001-2004 6.6L)

## [Download LB7 XDF - OS 15189044 (typically 2003-2004)](https://github.com/Kennfeldwerk/ecu-xdf-library/raw/main/LB7_E54_15189044.zip)

## [Download all OS versions](https://github.com/Kennfeldwerk/ecu-xdf-library/raw/main/LB7_all_files.zip)

| OS ID | Years (typical) | Status |
|---|---|---|
| 15189044 | 2003-2004 | Main file, opens in TunerPro RT |
| 15186006, 15166853, 15094441 | 2002 | Ported, plus candidate versions |
| 15188873, 15097100 | 2001 | Ported (fewer tables), plus candidate versions |

Unzip, then select the `.xdf` in TunerPro. Use only the file that matches your own OS ID. Keep an untouched copy of your
original read. **Not validated on a running truck. Use at your own risk.**

## Checks

Checked the 15189044 file against 6 distinct 15189044 reads: no lint errors, no value outside its own limits, and all five
calibration checksum definitions match. Removed outdated notes about selector bytes and corrected the rpm-axis description.
**Revision 3:** all 30 tables with fixed 200 rpm labels were traced in the OS 15189044 program code and use a fixed 200 rpm step, so their labels are correct. C1801 and C1802 are only read up to 4000 rpm. This was not separately
checked on the other OS IDs, and nothing is validated on a running truck.

## Credits and removal

Original XDF: developed by iMob Racing; starter file by G-Body (pcmhacking.net). Ports and additions are modifications of
that work. No licence is granted for the original work. If you are an original author and want it removed or credited
differently, open an issue and it will be handled.
