==========================================================================
              KRITI - DRONE DESIGN PS FINAL SUBMISSION
==========================================================================

This directory shows the development of the drone design, from the 
first sketch to the final parts ready for manufacturing.

--------------------------------------------------------------------------
FILETREE STRUCTURE
--------------------------------------------------------------------------
end_submission_CAD/
|
|-- 1.0_conceptual_design/
|   |-- 1.0_the_box_v2.SLDPRT
|   |-- 3.0_the_entire_thing_v2.SLDASM
|   |-- 2.0_parts/
|       |-- 2.1_an_arm_side.SLDPRT
|       |-- 2.11_an_arm_mid_2.SLDPRT
|       |-- 2.12_an_arm_side_mirrored.SLDPRT
|       |-- 2.21_back_plate.SLDPRT
|       |-- 2.22_side_plate_1.SLDPRT
|       |-- 2.23_side_plate_2.SLDPRT
|       |-- 2.24_.SLDPRT
|       |-- 2.31_drop_flap.SLDPRT
|       |-- 2.32_stop_flap.SLDPRT
|       |-- arm_subassembly.SLDASM
|       |-- box_subassembly.SLDASM
|
|-- 2.0_manufacturable_design/
|   |-- 4.0_final_arms.SLDPRT
|   |-- 5.1_mid_arm.SLDASM
|   |-- 5.2_side_arm.SLDASM
|   |-- 6.1_.SLDASM
|   |-- 6.2_mirrored/
|       |-- Mirrordrop_flap.step.SLDPRT
|       |-- Mirrorside_1.step.SLDPRT
|       |-- Mirrorside_2a.step.SLDPRT
|       |-- Mirrorstop_flap_front.step.SLDPRT
|       |-- Mirrorstop_flap_rear.step.SLDPRT
|       |-- Mirrorup.step.SLDPRT
|
|-- drawings/
    |-- Hooper_with_arms.pdf
    |-- hopper_walls.pdf
    |-- mid_arm.pdf
    |-- side_arm.pdf

--------------------------------------------------------------------------
[PHASE 1: THE STARTING POINT - CONCEPTUAL DESIGN]
--------------------------------------------------------------------------
The project started in a single workspace where I did all the initial 
testing and design work.

1.0_the_box_v2           : The main starting file. All early design 
                           changes happened here.
                           
From this file, the main frame was broken down and exported into five 
separate plate files:
- 2.21_back_plate
- 2.22_side_plate_1
- 2.23_side_plate_2
- 2.24_.SLDPRT           : The front plate.
- 2.1_an_arm_side        : The base shape for the arms.

--------------------------------------------------------------------------
[PHASE 2: DEVELOPING THE MECHANISMS]
--------------------------------------------------------------------------
Once the frame was set, I focused on the moving parts. I used the 
original 'arm side' as a template to build the rest of the components:

- 2.11 & 2.12            : Middle and mirrored versions of the arm.
- 2.31 & 2.32            : The flaps used to drop or stop items.

These were then put together into the first full versions:
- arm_subassembly        : The moving arm system.
- box_subassembly        : The main body housing.
- 3.0_the_entire_thing_V2: The complete conceptual design.

--------------------------------------------------------------------------
[PHASE 3: PREPARING FOR MANUFACTURING]
--------------------------------------------------------------------------
In this phase, the goal was to make the parts ready for 3D printing and 
laser cutting.

4.0_final_arms           : I saved the full assembly as a .STEP and 
                           brought it back as a part file. I deleted 
                           everything except the arms and flaps, then 
                           cleaned up the geometry so it was easy to 
                           3D print.

5.1 & 5.2 (Mid/Side)     : These are the final subassemblies made from 
                           the polished, 3D-ready parts.

--------------------------------------------------------------------------
[PHASE 4: FINAL ASSEMBLY]
--------------------------------------------------------------------------
6.1_                     : The full and final assembly of the drone.
6.2_mirrored/            : A folder containing the mirrored parts 
                           needed to finish the final assembly.

--------------------------------------------------------------------------
[DRAWINGS]
--------------------------------------------------------------------------
The "drawings" folder contains the manufacturing drawings for various 
parts like the hopper walls and arms. Use these for final production.

==========================================================================
                          END OF LOG
==========================================================================