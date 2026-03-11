Assembly of this modification typically takes around 1 hour, depending on experience and tools available.
To make the process straightforward, the build plates (printed parts) are clearly grouped into sub-assemblies with labeled parts and identifiers for easy recognition.  

The build is conveniently divided into three main stages:  

- Front Assembly – Includes the lever mechanism and printer mount point.  
- Top Assembly – Focuses on push lever mechanism.  
- Back Assembly – Completes the structure with rear build plates stand and loading mechanism.  
- Build plate Assembly

Building in this staged order ensures proper alignment and makes the process more manageable. Detailed step-by-step instructions, photos, and tips are provided in the Wiki.  
Let me know if you'd like a more detailed assembly guide outline, time estimates per stage, or required tools list!  
All part are printed on Creality Hi printer using PLA filament.

## Front Assembly

The front assembly features easy-to-operate levers that reliably unload the completed build plate by releasing it from the printer's magnetic bed.  
The lever arms incorporate integrated printed coil springs, providing the necessary spring-back action entirely through 3D-printed geometry—no metal springs or additional hardware required.  
This approach keeps the design extremely minimal, reduces the overall hardware count to a bare minimum (primarily just alignment pins and basic fasteners), and makes the mod more accessible: anyone with a printer can produce all functional parts themselves.  
By relying on clever printed features and coils for the spring mechanism, the front assembly stays lightweight, cost-effective, and easy to assemble/replace.

| Picture | Description |
| --- | --- |
|  <a href="https://github.com/user-attachments/assets/69cdc127-843b-4573-8fbd-efeebbb2b71e"><img src="https://github.com/user-attachments/assets/69cdc127-843b-4573-8fbd-efeebbb2b71e" alt="" width="600" /></a> | Build plates No.: 1, 2<br/><br/>Parts printed:<br/>FR1, FR2, FR3,<br/>FL1, FL2, FL3, <br/>FM1, BM2, BM3,<br/>PIN<br/><br/>Total hardware:<br/>4x M5x20mm,<br/>4x M5x35mm|

### Right arm

| Picture | Description |
| --- | --- |
| <img width="600" alt="" src="https://github.com/user-attachments/assets/9a812da8-6654-4962-a9d2-006f6d3d8c7d" /> | Printed parts:<br/>FR1, FR2, FR3, FM1<br/><br/>Hardware:<br/>2x M5x20mm.<br/>2x M5x35mm | 
| <img width="600" alt="" src="https://github.com/user-attachments/assets/708a0bea-a6a4-42e2-944d-10b500f44d4f" /> | Tap holes for M5x20mm bolts as parts may split apart when tightening bolts. Where M5x35mm bolt is acting as a pivot point drill holes with 5mm drill bit. Lever arm needs springy action to correctly engage with build plate. Do not over tighten bolts!<br/><br/> You can find part numbers within 3mf file in slicer in the left hand side menu.|
| <img width="600" alt="" src="https://github.com/user-attachments/assets/8356ad0a-9a4a-4199-9ebd-db22debf6139" /> | In part FR3 drill two holes with 5mm drill bit. |
| <img width="600" alt="" src="https://github.com/user-attachments/assets/6d580b51-de94-4e54-80ee-ebc954361477" /> | These ends with studs needs tapping for M5x20mm bolt. Other end holes needs drilling with 5mm drill bit, so M5x35mm bolt can pass trough easily. |


### Left arm

| Picture | Description |
| --- | --- |
| <img width="600" alt="" src="https://github.com/user-attachments/assets/0c2f841d-5194-4d74-b5d0-459e22259100" /> | Printed parts:<br/>FL1, FL2, FL3, FM1<br/><br/>Hardware:<br/>2x M5x20mm.<br/>2x M5x35mm | 
| <img width="600" alt="" src="https://github.com/user-attachments/assets/1d786595-777d-4139-bf82-65ba9f94752f" /> | Tap holes for M5x20mm bolts as parts may split apart when tightening bolts. Where M5x35mm bolt is acting as a pivot point drill holes with 5mm drill bit. Lever arm needs springy action to correctly engage with build plate. Do not over tighten bolts! |
| <img width="600" alt="" src="https://github.com/user-attachments/assets/8356ad0a-9a4a-4199-9ebd-db22debf6139" /> | In part FL3 drill two holes with 5mm drill bit. |
| <img width="600" alt="" src="https://github.com/user-attachments/assets/20a2a52e-9f9e-4990-a56f-97076f4e8543" /> | These ends with studs needs tapping for M5x20mm bolt. Other end holes needs drilling with 5mm drill bit, so M5x35mm bolt can pass trough easily. |

