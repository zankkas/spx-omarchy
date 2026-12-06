# Contributing to spx-omarchy

Community hardware reports and pull requests are welcome — especially for **SQ2**
coverage, USB WiFi chipsets, and upstream `omarchy` / `linux-surface` changes.

## Before opening an issue or PR

1. Run the regression suite:
   ```sh
   python3 -m unittest discover -s tests -v
   ```
2. For install or boot reports, include:
   - Device variant (`cat /proc/device-tree/model` — SQ1 vs SQ2)
   - `report-omarchy-install.txt` (written next to the kit)
   - `journalctl -b -p err` and `dmesg` excerpts (for boot/driver failures)
   - USB WiFi chipset (`lsusb`) if reporting network issues
3. Keep erase-level safety guards (`ERASE <target>`, removable-disk refusal) and
   manifest SHA-256 verification intact.
