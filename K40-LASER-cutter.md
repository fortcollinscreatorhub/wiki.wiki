**(please do not rename or delete this page; the QR code attached to the equipment links here)**

# Purpose

This page documents Fort Collins Creator Hub's K40 LASER cutter.

# New Software Flow: K40 Whisperer

TODO: Describe SW flow

# Old Software Flow: Corel Draw, 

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