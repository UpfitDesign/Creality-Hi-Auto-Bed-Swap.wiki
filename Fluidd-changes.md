## Find IP of your printer.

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

## Add macros to interface.

Now we can add shortcuts to macros for easy use. You can type `PLATE_UNLOAD` or `PLATE_LOAD` in `Console`, but if you follow along you will be able to start the sequence with single click of the mouse.

<img width="1079" height="1044" alt="img-2025-12-09-12-52-06" src="https://github.com/user-attachments/assets/c2dde5a9-290e-469b-86fe-2467816a03eb" /><br/><br/>

Go to: `Settings -> Macros`

<img width="1079" height="602" alt="img-2025-12-09-12-54-40" src="https://github.com/user-attachments/assets/ad43c773-cdff-483a-ab23-e55a18a1609e" /><br/><br/>

Click on `+ ADD CATEGORY` and add name. I use "Upfit"

<img width="528" height="421" alt="img-2025-12-09-12-56-36" src="https://github.com/user-attachments/assets/df5e6285-d783-4868-8ade-b30ad0c4b8d9" /><br/><br/>

You should have to categories now:

<img width="1079" height="406" alt="img-2025-12-09-12-57-34" src="https://github.com/user-attachments/assets/1fe5c0f2-f8b6-4b31-a2a5-14783af09143" /><br/><br/>

Click on `Uncategorized` and in the search bar type `plate`

<img width="1079" height="380" alt="img-2025-12-09-12-59-03" src="https://github.com/user-attachments/assets/efdef3b3-c73b-47d8-bc15-8dc19908bbef" /><br/><br/>

It should filter out other macros and leave only newly created by us.

<img width="1079" height="408" alt="img-2025-12-09-12-59-57" src="https://github.com/user-attachments/assets/ff67398d-ef12-4a65-9da9-109aed71ec8a" /><br/><br/>

For each macro edit `Category` to `Upfit` and Enable `Disabled when printing` as follow:

<img width="580" height="499" alt="img-2025-12-09-13-01-43" src="https://github.com/user-attachments/assets/44bd9bc4-1c06-4f2d-9588-5bfd66f30309" /><br/><br/>

Now macros will disappear from `Uncategorized` category and shows under `Upfit`.  
<img width="1079" height="297" alt="img-2025-12-09-13-04-05" src="https://github.com/user-attachments/assets/5821166e-6047-48d0-a3a3-a854a8f84b7e" /><br/><br/>

Go back to home menu of Fluidd and you should see shortcuts to macros in `Macros` menu, just under `Tool` panel.

<img width="1080" height="1920" alt="img-2025-12-09-13-05-58" src="https://github.com/user-attachments/assets/00848981-a0dc-4829-a982-7276b175dc07" /><br/><br/>

Now when you click on the macro printer will start the sequence.

All done!

> [!TIP]
> Printer needs to home first before macro can be executed. Otherwise you will see error.

<img width="845" height="198" alt="img-2025-12-09-13-12-17" src="https://github.com/user-attachments/assets/b5989c18-1c72-4fda-9ef6-1bbb0de69b91" /><br/><br/>

Just press `Home Z` from `Tool` panel. Once printer home, it will keep it's coordinates and macros will work.

<img width="319" height="246" alt="image" src="https://github.com/user-attachments/assets/f5496a4a-d1cf-4546-83dc-550c015830ca" />




