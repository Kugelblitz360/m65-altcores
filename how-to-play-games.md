# How to play games

- URL: https://kugelblitz360.github.io/m65-altcores/how-to-play-games.html
- Published: 2026-11-17T21:07:17.917Z
- Updated: 2026-12-09T20:23:33.186Z
- Description: This is a short overview of common commands for people that only know the C64 (and other Commodore computers) and want to try out other…
- Author: Boris Schneider-Johne

This is a short overview of common commands for people that only know the C64 (and other Commodore computers) and want to try out other computer Cores to play some games. This is no full documentation, just the bare essentials to get started. Systems are shown in alphabetical order.

## Amiga 500

### Good to know

The current version of the **main** Amiga 500 Core does only support disks and not harddisks. So “WHDLoad” games will not work at all. Also some games require all RAM available to themselves. For this you need to disable all drives but `df0:` in the settings. And finally, some game do not like the extra memory available. For these you need to disable `Slow RAM` in the settings.

### The Megamiga fork

On [https://github.com/johansmolinski/Megamiga](https://github.com/johansmolinski/Megamiga) you can find a fork of the Amiga 500 Core that adds emulation of the Amiga 600 and the Amiga 1200, including hard drive support. If you can supply the unencrypted Amiga 1200 Kickstart 3.10 (MD5: 646773759326fbac3b2311fd8c8793ee) you can run the full AmigaVision image for MiSTER (10 GB size) by reformatting an SD card and adding it as a 3rd partition. You can use a tool that can be found on the Filehost:

[https://files.mega65.org?id=193be07e-b206-4d79-b5ab-f5b50e34e9a6](https://files.mega65.org/?id=193be07e-b206-4d79-b5ab-f5b50e34e9a6)

Full instructions in a PDF are available [here](https://github.com/Kugelblitz360/m65-altcores/blob/main/MEGA65%20SD%20Card%20Backup%20%26%20Reformat%20Guide.pdf).

## Amstrad / Schneider CPC

### Good to know

When you are ONLY using an analog monitor and not HDMI output, please press HELP once to start the display. The initial screen is only visible on HDMI.

### Loading from disks

To load a game you need a `.dsk` image of the game (or use the tools in the HELP menu to read a real disk). There is not automatic boot. You need to find out how to start the program by typing `CAT` and pressing RETURN. Most often the game is started by the very first file you see like `GAME.BAS`. You then need to type `RUN "GAME` and press RETURN. The Amstrads do not have wildcards like the C64 for filenames, but you can at least skip the extension and the second quote.

## Apple II

### Good to know

If you have an Amiga-compatible mouse in one of the ports of the MEGA65, the Apple II switches into a diagnostic mode from which you can not start any games. **Remove the mouse to be able to run games.**

Many games feature weird looking green and magenta ghosting especially on text or white lines. That actually is the way the original Apple II video logic worked to squeeze out color from an NTSC signal.

Use a joystick in the front (close to the Reset button) port of the MEGA65.

### Loading from disks

In the current version, mounting a `.nib` or `.dsk` disk image while the Apple II main screen is displayed is enough to then start the game.

Should you see a prompt and want to boot the mounted disk, type `PR#6` and press RETURN.

Should a disk not automatically load a game, type either `CAT` or `CATALOG` to get a list of files. Files marked with an **A** usually are BASIC files and can be started by `RUN filename`. Files marked with a **B** should be started with `BRUN filename`.

## Atari 400/800/XL

### Good to know

When you are ONLY using an analog monitor and not HDMI output, please press SPACE once to start the Core. The initial screen is only visible on HDMI.

### File formats

You need to get games either as `.atr` or as`.xex` files. You can also use many cartridges stores as `.crt` files, some newer homebrew additions will not work.

### Loading from disks (.atr)

To load a disk you need to mount it in the menu you reach by pressing the HELP key. Then you reboot the Atari by pressing F11.

Some programs require that the BASIC ROM is disabled. To achieve that, hold F1 while pressing F11.

Many older games in `.atr` format require the `Atari 400/800` mode you can find in `System Settings`.

### Loading programs (.xex)

Many Atari Games have been repacked into a format that resembles a **.prg** on the C64, but can continue loading data while a picture is displayed or an intro is running. You mount and start a `.xex` directly in the HELP menu. Games in this format require the machine to be set in `xL/xE` mode in the `System Settings`

### Joystick control

Standard Joysticks with one fire button are supported. They should be connected in the front port (near the reset button). The Core does not support port switching yet.

## Atari ST

### Good to know

While the Core does come with an OS ROM called “EmuROM”, it is neccessary to get a TOS ROM for better compatiblity. Most games on disk will work fine with TOS 1.02 (TOS102) ROMs, especially the UK version (tos102uk.img MD5: b2a8570de2e850c5acf81cb80512d9f6).

### Disk Formats

The Core does accept basically all valid `.st` files regardless of size, so many unprotected disc formats work. The `.stx` format for copy protected disks is not supported, it is a very specific emulation format that will not work well with FPGA implementations. **Many games in `.st` format are defective**; games found in “Menu Disks” like “Automation” usually work a lot better.

### Harddisk Emulation

You can also search archive.org for a harddisk image called Atari3GB.vhd which you can mount as a hard disk image. To use this, switch the Core to **STe** mode and use TOS 2.06 (tos206.img MD5: 4a0d4f282c3f2a0196681adf88862dd4).

### Mouse Emulation

While the Core does support an Amiga-type mouse, you can also move the moue cursor with the keyboard. In standard configuration, the MEGA key and the cursor keys will move. To simulate a left click, press MEGA together with NO SCROLL (which is the equivalent of the Insert-Key of an Atari ST).

## MSX Computers

### Good to know

The current version of the Core can only load Cartridge files. Disk and Tape support is coming. Only MSX-1 cartridges work; games designed for MSX-2 will not work.

## Sharp X68000

This Computer was home to some of the best Arcade conversions done in Japan. The best way to play games is to get a software collection of `.hdf` files, which are harddisk images with one game pre-installed, as these will autoboot and require no disk changes.
