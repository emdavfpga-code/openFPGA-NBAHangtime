# NBA Hangtime for Analogue Pocket

An openFPGA core for the Analogue Pocket that runs Midway's **Wolf Unit** arcade hardware: TMS34010 CPU at 50 MHz, DMA blitter, DCS sound on an ADSP-2105.

| Game | MAME set | ROM file |
|---|---|---|
| NBA Hangtime (L1.3) | `nbahangt.zip` | `nbahangt.rom` |
| NBA Maximum Hangtime (L1.03) | `nbamht.zip` + `nbahangt.zip` | `nbamht.rom` |

It appears on the Pocket under **Arcade > NBA Hangtime**. Tested on hardware: full speed, sound, CMOS saves, DIP switch menus.

NBA Maximum Hangtime is included and tested too. Its ROM file is built from nbamht.zip together with its parent set nbahangt.zip (see the README in the zip).

## Install
1. Download the latest zip from **Releases** and unzip it onto the root of your SD card.
2. Build the ROM file from your own MAME zip: follow `Assets/nbahangt/common/README.txt` (a small Python 3 tool is included in `rom_builder`).

**No game ROMs are included or provided.**

## Controls
B Shoot / Block, A Pass / Steal, R Turbo, Select Coin, Start Start. Core Settings has the DIP switches, Service Menu and Service Credit.

## Credits
- **Gm0rk**: the [Midway Wolf Unit MiSTer core](https://github.com/Gm0rk/Arcade-Midway-Wolf-Unit_MiSTer) this core is built on (CPU, blitter, video, DCS sound, DSP).
- **EmDav**: Analogue Pocket port (APF integration, memory system, fitting the Pocket's FPGA, timing closure, saves, per-game settings).
- Analogue: openFPGA core template. MAME: hardware reference used for verification.

## Source and license
GPL-3.0 (see `LICENSE`). This core uses the same bitstream and source as the [Mortal Kombat 3 / UMK3 core](https://github.com/emdavfpga-code/openFPGA-MortalKombat3); the complete source (Quartus project, tools, simulation) is in its [v0.1.0 release](https://github.com/emdavfpga-code/openFPGA-MortalKombat3/releases/tag/v0.1.0). NBA Hangtime is a trademark of its owners; this project contains no game code or data.

## Support

This core is free and always will be. If you'd like to support my Pocket porting work, you can [buy me a coffee](https://buymeacoffee.com/emdavfpgav).

<a href="https://buymeacoffee.com/emdavfpgav"><img src="https://raw.githubusercontent.com/emdavfpga-code/openFPGA-Battletoads/1a2ee0d9f5565688d263b91995d32ef1c2679331/docs/images/buy-me-a-coffee-qr.png" alt="Buy Me a Coffee QR code" width="180"></a>
