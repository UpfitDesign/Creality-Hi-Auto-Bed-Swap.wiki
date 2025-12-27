### Disable purge line

 Disable purge line at the start of the print and replace it with skirt around object. This will allow for easy removal of the line together with printed objects. It is much better as many times you just forget to remove this small line.

`Edit printer preset`

![Edit printer preset](https://github.com/UpfitDesign/Creality-Hi-Auto-Bed-Swap/blob/main/pictures/screenshots/printersettings.png?raw=true)

Then go to: `Machine G-Code -> Machine start G-code`

![Edit printer preset -> Machine G-Code -> Machine start G-code](https://github.com/UpfitDesign/Creality-Hi-Auto-Bed-Swap/blob/main/pictures/screenshots/machinestartgcode.png?raw=true)

[machine_start_gcode](https://github.com/UpfitDesign/Creality-Hi-Auto-Bed-Swap/blob/main/slicer%20settings/machine_start_gcode) <- right click open in new tab

Comment out these lines with `;` at the beginning of each line:

```
;G1 Z3 F600  
;M83  
;G1 Y150 F12000  
;G1 X0 F12000  
;G1 Z0.2 F600  
;G1 X0 Y150 F6000  
;G1 E0.8 F300  
;G1 X0 Y0 E9 F{filament_max_volumetric_speed[initial_extruder]/0.3*60}  
;G1 X150 Y0 E9 F{filament_max_volumetric_speed[initial_extruder]/0.3*60}
```

Save preset with new name -> Hi 0.4 Plate change

Your new preset should be selected

<img width="592" height="325" alt="img-2025-12-09-11-24-05" src="https://github.com/user-attachments/assets/3cebc27a-dc08-4887-ab31-02fcc1397b87" />

When you slice file always add skirt around object. This way printer will purge thin line to build up pressure inside nozzle.

<img width="712" height="461" alt="img-2025-12-09-11-26-52" src="https://github.com/user-attachments/assets/c470f600-ff09-4415-8608-7ae580ccf8f0" />

You can save new changes to slicing profile.

<img width="646" height="256" alt="img-2025-12-09-11-30-56" src="https://github.com/user-attachments/assets/f03ac5a1-c388-48bb-b82b-40e1e5a1f3f8" />

Your sliced file now includes skirt line (thin green line) around objets.

<img width="818" height="506" alt="img-2025-12-09-11-28-21" src="https://github.com/user-attachments/assets/27cf3892-689e-48fb-b01f-6e9965c01a54" />  
<br/><br/>

These changes to slicer allow for smooth operation. I highly recommend them!

### Printer commands for automatic build plate swap.

These changes use gcode macro commands to unload build plate at the end of a print job and load new plate ready for new print job.

`Edit printer preset`

![Edit printer preset](https://github.com/UpfitDesign/Creality-Hi-Auto-Bed-Swap/blob/main/pictures/screenshots/printersettings.png?raw=true)

Then go to: `Machine G-Code -> Machine end G-code`

![Edit printer preset -> Machine G-Code -> Machine start G-code](https://github.com/UpfitDesign/Creality-Hi-Auto-Bed-Swap/blob/main/pictures/screenshots/machineendgcode.png?raw=true)

[`machine_end_gcode`](https://github.com/UpfitDesign/Creality-Hi-Auto-Bed-Swap/blob/main/slicer%20settings/machine_end_gcode) <- right click open in new tab

Add these lines:
```
M140 S0  
M104 S0  
PLATE_UNLOAD  
PLATE_LOAD  
M84
```
Save changes to slicing profile -> Hi 0.4 Plate change

> [!IMPORTANT]
> You still need to add [custom gcode macros](https://github.com/UpfitDesign/Creality-Hi-Auto-Bed-Swap/wiki/Fluidd-changes#add-custom-gcode-macros) to each printer you want to use.
