# Circuit diagrams

Fritzing drawings of the motor shield (Arduino Uno + TMC2209).

| File | Content |
|---|---|
| `Motor_Schaltplan.fzz` | Current drawing: schematic, breadboard and PCB view. **Edit this one.** |
| `Motor_Schaltplan.png`, `Motor_Steckplatine.png` | Previews of the schematic and breadboard view |
| `Motor.fz` | Original file of the PCB as built. Reference only, do not edit. |
| `parts/` | TMC2209 part needed by `Motor.fz` |
| `controllerfront.pptx` | Front panel layout |

## Open the current drawing

1. Install [Fritzing](https://fritzing.org) (the files were saved with version 1.0.1).
2. Open `Motor_Schaltplan.fzz` with *File > Open*.

The file already contains the custom TMC2209 part, so nothing else is needed.
Keep saving it as `.fzz`; a plain `.fz` does not include the part.

## Open the original PCB file

`Motor.fz` does not include the TMC2209 part. If the part is not yet in your
Fritzing library:

1. Close Fritzing.
2. Copy the files from `parts/` to your Fritzing parts folder (on Windows
   `Documents\Fritzing\parts`) and **rename** them as shown. Create missing folders.

   | File in `parts/` | Copy to |
   |---|---|
   | `part.tmc2209-bigtree_1.fzp` | `user\tmc2209-bigtree_1.fzp` |
   | `svg.breadboard.tmc2209-bigtree_1_breadboard.svg` | `svg\user\breadboard\tmc2209-bigtree_1_breadboard.svg` |
   | `svg.pcb.tmc2209-bigtree_1_pcb.svg` | `svg\user\pcb\tmc2209-bigtree_1_pcb.svg` |
   | `svg.schematic.tmc2209-bigtree_1_schematic.svg` | `svg\user\schematic\tmc2209-bigtree_1_schematic.svg` |

3. Start Fritzing and open `Motor.fz`.

## Motor pin names

The original part labels the motor pins B2, B1, A1, A2. The controller board and
the PCB pads are labelled 1B, 1A, 2A, 2B (same order, top to bottom).
`Motor_Schaltplan.fzz` uses the names printed on the board.
