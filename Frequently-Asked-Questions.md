## General

### How is CAMmill pronounced?

The intended pronounciation is: **CAM - MILL**.

## Import

### I'm getting warnings when importing DXF files, what does that mean?

DXF import sometimes produces warning messages like ```dxf: ### TOO MANY LINES ##```. This means the DXF file is using features that the CAMmill importer does not handle.

When using Inkscape, the easiest way to produces DXF files without unsupported entities is to convert all Bezier curves to short line segments using
```bash
Extensions -> Modify Path -> Flatten Beziers
```
The value given in the dialog will determine the length of the line segments. Lower values will produce smoother results, but also much more line segments. As export file format, use "Desktop Cutting Plotter (AutoCAD DXF R14)".

### How is Batch-Mode supposed to work?
```bash
cammill -bm 1 test.dxf > test.ngc
```

run ```cammill -h```, ```man cammill``` or look into [[Commandline Arguments]] for more details.

## Working with the source code

### HOWTO update the source code to the latest git version

run ```make pull``` in the cammill/ directory. This does a ```git pull --rebase```.