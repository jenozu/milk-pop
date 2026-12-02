# Roadmap

## V0.1 — bench proof
Select exact board and audio kit, confirm power and carrier prospects, order only batch 1. Use Windows PC and serial AT commands via supported USB modem port or ESP32 serial bridge. Verify LTE registration, IMS/VoLTE, incoming/outgoing calls, two-way audio and SMS. Stop if voice fails; investigate firmware/carrier before further purchases.

## V0.2 — standalone
Confirm GPIO availability and pin conflicts; select display/keypad/storage/audio/battery. Implement C++ firmware (Arduino or PlatformIO), dialer, SMS multi-tap input, contacts, signal/battery status, storage and recovery. Test each peripheral independently. Measure components, design two-piece enclosure, print and integrate. Test charging, thermal behavior, antenna performance and reliability.

## Future
Original and Pro: separate requirements, custom PCB, mechanical design and regulatory assessment. No production claims or fixed schedule.
