# 1. CH341A Programmer Mod (3.3V)

## Steps
1. I added a jumper wire from the AMS1117 3.3V regulator output to the chip VCC pin.
2. I verified the clip read about 3.3V with a multimeter before connecting it to the chip.

## Why
The stock CH341A drives the target at 5V. The W25Q128.V is a 3.3V part, and 5V can damage it. The mod forces the SOIC socket/clip rail to 3.3V.

## What I Learned
- I confirm the programmer's output voltage with a meter before I touch the chip. I do not trust the board silkscreen.
- The red jumper routes the regulator's 3.3V to VCC; without it the stock board is 5V.

## Problems Encountered
- I had to confirm which header and jumper position was correct from the silkscreen before measuring.
