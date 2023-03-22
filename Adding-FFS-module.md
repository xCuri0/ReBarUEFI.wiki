#### Downloads
UEFITool non-NE: [https://github.com/LongSoft/UEFITool/releases/tag/0.28.0](https://github.com/LongSoft/UEFITool/releases/tag/0.28.0)

ReBarDxe: [https://github.com/xCuri0/ReBarUEFI/releases](https://github.com/xCuri0/ReBarUEFI/releases)

Start by getting a copy of your motherboard BIOS, you can often find it on the manufacturer's website and it's recommend to use the latest. FYI the words BIOS, UEFI and firmware are used interchangeably throughout this guide as they all refer to the same thing.

## UEFITool method (recommended)
1. Open your BIOS in UEFITool. As of writing this (December 2022) only non-NE (0.28) supports adding modules.
2. **File -> Search** and search for ```PciBus```. Make sure Unicode is selected.
![image](https://user-images.githubusercontent.com/29529557/206865882-01d10fa5-efeb-4dff-aee9-3b6850827e9b.png)

   It should find the **PciBus** module, double click it to go to the module. 

   ![image](https://user-images.githubusercontent.com/29529557/206866431-f7cd86ac-eec1-4fa6-b4fe-1271092835d4.png)

   If it doesn't then try doing a **Header only** **GUID** search for ```3C1DE39F-D207-408A-AACC-731CFB7F1DD7``` and the result should be **PciBus** even if it may not display the module name.

   ![image](https://user-images.githubusercontent.com/29529557/226792625-e882311e-f6e9-43e5-9e2b-d71aad3f21ca.png)


3. Scroll to the end of the volume that the **PciBus** module **DXE driver** is located in. Right click on the last module and select **Insert after**. Pick the **ReBarDxe.ffs** file that you downloaded and click **Open**.

    ![image](https://user-images.githubusercontent.com/29529557/206866972-c4ce9c9d-d2e4-49ad-bcea-219acc5e2de2.png).

4. You should see the **ReBarDxe** module added.

   ![image](https://user-images.githubusercontent.com/29529557/206867112-8cfe77c6-e306-435f-b16a-bc0a6d96abbc.png)

5.  **File -> Save image file** to save your modified BIOS.

## Continue to the next step [Using UEFIPatch](https://github.com/xCuri0/ReBarUEFI/wiki/Using-UEFIPatch).

## MMTool method
**Only use if UEFITool method doesn't work for you**

1. Open MMTool and click **Load Image** to open your BIOS file.

    ![image](https://user-images.githubusercontent.com/29529557/212247309-5577bcb5-5d99-4ba2-aeb6-cc98058ec4a5.png)

2. Click **Browse** and pick **ReBarDxe.ffs** that you downloaded.

3. Select **PciBus** so that the **Vol. Index** gets filled.

    ![image](https://user-images.githubusercontent.com/29529557/212247809-24c4d77c-9f1d-495b-9b03-3de2e5443a2f.png)

4. Click **Insert** and the module should be added. You can now use **Save Image as..** to save the modified BIOS.

    ![image](https://user-images.githubusercontent.com/29529557/212248283-a5617984-0555-4d4a-be68-2f57c9c996b7.png)


## Continue to the next step [Using UEFIPatch](https://github.com/xCuri0/ReBarUEFI/wiki/Using-UEFIPatch).