### Printer stand

The stand is designed to allow the entire printer to be easily placed onto (or "dropped into") the stand without requiring any permanent bolting or fasteners.  
The printer base simply rests securely on the stand's locating features, held in place by gravity and precise alignment pins/guides. This makes setup quick and fully reversible—you can lift the printer off the stand at any time for maintenance, relocation, or storage, while still benefiting from rock-solid positioning during operation.  
No tools, screws, or permanent modifications to the printer are needed, offering maximum flexibility and convenience.

| Picture | Description |
| --- | --- |
| <img width="600" alt="" src="https://github.com/user-attachments/assets/c978099a-12c1-4a47-a508-f2a0924ffc63" /> | Printed parts:<br/>FM1, BM2, BM3, PIN<br/><br/>Hardware:<br/>none |
| <img width="600" alt="" src="https://github.com/user-attachments/assets/09519439-1f70-4fc2-a5d1-60df1b1dd086" /> | Connect parts FM1, BM2 and BM3 together and secure with PIN. Make sure to clean pin holes from any supports. |

Printer front assembly is ready now. Store it away. We will come back to it later on.

## Top Assembly

The top assembly is a simple snap-on attachment that securely clips over the top crossbar of the printer (no bolts or permanent fixes required).  
Its primary function is to position a lever arm directly in the path of the print head. During a plate change sequence, the X-axis moves the print head to push against this lever arm, which in turn activates the back release levers to drop on new build plate and allow build plate to load it.  
This design cleverly leverages the existing high torque of the X-axis—already capable of driving the filament cutter for color/material changes—to perform the mechanical release action reliably.
For safety, the snap-on mounting ensures that if anything goes wrong (e.g., excessive force or a jam), the top assembly simply pops off without causing damage to the printer or the mod.  
The attachment reduces maximum print height by approximately 5 mm. In practice, this rarely causes issues for most prints.
If full build height is needed for a specific job, the top assembly can be quickly removed in seconds—no tools required—and reinstalled afterward.  

A dedicated reloading sequence (including plate ejection and new plate loading) will be implemented via a custom G-code macro.

| Picture | Description |
| --- | --- |
|  <img width="600" alt="" src="https://github.com/user-attachments/assets/d1be53d7-16fe-40a8-8ebe-c532c196df13" /> | Build plates No.: 4, 5<br/><br/>Parts printed:<br/>T1, T2, T3, T4<br/><br/>Total hardware:<br/> 1x M5x20mm,<br/>2x M3x20mm,<br/>2x M5 grub screw,<br/>1x 690mm tubing |
| <img width="600" alt="" src="https://github.com/user-attachments/assets/cd77222d-2b60-4454-b0b4-ca5a1ea74458" /> |  |


## Back Assembly

The back assembly forms the heart of this modification, housing the innovative stacking and feeding system for multiple build plates.
It features a series of lever arms that precisely push the stack of queued build plates forward, one at a time. When the front release levers drop a finished plate, the back levers advance the next plate in the queue, allowing it to smoothly catch on the printer's build bed and lock into position for the next print.  
This design enables true batch printing by securely queuing several build plates in a vertical stack, ready for automatic sequential loading.
All structural parts in the back assembly are cleverly connected using printed pins (no screws or metal fasteners required). This pin-based approach not only simplifies assembly but also ensures the entire mechanism can be fully 3D-printed on the Hi printer itself—making the mod highly self-replicable and accessible.

| Picture | Description |
| --- | --- |
|  <img width="600" alt="" src="https://github.com/user-attachments/assets/2d0cd099-76ad-49f7-ad14-40c74d7c16f0" /> | Build plates No.: 6, 7, 8, 9<br/><br/>Parts printed:<br/>BR2, BR3, BR4, BR5<br/>BL2, BL3, BL4<br/>BM4, BM5<br/>PR1, PR2, PR3<br/>PL1, PL2, PL3<br/>12x PINs<br/><br/>Total hardware:<br/> 8x M5x20mm,<br/>2x M5x35mm,<br/>8x M5 washers,<br/>1x 205mm tubing |

### Right Hand Assembly

