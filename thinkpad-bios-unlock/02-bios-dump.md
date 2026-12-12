# 2. BIOS Dump & Verify

## Steps
1. I removed the battery, SSD, and drive-bay cover, and found the W25Q128.V (16MB) under the drive bay. A smaller 25Q80 nearby is the Thunderbolt chip. I left it alone.
2. I seated the SOIC-8 clip with the red wire on the pin-1 dot corner.
3. I dumped the chip three times:
   ```
   sudo flashrom -p ch341a_spi -c "W25Q128.V" -r dump1.bin
   sudo flashrom -p ch341a_spi -c "W25Q128.V" -r dump2.bin
   sudo flashrom -p ch341a_spi -c "W25Q128.V" -r dump3.bin
   ```
4. I compared the hashes. All three matched.
   ```
   sha256sum dump1.bin dump2.bin dump3.bin
   ```
5. I kept `dump1.bin` as the verified original and recovery copy, and I also saved `dump1.backup.bin`.

## Why
A triple-matched dump proves a clean read (solid clip contact). Keeping the original is the safety net to un-brick the machine at any point.

## What I Learned
- Three reads + matching sha256 is the real test of clip contact — a single read can look fine but be corrupt.
- I keep a second named backup of the original so a stray `-r` cannot overwrite my only copy.

## Problems Encountered
- **"Couldn't open device 1a86:5512 / Programmer initialization failed"** — the programmer was not enumerating. I tried other USB ports until it showed up in `lsusb`.
- **"No EEPROM/flash device found"** — bad clip contact. I had trouble seating the clip. Pressing straight down, teeth aligned to the chip legs, with firm steady pressure fixed it.
- **Clip was reversed** the first time. Flipping it so the red wire sat on the pin-1 dot corner got the chip detected (16384 kB).
