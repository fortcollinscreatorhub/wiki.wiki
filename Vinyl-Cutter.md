**(please do not rename or delete this page; the QR code attached to the equipment links here)**

Manufacturer: http://www.uscutter.com/

Product sales page: http://www.uscutter.com/USCutter-MH-Series-Vinyl-Cutter-w-Sure-Cuts-A-Lot-Pro-Design-Cut-Software

# Hardware

34" vinyl cutter/plotter. Replaceable head holds either a cutting device or pen.

USB or serial connectivity. Shows up as a printer over USB.

Apparently accepts either HPGL or DMPL, and auto-detects which is sent.

# Software

## Sure Cuts A Lot

This is the vendor-supplied software. It runs on Windows, and is installed on an FCCH laptop; find the one with the "vinyl cutter" label.

More information: TBD.

## Inkscape

Inkscape works in Linux, Windows, or Mac OS X.

For best results, apply the following rules:

* All objects should have stroke applied, and no fill.
* Convert all objects to paths (CTRL-A to select all, Path menu, Object To Path menu option).
* You may want to mirror your drawing vertically for plotting. For vinyl cutting, the default is likely acceptable, depending on how you will transfer your cut design to the target surface.

Inkscape can export HPGL; File menu, Save a Copy menu option, select HPGL as the save format. The exported data can be sent directly to the device.

In Linux (and probably similar in Mac), simply plug in the USB cable to your PC, start a terminal/shell/console, and type:

   cat filename > /dev/usb/lp0

If you connect via the serial port, you can probably use a terminal program such as `picocom` to configure the port, send the data. USB is simpler.

In Windows, I'm not sure how to send data to a raw port. `type` might work?

At present, I'm not sure how to control head speed and pen/cutting pressure when using this software/technique. The front-panel settings don't seem to have any effect. Perhaps the HPGL file overrides the settings. It may be possible to edit the exported HPGL file to solve this; please investigate:-)