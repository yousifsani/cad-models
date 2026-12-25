# 6-DOF robot arm with gripper

| Front | Rear |
| --- | --- |
| ![Robot arm, front view](<Robot arm with gripper.png>) | ![Robot arm, rear view](<Robot arm rear view.png>) |

Seven parts, from the base plate to the gripper. In the saved pose the arm measures 1335 × 1207 × 555 mm.

Open [Assem1.SLDASM](Assem1.SLDASM) in SolidWorks 2022 or newer, or [the STEP file](step/robot-arm-assembly.STEP) in any other CAD program.

## Parts

Sizes were measured from the STEP file.

| Part | SolidWorks | STL | Size (mm) |
| --- | --- | --- | --- |
| Base plate | [Base](Base.SLDPRT) | [View](stl/Base.stl) | 555 × 10 × 555 |
| Base body | [Base_part_2](Base_part_2.SLDPRT) | [View](stl/Base_part_2.stl) | 436 × 270 × 400 |
| Shoulder | [Upper_part_3](Upper_part_3.SLDPRT) | [View](stl/Upper_part_3.stl) | 320 × 466 × 320 |
| Upper arm | [upper_part_4](upper_part_4.SLDPRT) | [View](stl/upper_part_4.stl) | 260 × 700 × 250 |
| Forearm | [Part_5](Part_5.SLDPRT) | [View](stl/Part_5.stl) | 595 × 297.5 × 160 |
| Wrist | [part_6](part_6.SLDPRT) | [View](stl/part_6.stl) | 200 × 130 × 100 |
| Gripper | [Part 7](<Part 7.SLDPRT>) | [View](stl/Part_7.stl) | 110 × 248 × 117.1 |

## Good to know

- The STL files are full size, in millimetres. Most parts are too big for a desktop printer, so scale them all by the same amount.
- They were made from the STEP file with a 0.15 mm tolerance.
