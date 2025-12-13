Welcome to the Creality-Hi-Auto-Bed-Swap wiki!

This WiKi explain how to add custom gcode macros to printer and slicer.  
Please follow it as:

- disable purge line and enable skirt outer line [link](https://github.com/UpfitDesign/Creality-Hi-Auto-Bed-Swap/wiki/Slicer-gcode-settings#disable-purge-line)
- add code to `machine end gcode` [link](https://github.com/UpfitDesign/Creality-Hi-Auto-Bed-Swap/wiki/Slicer-gcode-settings#printer-commands-for-automatic-build-plate-swap)
- add macros to fluidd [link](https://github.com/UpfitDesign/Creality-Hi-Auto-Bed-Swap/wiki/Fluidd-changes)

Things to do:
- create step by step assembly instructions
- create file combiner for merging separate print files.
- add custom gcode file with empty print, to trigger actions

System is installed on stock printer without any other modifications. All part are printed on Creality Hi printer using PLA.

Due to very limited version of fluidd running on Creality Hi printers `job queue` cannot auto load next print job. You can manually ad jobs to queue but only manual resume works.

If you slice your file with added changes to print profile, printer will reload plate. This way you can trigger new print remotely over the cloud interface. If you can access your printer IP then bed plate changes are possible.


|[SumUp payment link](https://pay.sumup.com/b2c/QNTAOLPP)|
| :---: |
|<img width="300" alt="image" src="https://github.com/user-attachments/assets/2f67ead8-05cd-4a16-bf5b-e1706fdb4ead" />|
|2025 Upfit Design Ltd|

