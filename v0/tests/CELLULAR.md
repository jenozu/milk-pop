# Cellular bench test

No screen, keypad or casing required. Use compatible LTE antenna, exact voice-capable board, audio kit, headset and active physical SIM. Attach antenna before transmitting. Follow board-specific power requirements; USB alone may be insufficient. Do not improvise battery wiring. Install Arduino IDE or serial terminal; use documented modem USB port or serial bridge example. Record board revision, firmware, carrier and test date, but redact identifiers.

| Step | Command/example | Expected |
|---|---|---|
| Link | AT | OK |
| Firmware | ATI / AT+CGMR | Version recorded |
| SIM | AT+CPIN? | READY |
| Signal | AT+CSQ | Usable signal |
| LTE | AT+CEREG? | Registered home/roaming |
| IMS | Vendor-specific documented command | IMS registered |
| Dial | ATD<number>; | Call connects |
| Answer | ATA | Incoming call connects |
| Hang up | ATH | Call ends |
| SMS mode | AT+CMGF=1 | OK |
| Send | AT+CMGS="<number>" then message and Ctrl-Z | Delivery confirmed on other phone |
| Receive | AT+CMGL="ALL" | Test SMS visible (storage/config dependent) |

Use a consenting second phone, not emergency numbers. Verify both directions of audio and confirm radio remains LTE during calls; LTE registration alone does not prove VoLTE. Record PASS/FAIL with redacted evidence. If IMS or voice fails, stop batch 2 procurement; consult carrier and manufacturer. No results yet.
