
```usage: cammill [OPTIONS] FILE```

| Argument      | Type  | Name     | Comment  |
| ------------- |-------|----------|---------|
| -zo | FLOAT |  View-Zoom | view-zoom |
| -hl | 0/1 |  View-Helplines | show helplines |
| -sg | 0/1 |  View-ShowGrid | show grid |
| -st | 0/1 |  View-ShowTool | show tool-diameter |
| -vt | 0/1 |  View-Textures | show textures |
| -rx | FLOAT |  View-Rotate-X | View-Rotate X |
| -ry | FLOAT |  View-Rotate-Y | View-Rotate Y |
| -rz | FLOAT |  View-Rotate-Z | View-Rotate Z |
| -tx | INT |  View-Translate-X | View-Translate X |
| -ty | INT |  View-Translate-Y | View-Translate Y |
| -gs | FLOAT |  View-Grid-Size | size of the grid |
| -as | FLOAT |  View-Arrow-Scale | size of arrows |
| -d | FILE |  View-DXF-File | dxf-filename |
| -tp | INT |  Tool-Select | selected tool from tooltable |
| -tn | INT |  Tool-Number | tool-number |
| -td | DOUBLE |  Tool-Diameter | tool-diameter |
| -ts | INT |  Tool-Speed | real spindle-speed |
| -tw | INT |  Tool-Flutes | flutes of the tool, to calculate max toolspeed and feedrate |
| -tt | FILE |  Tool-Table | the tooltable filename |
| -fr | INT |  Milling-FeedRate | real feedrate |
| -pr | INT |  Milling-PlungeRate | plunge feedrate |
| -md | DOUBLE |  Milling-Depth | end depth |
| -msp | DOUBLE |  Milling-Z-Step | depth per step |
| -msm | DOUBLE |  Milling-Save-Move | save move z-position |
| -oc | 0/1 |  Milling-Overcut | overcutting edges |
| -lm | 0/1 |  Milling-Lasermode | lasermode, depth=0.0, turn on/off per object |
| -mr | 0/1 |  Milling-Climb | reverse milling direction / climb milling |
| -no | 0/1 |  Milling-NoOffsets | without tool-offsets |
| -mp | 0/1 |  Milling-Pocket | mill pockets inside |
| -ps | INT |  Milling-Pocket-Stepover | pocket-stepover in percent / relative to the Tool-Diameter |
| -vm | 0/1 |  Milling-Velocity-Mode | Velocity-Mode G61/G64 P... |
| -bt | DOUBLE |  Milling-Blending Tolerance | Blending Tolerance G64 P? |
| -mt | 0/1 |  Milling-Mill Text | mill mtext from dxf-files |
| -nd | 0/1 |  Milling-NC-Debug | output objects whithout offsets / for debuging |
| -hu | 0/1 |  Holding-Tabs-Activate | using holding-tabs |
| -tg | 0/1 |  Holding-Tabs-Show Grid | show tab-grid |
| -htd | DOUBLE |  Holding-Tabs-Depth | depth of the holding-tabs |
| -htl | DOUBLE |  Holding-Tabs-Length | length of the holding-tabs |
| -htt | 0/1 |  Holding-Tabs-Triangle-Type | type of the holding-tabs |
| -ht | 0/1 |  Holding-Tabs-On Open | holding-tabs on open contours |
| -hti | 0/1 |  Holding-Tabs-On Inside | holding-tabs on inside-contours |
| -hto | 0/1 |  Holding-Tabs-On Outside | holding-tabs on outside-contours |
| -htx | DOUBLE |  Holding-Tabs-X-Grid | X-grid of the holding-tabs |
| -hty | DOUBLE |  Holding-Tabs-Y-Grid | Y-grid of the holding-tabs |
| -fs | INT |  Machine-Fastmove-Speed | fast-move speed of the machine, to calculate the milling-time |
| -mpt | INT |  Machine-Post | post-processor selection |
| -o | FILE |  Milling-Output-File | gcode-output filename |
| -ms | INT |  Material-Select | material selection to calculate feedrate and spindlespeed |
| -pc | STRING |  Milling-Post-Command | you can use this to copy the gcode to your cnc-machine |
| -objs | INT |  Objects-Select | object selection |
| -obju | 0/1 |  Objects-Use | use this object |
| -objf | 0/1 |  Objects-Overwrite | override global parameters for this object |
| -objc | 0/1 |  Objects-Climb | Climb Milling |
| -objo | INT |  Objects-Offset | Offset |
| -objv | 0/1 |  Objects-Overcut | admit an internal cutting error due to the tool diameter |
| -objp | 0/1 |  Objects-Pocket | Pocket cutting |
| -objl | 0/1 |  Objects-Laser | Laser cutting |
| -objd | DOUBLE |  Objects-Depth | end depth |
| -objt | 0/1 |  Objects-Holding-Tab's | use holding tabs |
| -mo | INT |  Objects-Order | Auto= first internal then external, -1 -> -5 = mill first, 1 -> 5 = mill last |
| -rm | 0/1 |  Rotary-Activate | rotarymode to project 2D on rotating axis |
| -ra | INT |  Rotary-Axis | axis that used as rotating axis |
| -rd | DOUBLE |  Rotary-Diameter | diameter of the material for the rotary-mode |
| -to | 0/1 |  Tangencial-Activate | tangencial-knife cutting, depth=0.0 |
| -ta | INT |  Tangencial-Axis | axis that used as tangencial axis |
| -tm | DOUBLE |  Tangencial-MaxAngle | maximum angle before push up the knife |
| -mto | DOUBLE |  Misc-Tolerance | Tollerance between points to close objects |
| -te | INT |  Misc-Parameter | Tabs or Expander for Parameter |
| -sa | 0/1 |  Misc-Setup-Autosave | Save setup at exit |


