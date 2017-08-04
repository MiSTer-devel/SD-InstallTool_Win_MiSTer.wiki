Just run the application on any PC with Windows7 64-bit (or newer) OS and .Net 2.0 (or newer) installed.

If you downloaded update package - then all necessary files already supplied in the same folder:
- uboot.img - update for preloader
- linux.img - update for embedded Linux
- [optional]mister.zip - update for main MiSTer binary and menu

Main window indicates what packages were detected:

![Main Window](https://github.com/MiSTer-devel/SD-InstallTool_Win_MiSTer/raw/master/doc/screenshots/main.png)


Only removable drives (SD cards/USB flashes/etc) are available for selection.

You need SD Card for sure, since MiSTer host board (DE10-Nano) can boot only from MicroSD (TransFlash) card.

**Following actions available for the selected SD Card:**
- Full Install
- Linux Update
- Wipe