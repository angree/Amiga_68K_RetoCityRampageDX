# Amiga Retro City Rampage DX (AmiRCR) for Amiga 68K

An AmigaOS 68k engine that runs **your own GOG copy** of Retro City Rampage DX on classic Amigas (AGA or RTG). The same program also runs on AROS 68k and MorphOS.

**This is not the game.** No game graphics, music, levels or text are included here or in any release. You need the GOG release of Retro City Rampage DX: **buy it on [GOG.com](https://www.gog.com/)**. Other releases (Steam, consoles, the DOS version) are not supported.

Only executables are released. The source code is not published.

## Download

See [Releases](../../releases):

- `AmiRCR-0.1.0.lha`: AmiRCR (the game engine), AmiRCR-Setup (settings), RCRExtract (gets the game files out of the GOG installer on the Amiga), icons and README.
- `AmiRCR-0.1.0-extractor-pc.zip`: the same extractor for Windows and Linux. It is much faster than on the Amiga.

## Requirements

- 68020 or better, no FPU needed; AGA chipset or an RTG card.
- AmigaOS 3.x (Kickstart 3.0+), AROS 68k or MorphOS.
- 2 MB Chip RAM and at least 16 MB Fast RAM; 32 MB recommended.
- A 50 MIPS machine (68030/50, 68040, 68060) plays well. At 20 MIPS use a smaller view and "Slow CPU: Slow-down".

## Game data

AmiRCR needs four files from the GOG release: `gamedata.bfp`, `retrocityrampage.exe`, `audio_music_W32.bap` and `audio_sfx_W32.bap`. There are three ways to get them:

1. **On the Amiga:**
   ```
   RCRExtract setup_retro_city_rampage_<version>.exe DH1:Games/RCR/
   ```
   It reads the offline installer from your GOG account and needs about 9 MB of free memory. It takes about 1.5 minutes at 50 MIPS.
2. **On a PC:**
   ```
   rcrextract.exe setup_retro_city_rampage_<version>.exe outfolder
   ```
   Then copy the four files to the Amiga.
3. **From an installed game:** install the game from GOG on a PC and copy the four files from the game folder.

The extractor is not tied to one installer build. It finds the files by name, supports Inno Setup 4.0.9 to 6.4 with LZMA, LZMA2, zlib or stored data, and checks each file against the installer's own checksum. Nothing from the installer is run.

## Status (0.1.0)

- Free Roaming Mode and story mission 1 are the parts tested most. Later story missions may still have gaps.
- Tested in WinUAE (AGA and RTG, 20 and 50 MIPS). AROS 68k and MorphOS 3.20 were tested in emulators only (WinUAE, QEMU). Nothing has been tested on real hardware yet.

Retro City Rampage is a trademark of Vblank Entertainment. This is an unofficial fan project, not affiliated with or endorsed by Vblank Entertainment.
