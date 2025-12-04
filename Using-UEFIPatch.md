Many consumer motherboards have issues handling 64-bit BARs which are required for Resizable BAR to work at its full size. Here you can find out how to use [UEFIPatch](https://github.com/LongSoft/UEFITool/releases) (part of UEFITool) to patch UEFI to make it compatible with 64-bit BARs and solve various issues.

#### Working patches
* <4GB BAR size limit removal
* <16GB BAR size limit removal
* <64GB BAR size limit removal
* Prevent 64-bit BARs from being downgraded to 32-bit
* Increase MMIO space from 16-32GB to full usage of 512GB/39-bit range (Skylake/Kaby Lake/Coffee Lake)
* Increase MMIO space from 8-16GB to full usage of 512GB/39-bit range (Haswell/Broadwell). The issue of older patches being limited to 64GB has been fixed.
* Increase MMIO space from 16GB to full usage of 64GB/36-bit range (Sandy/Ivy Bridge). **Requires DSDT modification on certain motherboards. See wiki page [DSDT Patching](https://github.com/xCuri0/ReBarUEFI/wiki/DSDT-Patching#sandyivy-bridge-dsdt-patch) for more information.**
* Remove NVRAM whitelist to solve ReBarState ```GetLastError: 5```
* Fix USB 3 ports not working in BIOS with 4G Decoding enabled (Ivy Bridge/Haswell/Broadwell)
* X79 Above 4G Decoding fix

### Using UEFIPatch
1. Download UEFIPatch from [here](https://github.com/LongSoft/UEFITool/releases/tag/0.28.0). As of writing this the latest version is 0.28.0 released in March 2020.
2. Download [patches.txt](https://github.com/xCuri0/ReBarUEFI/blob/master/UEFIPatch/patches.txt) and place it into a folder along with UEFIPatch and your BIOS file. It should look something like this
    ![image](https://user-images.githubusercontent.com/29529557/203281707-0b6f923a-c03a-42f9-849a-574def9a7e12.png)

**You don't have to select individual patches in patches.txt, just use the file as is.**

**X79 systems will need to uncomment (remove `#` on second line with hex codes) the patch `Extend MMIOH limit to fix Above 4G Decoding (X79)`, it's commented because of its possible incompatibility with multi CPU systems. Do not use this patch if your X79 already has working 4G decoding such as on a few AliExpress boards.**

3. Run UEFIPatch on the BIOS file in command prompt/Powershell/terminal. It should look something like below the patches will differ depending on your BIOS
    ![image](https://user-images.githubusercontent.com/29529557/203282404-2b27ed7b-70b1-4ec4-abce-18c0383cfb40.png)

**⚠️ Haswell/Broadwell need to apply [HswAbove4G.txt](https://github.com/xCuri0/ReBarUEFI/blob/master/UEFIPatch/HswAbove4G.txt) after the usual patches in-order for 4G decoding/resizable BAR to function correctly. Use `.\UEFIPatch YOURBIOS.bin.patched .\HswAbove4G.txt -o YOURBIOS.bin.patched` after downloading and placing it in the same folder as UEFIPatch. The patches are separate because they unintentionally get applied on other platforms which could result in undefined behavior.**

<br/>

* **Intel 7 Series Chipset (B75/Z75/H77/Z77/Q75/Q77/C216) will additionally need to apply [IvyUSB3.txt](https://github.com/xCuri0/ReBarUEFI/blob/master/UEFIPatch/IvyUSB3.txt) for functioning USB 3 ports in BIOS with 4G Decoding enabled. Use `.\UEFIPatch YOURBIOS.bin.patched .\IvyUSB3.txt -o YOURBIOS.bin.patched` after downloading and placing it in the same folder as UEFIPatch.**

* **Intel 8 Series Chipset (H81/B85/Q85/Q87/H87/Z87/C222/C224/C226) will additionally need to apply [HswUSB3.txt](https://github.com/xCuri0/ReBarUEFI/blob/master/UEFIPatch/HswUSB3.txt) for functioning USB 3 ports in BIOS with 4G Decoding enabled. Use `.\UEFIPatch YOURBIOS.bin.patched .\HswUSB3.txt -o YOURBIOS.bin.patched` after downloading and placing it in the same folder as UEFIPatch.**

* **Intel 9 Series Chipset (H97/Z97) will additionally need to apply [BdwUSB3.txt](https://github.com/xCuri0/ReBarUEFI/blob/master/UEFIPatch/BdwUSB3.txt) for functioning USB 3 ports in BIOS with 4G Decoding enabled. Use `.\UEFIPatch YOURBIOS.bin.patched .\BdwUSB3.txt -o YOURBIOS.bin.patched` after downloading and placing it in the same folder as UEFIPatch.**

**If you get ```No patches can be applied to input file``` you can skip this and continue to [DSDT Patching](https://github.com/xCuri0/ReBarUEFI/wiki/DSDT-Patching) using the unpatched BIOS file.**

**Any errors reported by UEFIPatch are safe to ignore.**

4. You'll get a new file created with **.patched** as the extension. **This file will be used for the next steps if there isn't pad file issue.** If you used the USB 3 patch make sure there is no file with extension **.patched.patched**.

### Checking for pad file issue
UEFITool/UEFIPatch have a [bug](https://github.com/LongSoft/UEFITool/issues/231) which results in pad file corruption **that affects mostly ASUS motherboards**. Pad file corruption will cause boot failure which can only be fixed by flashing a proper BIOS. You can check for this issue by comparing pad files of the modified volume in UEFITool.

#### Good (both pad files being same, if you can't find pad file in DXE volume it's also ok)
![image](https://github.com/xCuri0/ReBarUEFI/assets/29529557/8f2f1f4d-6a49-4318-be0d-96480abd1d8a)

#### Bad (pad file gets changed)
![image](https://github.com/xCuri0/ReBarUEFI/assets/29529557/a47bbb75-5b38-4b9a-adf4-e9128ad386a2)

### Pad file issue workaround
Until [bug #231](https://github.com/LongSoft/UEFITool/issues/231) is fixed in UEFITool/UEFIPatch this will be required. Note that this requires MMTool which internal AMI software linking it here will probably result in this repo being DMCAed. You can easily find it online though. **For anything from before Skylake that typically uses AMI Aptio IV use MMTool 4.50.0.23 while anything newer should use 5.02.0025.** If you get `Error in Saving` or `The input image is not Aptio V` it's because you're using the wrong MMTool version.

1. Open the **.patched** BIOS in UEFITool and **Extract as is** the .ffs files of the modules that were patched. You can find these by looking at the patches.txt file and seeing which ones were patched. In this case it is PciBus and PciHostBridge.

    ![image](https://user-images.githubusercontent.com/29529557/203289102-75d05b46-f662-4abd-bc12-7c219975f9da.png)

2. Open your **unpatched** BIOS in MMTool (click Load Image). Select the module you want to replace and click the **Replace** tab. Click **Browse** and select the patched .ffs file. Sometimes only the GUID will be visible so check it if FileName is blank.

    ![image](https://user-images.githubusercontent.com/29529557/203290357-771c2f97-b05c-4665-9eb7-cde9b01f21a8.png)

3. Click **Replace**. Repeat this for the other patched .ffs module(s) and be careful not be mix them up.

4. Click **Save Image As** to save the modified BIOS. **This file will be used for the next steps**. 

You can verify if the patches are applied by running UEFIPatch for all the patches you applied on the saved file, it should say `No patches can be applied to input file`. In some rare cases like the Haswell/Broadwell `NBPEI` patch it may apply to a section that was invisible to MMTool (used as a backup?), in this case you should use the patched file it outputs if you can confirm it has no pad file issue.

Verify that the pad files are proper before continuing.

When replacing a **TE Image** (used **only** for the X79 4G decoding fix) you may find that even MMTool still causes pad file issue, in that case you will need to manually do the patch using a hex editor. [@ZOXZX](https://github.com/ZOXZX) explained it in the comment [here](https://github.com/xCuri0/ReBarUEFI/issues/48#issuecomment-1890331162). Also if you have any issues applying the **Runtime** patch it's completely optional (used for EFI applications accessing PCIe BAR like OpenCore boot audio) and you can skip it.


## Continue to [DSDT Patching](https://github.com/xCuri0/ReBarUEFI/wiki/DSDT-Patching)

Thanks [@romulus2k4](https://github.com/romulus2k4) for discovering this workaround for the pad file issues.

<details>
<summary><h3>Creating UEFI patches (for advanced users only, requires some x86 assembly knowledge)</h3></summary>

<img alt="image" src="https://github.com/user-attachments/assets/586dd8d7-a3bf-4e01-ae36-60ac2fb0cbb9" />
(infographic uses the C code generated by Ghidra because x86 assembly is confusing)
<br/>
<br/>

The [MMIOPrint](https://github.com/xCuri0/ReBarUEFI/issues/48#issuecomment-1763741478) tool can be useful to view the UEFI memory map and check if there's any issues with it that require patching.

This image should explain how the `AddMemorySpace` function works, you can usually locate it by looking for `CALL qword ptr [RAX + 0x18]`, the DXE services table / `gDS` corresponds to `RAX`. On most platforms you'll need to search for this in the `PciHostBridge` module. HEDT/server platforms might use `PciRootBridge` instead.

https://github.com/tianocore/edk2/blob/a074649c6096d6dd36d03db5a55316d129e776b5/MdeModulePkg/Core/Dxe/DxeMain/DxeMain.c#L95 the source of the DXE Services table shows the header is `0x18` long so the first function ```AddMemorySpace``` will be located at `0x18` and the others at 8 byte offsets. You can also see in the image that `SetMemorySpaceAttributes` at offset `0x40` gets called later.

`uRam00000000e00000a8` corresponds to the `TOUUD` register on Intel which you can confirm reading their datasheets.

All patches were created using Ghidra with efiSeek plugin.
</details>