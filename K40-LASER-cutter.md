**(please do not rename or delete this page; the QR code attached to the equipment links here)**

# Purpose

This page documents Fort Collins Creator Hub's K40 LASER cutter.

# Instruction Sheet

The printed instructions that are (supposed to be) placed near the LASER cutter are at:

https://docs.google.com/document/d/1YiOH6CCCIL68nYHwFuYqLQz8XH_TYdL9ES4ctNQ1IG4/edit?usp=sharing

# New Software Flow: K40 Whisperer

## Data Flow

1. Produce your design in a vector graphics package. The package must use (or export to) SVG format. If your software doesn't create/export SVG, you can probably use Inkscape to load the file and then save it as SVG. You may have to experiment to see which file export format works best for Inkscape to import.
1. Load your design into K40 Whisperer software (http://www.scorchworks.com/K40whisperer/k40whisperer.html). This software controls the LASER cutter: In K40 Whisperer, click the "Initialize Laser Cutter" button, use the File->Open menu to load a file, wait while the file is imported, check that the preview looks sane, then click "Raster Engrave" if you want engraving, then click "Vector Cut" if you want vector cutting.

## Tips and Quirks

* Inkscape is cross-platform software; it runs on Linux, Windows, and Mac. Use the latest version available!
* The K40 Whisperer website (linked above) has some training videos.
* K40 Whisperer also runs on any of Linux, Windows, and Mac. Driver installation on Windows is a bit painful, especially if you want it to co-exist with the Corel Draw based LASER plugin. The SW is installed on the laptop attached to the LASER cutter at FCCH. Please don't fiddle with the driver installation! No drivers are required on Linux, although you may have to set up permissions to allow regular users to access the device.
* Anything that's black in your SVG file will be engraved (treated as a bitmap image) by K40 Whisperer.
* Anything that's red in your SVG file will be cut (treated as vector data) by K40 Whisperer.
* Anything that's blue in your SVG will be treated as vector engraving. I haven't worked out quite what this is useful for, or made it work well, yet.
* All cutting items should have a narrow/this stroke and no fill.
* Complex objects (especially text) should be converted to paths (in Inkscape, select the object, then use Path menu, Object to Path menu item).
* K40 Whisperer requires the file to contain information re: co-ordinate scaling. Recent versions of Inkscape (e.g. 0.92) will generate this automatically when creating new files. If you have a problematic file without this information, simply loading/saving it in a recent version of Inkscape may solve this. If not, create a new file in Inkscape, and cut/paste all your objects from an Inkscape window with the old file open, and then save the new file.
* K40 Whisperer may not always immediately connect to the LASER cutter even if it's plugged in. Make sure the LASER cutter is plugged in. You may need to unplug/plug the USB cable into the laptop and retry clicking the connect button in K40 Whisperer.

# Old Software Flow: Corel Draw, LASER plugin

TODO: Describe SW flow

## Tips and Tricks

### Inkscape -> Corel Draw SVG export/import

When Corel Draw imports an SVG file from inkscape, it often doesn't work well. One tip to help with this is to convert all Inkscape objects to paths before saving as SVG (select all, Object menu, Convert to paths option). This helps Corel Draw understand the file. Note: Save the converted SVG to a new temporary file; the operation is one way and destructive, so you need to keep your original Inkscape file for further editing in Inkscape.

Once the file is imported into Corel Draw, you'll need to select all objects, right-click, and select the "unlock" menu option so you can move/resize object.s

This process worked well when I (swarren) tried it on a simple file, but had no beneficial effect on a more complex file.

### Inkscape -> Corel Draw cut/paste

The following process seems to work better than having Corel Draw load a file that Inkscape has saved:

* Open the file in Inkscape
* Select everything
* Copy
* Open a new file in Corel Draw
* Paste

This process correctly imported a fairly complex file for me:-)

## Gotchas

### Origin Offset

When cutting or etching, if there is a blank area to the left/top of your design, the software will clip out this space when cutting/engraving, placing the top/left actual object at the origin specified in the LASER software's control panel. This can cause an offset between the location you think the cut/engrave will happen and where it actually does. This is particularly annoying if you cut/engrave different parts of the design at different times (e.g by selectively deleting parts of the design for an engrave operation, then undoing that and deleting other objects for a subsequent cut operation of the same design).

To solve this, simply place a tiny (e.g. 0.01") objects (square, circle, ...) at position x=0, y=0. If deleting objects to run multiple passes over the design, make sure not to delete this object. Now, there's always an object at the top/left of the design, so there's never any empty space, so the origin of the design will always show up at the origin selected in the LASER software dialog. 

### Cancelled Repeats

If you tell the control panel to repeat 4 times, you'll have to confirm each repeat. If you ask for e.g. 4 repeats, but decide you actually only need 3 and hence choose "cancel" when prompted to confirm the 4th repeat, the LASER cutter will possibly remember the instructions for the 4th repeat, and execute when you send it the next job! Power cycling the LASER cutter seems to solve this.

# Material Settings

## Acrylic sheet from Home Depot

This material has thin plastic protective covering. These don't seem to catch fire badly, hence you can cut/engrave slowly.

Engrave: 4-14mA power, 300mm/s.
Pick the power level based on how hard you want to etch.
Feel free to use a slower speed for a harder etch.

Cut: 14mA, 3-6mm/s will cut in one pass.

## Unknown Acrylic sheet with paper backing

This material was found in a member's grandfather's garage and is likely quite old. It has paper protective covering that easily catches fire, which causes the material to melt. Hence, you need to cut faster, and use multiple passes.

Engrave: 4-14mA power, 300mm/s.
Pick the power level based on how hard you want to etch.
Feel free to use a slower speed for a harder etch.

Cut: 14mA, 12mm/s, about 3 passes.