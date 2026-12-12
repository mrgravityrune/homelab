# 3. First Patch Attempt & Signature Mismatch (plan not applicable)

## Steps
1. I cloned the Lenovo BIOS Auto-Patcher and ran it on my own `dump1.bin` to inject the unlock DXE drivers, which wrote `dump1_PATCHED.bin`.
2. I flashed the patched dump:
   ```
   sudo flashrom -p ch341a_spi -c "W25Q128.V" -w dump1_PATCHED.bin
   ```
3. On boot: 8 fast beeps in different tones and a black backlit screen (error 0285) — would not POST.
4. I reflashed the original `dump1.bin` and got a bootable, still locked machine back.

## Why It Failed
The T470 enforces an Insyde/Phoenix H2O firmware signature check backed by Intel Boot Guard, whose root key is fused into the PCH (inside the CPU package). Patching the *current* BIOS breaks the signature, and Boot Guard refuses to run it. Re-signing or hex-editing the image cannot defeat a fused root key, The dkade `resign_bios.py` script is hardcoded for the T540p layout and cannot find the key structure on Kaby Lake, so that re-sign plan does not apply on this machine.

## What I Learned
- Boot Guard is a hardware root of trust. I cannot out-edit a fused key.
- Eight fast beeps in different tones, plus a black screen, means the signature check failed. One beep is a healthy POST.
- I keep the verified original handy. Reflashing `dump1.bin` recovered the machine right away.

## Problems Encountered
- I accidentally ran `-r` instead of `-w` and overwrote `dump1_PATCHED.bin` with a fresh read. I caught it because the sha256 matched `dump1.bin`, then rebuilt the patched file by running the patcher again.
- A missing `libQt5Core.so.5` made the patcher report "dump1.bin is corrupted". The real cause was a missing Qt5 library. `sudo dnf install qt5-qtbase` fixed it.
- `uefitool` was not in the Fedora repos. I did not need it. The patcher bundles its own UEFIReplace in `tools/`.
- `autopatch` was not executable, so I ran it as `sh autopatch ...`.
