Some motherboards do support 4G decoding even though it's not visible in the BIOS setup. Here you can find out how to enable the hidden option using [UEFITool](https://github.com/LongSoft/UEFITool/releases/), [IRFExtractor-RS](https://github.com/LongSoft/IFRExtractor-RS/releases/) and [grub-mod-setup_var](https://github.com/datasone/grub-mod-setup_var/releases/). This guide has been updated and now works for linux. You can also use this guide to enable other hidden BIOS settings, just search for the setting you're looking for instead.

**Before enabling 4G decoding make sure that CSM is off otherwise you might face issues such as black screen or unable to enter BIOS. When CSM is off boot logo will be at full monitor resolution with no stretching/blurring.**

1. Download [UEFITool](https://github.com/LongSoft/UEFITool/releases/) (NE version is fine), [IRFExtractor-RS](https://github.com/LongSoft/IFRExtractor-RS/releases/) and [grub-mod-setup_var](https://github.com/datasone/grub-mod-setup_var/releases/).

2. Extract [IRFExtractor-RS](https://github.com/LongSoft/IFRExtractor-RS/releases/) and leave the folder for now, we will come back to it later.

3. Open your BIOS in [UEFITool](https://github.com/LongSoft/UEFITool/releases/) and search for `4G Decod` (**NOT Decode**) with Unicode enabled. If it doesn't find anything, try searching for `Above 4G` or `MMIO`. It can also be called `64-Bit Resource Allocation` or similar. Some platforms require you enable **Above 4GB MMIO assignment** too.
<img src="https://github.com/MrAnonymous7122/ReBarUEFI/assets/161169713/7294e7d6-3a36-4587-b45f-3b8fe49e7ad6" height="400">

4. Extract body of the section that search finds. Save this .bin to our [IRFExtractor-RS](https://github.com/LongSoft/IFRExtractor-RS/releases/) folder.
<img src="https://github.com/MrAnonymous7122/ReBarUEFI/assets/161169713/7cd88116-7b65-4d22-903e-b647bf32e049" height="400">

5. Open terminal and locate the [IRFExtractor-RS](https://github.com/LongSoft/IFRExtractor-RS/releases/) folder. Now run [IRFExtractor-RS](https://github.com/LongSoft/IFRExtractor-RS/releases/) provided with our `4GDecodBody.bin` that we extracted earlier. This should produce a .txt file.
<img src="https://github.com/MrAnonymous7122/ReBarUEFI/assets/161169713/b84ed932-fd10-4db2-9266-41019c6ba793" height="400">

6. Open the .txt and search `4G Decod` or `Above 4G` in it. The value after `VarStoreInfo (VarOffset/VarName):` on the 4G Decoding entry is the offset which stores the setting. You may find multiple entries with the same VarOffset.
<img src="https://github.com/MrAnonymous7122/ReBarUEFI/assets/161169713/42a4eb68-965d-4995-a2d9-9efec1244501">

**If the file says the `VarStore` name is `PCI_COMMON` check the other matches in UEFITool, the `PCI_COMMON` VarStore usually doesn't usually enable 4G decoding even though it contains the setting.**

In my case, my `VarOffset` is `0x79B`.

7. Copy **modGRUBShell.efi** from [grub-mod-setup_var](https://github.com/datasone/grub-mod-setup_var/releases/) to `EFI/Boot/bootx64.efi` on a USB drive that's bootable (such as one with a Linux or Windows installer on it). Make sure that **Secure Boot is disabled** and then boot the drive. If you don't have a bootable drive, use the [Windows 11 Media Creation Tool](https://www.microsoft.com/en-us/software-download/windows11/) to create a bootable drive and then replace `EFI/Boot/bootx64.efi` with [modGRUBShell.efi](https://github.com/datasone/grub-mod-setup_var/releases/) as needed. Note that you can re-enable Secure Boot once finished doing this guide if you need it.

8. Run `setup_var (offset)` replacing `(offset)` with what you got in step 6. If it already shows `0x1` despite being not enabled, that's not an issue as you can easily solve it by doing `setup_var (offset) 0x0`, rebooting, doing `setup_var (offset) 0x1` and again rebooting. If the variable is `0x0` you can simply enable it doing `setup_var (offset) 0x1` and rebooting. **If you get an error about GUID mismatch it is safe to ignore.** If the above doesn't work you can retry using `setup_var_3` instead of `setup_var`.

4G decoding should work now. Re-enable Secure Boot if you need it.

**If your BIOS doesn't have the 4G decoding option (common on Haswell) you can try asking motherboard vendor support for a BIOS with it, they will sometimes send one.**

This page was updated on 23/03/24 by [MrAnonymous7122](https://github.com/MrAnonymous7122)