### Find IP of your printer.

We need to find local IP of your printer. There are several ways to do it.

Go to: <a href="https://www.crealitycloud.com/en/workbench-beta/?tab=0" target="_blank">Creality Cloud Workbench</a> <- right click and open in new tab


<img width="581" height="307" alt="img-2025-12-09-12-00-38" src="https://github.com/user-attachments/assets/18ff0c54-b83b-41a6-b147-fb22cc6ab3b2" /><br/><br/>


Find your Hi printer and click green icon in the right top corner of printer tab.


Go to: `Device Information` tab


<img width="611" height="789" alt="Screenshot from 2025-12-09 12-09-50" src="https://github.com/user-attachments/assets/d853f644-7d14-4221-9cb5-282a83b1a99b" /><br/><br/>

Under IP you will see your local IP for printer.  
My IP is `192.168.68.162`


Type it in any browser tab like that:

`http://192.168.68.162:4408`


<img width="599" height="214" alt="img-2025-12-09-12-15-52" src="https://github.com/user-attachments/assets/e6226ea1-60d4-40a5-b28f-f161539840b3" /><br/><br/>

You will open Fluidd server for your printer. It is similar to Creality interface with few more options. In here we will add custom gcode macros for loading and unloading bed plates.

## Add custom gcode macros.

Go to: `Configuration`.  
Vertical menu on the left hand side.

<img width="584" height="635" alt="img-2025-12-09-12-22-07" src="https://github.com/user-attachments/assets/b458caff-cdae-4c95-a78a-f7cbd551aa86" /><br/<br/>

Once opened you will see `{...} Configuration Files`  
Scroll down and find file `gcode_macro.cfg`

<img width="1099" height="1008" alt="img-2025-12-09-12-25-11" src="https://github.com/user-attachments/assets/de8de296-699b-4a47-bc08-b27a191ee305" /><br/><br/>

When you click on it, file should open and look like this:

<img width="1078" height="1154" alt="img-2025-12-09-12-26-42" src="https://github.com/user-attachments/assets/7108e11b-9ab3-4c4c-a0d3-64361090266b" /><br/><br/>

> [!CAUTION]
> Be careful to not change anything else in this file!


Scroll down to the end of the file and add custom gcode macros for bed change.  
Open this link, copy and paste text:

[gcode_macro.cfg](https://github.com/UpfitDesign/Creality-Hi-Auto-Bed-Swap/blob/23273ccc6b6e7854159dfa8d4d227cc83dd60898/gcode_macro.cfg) <- right click and open in new tab


<img width="1080" height="1920" alt="img-2025-12-09-12-30-12" src="https://github.com/user-attachments/assets/f3a59e9d-c0c8-4277-9d56-9c26144f4d51" /><br/><br/>

Save the file and restart your printer by turning off power to it. Klipper firmware restart is not reliable due to changes made by Creality. 


> [!CAUTION]
> You must power cycle your printer!



