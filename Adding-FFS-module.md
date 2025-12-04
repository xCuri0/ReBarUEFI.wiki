#### Downloads
UEFITool non-NE: [https://github.com/LongSoft/UEFITool/releases/tag/0.28.0](https://github.com/LongSoft/UEFITool/releases/tag/0.28.0)

ReBarDxe: [https://github.com/xCuri0/ReBarUEFI/releases](https://github.com/xCuri0/ReBarUEFI/releases)
If you're coming here from NvStrapsRebar make sure to use NvStrapsRebar.ffs instead.

Start by getting a copy of your motherboard BIOS, you can often find it on the manufacturer's website and it's recommend to use the latest. FYI the words BIOS, UEFI and firmware are used interchangeably throughout this guide as they all refer to the same thing.

It's possible to follow this guide on Linux or macOS but Windows is recommend because MMTool and IFRExtractor GUI are Windows only.

## UEFITool method (recommended)
1. Open your BIOS in UEFITool. As of writing this (December 2025) only non-NE (0.28) supports adding modules.
2. **File -> Search** and do a **Header only** **GUID** search for ```3C1DE39F-D207-408A-AACC-731CFB7F1DD7```. This is the GUID of the **PciBus** module

   ![image](https://user-images.githubusercontent.com/29529557/226793312-0ea5041f-4b6d-4e1a-9ed5-17fb858eb512.png)

   It should show a result like this, this is **PciBus** even if the module name may not display.

   ![image](https://user-images.githubusercontent.com/29529557/226792625-e882311e-f6e9-43e5-9e2b-d71aad3f21ca.png)

    If you don't get any results you can try doing hex search for ```CF8034BE``` or Unicode text search for ```PciBus``` to locate the DXE volume.

**If you get 2 results you will need to add the DXE driver to both volumes**

3. Scroll to the end of the volume that the **DXE driver** is located in. Right click on the last module and select **Insert after**. Pick the **ReBarDxe.ffs** file that you downloaded and click **Open**.

    ![image](https://user-images.githubusercontent.com/29529557/206866972-c4ce9c9d-d2e4-49ad-bcea-219acc5e2de2.png)

4. You should see the **ReBarDxe** module added.

   ![image](https://user-images.githubusercontent.com/29529557/206867112-8cfe77c6-e306-435f-b16a-bc0a6d96abbc.png)

5.  **File -> Save image file** to save your modified BIOS.

## Continue to the next step [Using UEFIPatch](https://github.com/xCuri0/ReBarUEFI/wiki/Using-UEFIPatch).

## MMTool method
**Only use if UEFITool method doesn't work for you**

Usually motherboards from before Skylake uses MMTool 4.50.0.23 while motherboards after use 5.02.0025. If you get `Error in Saving` or `The input image is not Aptio V` it's because you're using the wrong MMTool version.

1. Open MMTool and click **Load Image** to open your BIOS file.

    ![image](https://user-images.githubusercontent.com/29529557/212247309-5577bcb5-5d99-4ba2-aeb6-cc98058ec4a5.png)

2. Click **Browse** and pick **ReBarDxe.ffs** that you downloaded.

3. Select **PciBus** so that the **Vol. Index** gets filled.

    ![image](https://user-images.githubusercontent.com/29529557/212247809-24c4d77c-9f1d-495b-9b03-3de2e5443a2f.png)

4. Click **Insert** and the module should be added. You can now use **Save Image as..** to save the modified BIOS.

    ![image](https://user-images.githubusercontent.com/29529557/212248283-a5617984-0555-4d4a-be68-2f57c9c996b7.png)


## Continue to the next step [Using UEFIPatch](https://github.com/xCuri0/ReBarUEFI/wiki/Using-UEFIPatch).
