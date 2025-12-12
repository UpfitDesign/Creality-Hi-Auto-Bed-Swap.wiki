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

Due to very limited version of fluidd running on Creality Hi printers `job queue` cannot auto load next print job. You can manually ad jobs to queue but only manual resume works.

If you slice your file with added changes to print profile, printer will reload plate. This way you can trigger new print remotely over the cloud interface. If you can access your printer IP then bed plate changes are possible.

> [!CAUTION]
> This project is still in its early development stage. Features may be incomplete, unstable, or not function as expected.
> Use this software and any associated hardware entirely at your own risk.
> I take no responsibility or liability for any damage to your printer, electronics, property, or person that may result from using this project in any form.
> By downloading, building, or using this system, you agree to assume all risks involved.

|[SumUp payment link](https://pay.sumup.com/b2c/QNTAOLPP)|
| :---: |
|<img width="300" alt="image" src="https://github.com/user-attachments/assets/2f67ead8-05cd-4a16-bf5b-e1706fdb4ead" />|
|2025 Upfit Design Ltd|

