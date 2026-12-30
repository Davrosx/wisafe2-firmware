# WiSafe2 bridge firmware files

Built firmware for the WiSafe2 bridge's Raspberry Pi Pico (radio driver and bootloader).
These files contain no passwords, keys or network details.

`radio/<release>/` holds, for each release:

| File | Use |
|---|---|
| `wisafe2_full_v<release>_<bootloader>.uf2` | First install over USB (bootloader + radio driver) |
| `wisafe2_radio_driver_v<release>.bin` | Over-the-link update from the bridge |
| `wisafe2_radio_driver_v<test>_TEST.bin` | Test builds, always ahead of the release |
| `SHA256SUMS` | SHA-256 of each file |

The bridge never trusts this repository on its own: Home Assistant gives it each
file's SHA-256 together with the URL, and the bridge refuses a file that doesn't match.
