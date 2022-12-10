#### Downloads
UEFITool non-NE: [https://github.com/LongSoft/UEFITool/releases/tag/0.28.0](https://github.com/LongSoft/UEFITool/releases/tag/0.28.0) 

ReBarDxe: [https://github.com/xCuri0/ReBarUEFI/releases](https://github.com/xCuri0/ReBarUEFI/releases)

1. Open your BIOS in UEFITool. As of writing this (December 2022) only non-NE (0.28) supports adding modules
2. **File -> Search** and search for ```PciBus```. Make sure Unicode is selected
![image](https://user-images.githubusercontent.com/29529557/206865882-01d10fa5-efeb-4dff-aee9-3b6850827e9b.png)

   It should find the PciBus module, double click it to go to the module.

   ![image](https://user-images.githubusercontent.com/29529557/206866431-f7cd86ac-eec1-4fa6-b4fe-1271092835d4.png)

3. Scroll to the end of the volume that the **PciBus** module **DXE driver** is located in. Right click on the last module and select **Insert after**.
![image](https://user-images.githubusercontent.com/29529557/206866972-c4ce9c9d-d2e4-49ad-bcea-219acc5e2de2.png). Select the **ReBarDxe.ffs** file that you downloaded and click **Open**.

4. You should see the **ReBarDxe** module added.

   ![image](https://user-images.githubusercontent.com/29529557/206867112-8cfe77c6-e306-435f-b16a-bc0a6d96abbc.png)

5.  **File -> Save image file** to save your modified BIOS. Your BIOS probably still needs to be patched before flashing so continue to [Using UEFIPatch](https://github.com/xCuri0/ReBarUEFI/wiki/Using-UEFIPatch)

If you're having an issues flashing BIOS see [[Guide] How to flash a modded AMI UEFI BIOS](https://winraid.level1techs.com/t/guide-how-to-flash-a-modded-ami-uefi-bios/30627)

See [Common issues (and fixes)](https://github.com/xCuri0/ReBarUEFI/wiki/Common-issues-(and-fixes)) if you're having any issues after flashing the modified BIOS.

