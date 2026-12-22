# PLUM OS

A lightweight 32-bit Linux live system designed for the Dell Inspiron 1100 (256 MB RAM, 20 GB disk).

## First-version goals
- Boot from a 16 GB USB flash drive without changing the laptop's internal disk.
- Lightweight IceWM desktop and PCManFM file manager.
- Music and video playback using MPV and FFmpeg.
- USB storage and Android phone file transfer using MTP.
- Bluetooth file transfer when compatible Bluetooth hardware is available.
- Basic networking and terminal tools.

## Build the bootable ISO
1. Open the **Actions** tab.
2. Select **Build PLUM OS (32-bit)**.
3. Tap **Run workflow** and confirm.
4. When the workflow succeeds, open its run and download the `plum-os-i386-live-iso` artifact.
5. Extract the ZIP to obtain the ISO.

The build runs directly on the Ubuntu host runner so Debian live-build can perform the filesystem mount operations it needs. The first image is a live USB system, not a hard-drive installer. Test it before making any changes to the laptop's internal disk.

## Hardware notes
- 256 MB RAM is very limited. The system uses a small desktop and omits recommended packages. Performance may improve with swap, but swap is slower than RAM.
- High-resolution video and modern codecs may be too demanding for this laptop.
- For Android USB transfer, unlock the phone and select **File Transfer (MTP)** after connecting.
- Bluetooth requires a compatible built-in device or USB adapter.
- No operating system can guarantee support for every phone or media format.

## Safety
The live image is designed to run from USB. Do not format or install to the internal 20 GB disk unless a separate installer is deliberately added and you choose to use it.
