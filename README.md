# Mega Man 3 (NES) without frame drops

A modified version of the NES game *Mega Man 3 (USA)* (V310) that **runs smoothly @60fps**. The most time-critical parts were
rewritten in 6502 assembly with the help of AI. Stages, enemies, difficulty, picture and sound are the same.

## Original and current version

Measured with random play in all 18 stages, about 400,000 updates with each version:

| | V310 * | Current version |
|---|---|---|
| Dropped frames ** | 0.335% | **0** |
| Processor cycles per update, average | 13,092 | **9,234** (29% less) |
| Longest update | 39,158 | **23,840** |

A frame has about 29,780 cycles. The slowdown of the original comes in short bursts, when many sprites and enemies are
on the screen while it scrolls.

\* The ROM is not the stock cartridge but the Megaman 3 Improvement Ver310.<br>
\** From another test, more than 500,000 updates each. "0" is for this test: a third one still had 1 dropped frame.

## What made it faster

- **Sprites:** 511 shapes are stored as ready-made program code instead of lists that are worked through.
- **Collisions:** shorter checks of the map and of shots, running in cartridge RAM.
- **Scrolling:** only the background tiles that are really needed are prepared.
- **Sound:** the multiplier of the MMC5 chip does the calculations. The sound is the same.

## Good to know

- **Starts from a modified ROM:** a version for the MMC5 chip (mapper 5) with its own music driver.
- **Do not load save states of another version.** Start from power on or reset.
- Tested mostly with an emulator written for these tests, not on a real console.

## ROM heatmap

How often each part of the ROM is read, darker is more often. The darkest square is the loop that waits for the next
frame: 59% of all reads in the original, 71% in the current version. Banks $24 to $3D are new, they were empty before.

**Current version**

![ROM heatmap of the current version](rom-heatmap.png)