| Picture | Description |
| --- | --- |
| <img width="600" alt="" src="https://github.com/user-attachments/assets/673c339e-1454-47ad-b8ee-e6766d070302" /> | Parts printed:<br/>BR2, BR3, BR4, BR5<br/>PR1, PR2, PR3<br/>5x PINs<br/><br/>Hardware:<br/> 4x M5x20mm,<br/>2x M5x35mm,<br/>4x M5 washers,<br/>1x 205mm tubing |
| <img width="600" alt="" src="https://github.com/user-attachments/assets/a76536de-479e-4ee7-97b8-ac818cd09faf" /> | Holes in part no. BR5 needs tapping with M5 tap. |
| <img width="600" alt="" src="https://github.com/user-attachments/assets/f39c6464-5f8b-4188-a212-edd5f5636de1" /> | Two holes in part no. BR2 needs tapping with M5 tap. |
| <img width="600" alt="" src="https://github.com/user-attachments/assets/c793cbe4-8be0-424d-b366-6863b86e456f" /> | Holes in parts no. PR2, PR3 needs drilling with 5mm drill bit. <br/>M5x20mm bolts must easily pass trough. |
| <img width="600" alt="" src="https://github.com/user-attachments/assets/bc95f361-fe8f-4c37-a063-ab0434876c06" /> | Assemble parts BR2, BR3, BR4. <br/>Once parts clipped together secure them with PINs. <br/>They should slide in fully. <br/>They can be removed, however it is a bit hard to do so. |
| <img width="600" alt="" src="https://github.com/user-attachments/assets/6b5c60b9-6447-4fa4-8aea-d5f7a88173be" /> |  |







### Left Hand Assembly

| Picture | Description |
| --- | --- |
| <img width="600" alt="" src="https://github.com/user-attachments/assets/33a0aef4-f25b-4299-9405-53dbaacff274" /> | Parts printed:<br/>BL2, BL3, BL4<br/>PL1, PL2, PL3<br/>5x PINs<br/><br/>Hardware:<br/> 4x M5x20mm,<br/>4x M5 washers |

### Bottom gear slider

| Picture | Description |
| --- | --- |
| <img width="600" alt="image" src="https://github.com/user-attachments/assets/f59807de-3268-4123-969a-cf47c94e761c" /> | Parts printed: <br/>BM6, 2x PINs<br/><br/>Hardware:<br/> 2x M5x30mm,<br/>2x M5 washers |
| <img width="600" alt="image" src="https://github.com/user-attachments/assets/ecb832cc-a777-4420-b89c-687335c5c09e" /> | This BM6 part has been added as slide for gears to help with correct engagement. Make note that previous steps are showing old way of assembly.|





## Build Plate Assembly

Developing a reliable build plate for this system has been a long journey—I've iterated through dozens of front bumper designs, printing and testing them extensively over the past 3 months. After hundreds of automated plate changes and real-world stress testing, this final version delivers excellent performance: consistent loading/unloading, secure bed retention during prints, and smooth release without damage.  
The plates can be successfully printed in PLA for prototyping or lighter use. For best durability and heat resistance (especially during prolonged printing sessions), I strongly recommend using a higher-temperature material like ABS or ABS-GF (glass-fiber reinforced).  
All plate designs are optimized to print directly on the Hi printer itself. When using ABS-GF, enable brim or add "mouse ears" at the corners to ensure strong bed adhesion and prevent warping or peeling.

This self-printable approach keeps the mod accessible and low-cost while achieving professional-grade reliability.

| Picture | Description |
| --- | --- |
|  <img width="600" alt="" src="https://github.com/user-attachments/assets/36687d31-48fe-4dae-94a2-8dece43af444" /> | Build plates No.: 10<br/><br/>Parts printed:<br/>FB1<br/><br/>Total hardware:<br/>2x M2.3x8mm,<br/>Build plate |
| <img width="600" alt="" src="https://github.com/user-attachments/assets/ede0bacb-45f3-4a4f-8b37-b531c4c8dd83" /> | Drill two holes with 2.5mm drill bit. <br/>The build plate is very hard (stainless steel). For easier drilling mark holes with punch. <br/>It is not that important to keep holes exactly, error of 2mm is fine. <br/>Original holes cannot be used as bumper will deform with time and become unreliable. |
| <img width="600" alt="" src="https://github.com/user-attachments/assets/fc67a76b-186f-4a31-bde3-439c53e9ac89" /> | Use M2.3x8mm Phillips screws to secure bumper to build plate. |
| <img width="600" alt="" src="https://github.com/user-attachments/assets/ea50a668-fa2a-4a75-a4c6-b0d6c167a7fa" /> | These self tapping screws are difficult to put. I used small 2mm drill once bumper is in place, to drill out pilot hole. |


## Video

I recorded simple video showing assembly of parts for this system. It is about 45 minutes long.

Please find link here: [Youtube video](https://youtu.be/ULCnG5hj6SM)

System is installed on stock printer without any other modifications.
