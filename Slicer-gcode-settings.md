### Recommended -> Disable square purge line at the start of the print and replace it with skirt around object.

 This will allow for easy removal of the line together with printed objects. It is much better as many times you just forget to remove this small line.

`Edit printer preset`

![Edit printer preset](https://github.com/UpfitDesign/Creality-Hi-Auto-Bed-Swap/blob/main/pictures/screenshots/printersettings.png?raw=true)

Then go to: `Machine G-Code -> Machine start G-code`

![Edit printer preset -> Machine G-Code -> Machine start G-code](https://github.com/UpfitDesign/Creality-Hi-Auto-Bed-Swap/blob/main/pictures/screenshots/machinestartgcode.png?raw=true)

Comment out these lines with ; at the beginning of each line:

;G1 Z3 F600  
;M83  
;G1 Y150 F12000  
;G1 X0 F12000  
;G1 Z0.2 F600  
;G1 X0 Y150 F6000  
;G1 E0.8 F300  
;G1 X0 Y0 E9 F{filament_max_volumetric_speed[initial_extruder]/0.3*60}  
;G1 X150 Y0 E9 F{filament_max_volumetric_speed[initial_extruder]/0.3*60}

Save preset with new name -> Hi 0.4 Plate change