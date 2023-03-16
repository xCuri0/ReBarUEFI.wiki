Typically you should be able to flash the modified BIOS file as usual. However some motherboards do have workarounds that are needed

See [[Guide] How to flash a modded AMI UEFI BIOS](https://winraid.level1techs.com/t/guide-how-to-flash-a-modded-ami-uefi-bios/30627) on win-raid forum for more information on flashing modified BIOS

## Can't flash modified BIOS on Ryzen system
Downgrade BIOS to a version with AGESA before 1.2.0.0. You can then flash a modified BIOS of latest version without any issues. Thanks [@Koekieezz](https://github.com/Koekieezz) for figuring this out.

# After flashing modified BIOS
1. Enable 4G decoding and disable CSM. If you cannot find the option see [Enabling hidden 4G decoding](https://github.com/xCuri0/ReBarUEFI/wiki/Enabling-hidden-4G-decoding).

If there are any issues after doing this see [Common Issues (and fixes)](https://github.com/xCuri0/ReBarUEFI/wiki/Common-issues-(and-fixes))

2. Run **ReBarState** which can be found in [Releases](https://github.com/xCuri0/ReBarUEFI/releases) and set the Resizable BAR size.

In most cases you should be able to use ```32``` (unlimited) without issues but you might need to use a smaller BAR size if ```32``` doesn't work. The maximum allowed BAR size is equal to 2^n so 13 = 8GB, 14 = 16GB, etc.
![image](https://user-images.githubusercontent.com/29529557/225567826-0a140036-62da-4bdc-8cc7-007948f0a252.png)


3. After rebooting you should get a message saying ```Your hardware settings have changed``` if you're using Windows. You will need to reboot again like it says for Resizable BAR to activate.

4. Resizable BAR should now be working. You can verify by checking your GPU control panel and GPU-Z. Older AMD GPUs need a registry edit to enable Resizable BAR which you can follow [How do I enable Resizable BAR on an unsupported AMD GPUs ?](https://github.com/xCuri0/ReBarUEFI/wiki/Common-issues-(and-fixes)#how-do-i-enable-resizable-bar-on-unsupported-amd-gpus-)
![image](https://user-images.githubusercontent.com/29529557/225568640-c0d5f411-e9be-495b-afe2-b66d20086b5c.png)

See [Common Issues (and fixes)](https://github.com/xCuri0/ReBarUEFI/wiki/Common-issues-(and-fixes)) if it still doesn't work. If your system won't boot after enabling Resizable BAR you can clear CMOS to disable it and then try a smaller size such as 14 (16GB) or 13 (8GB).

Since a lot of users of this module are using Intel Arc GPUs I've also added that you can [fix the high idle consumption](https://www.intel.com/content/www/us/en/support/articles/000092564/graphics.html) by using the same method as [Enabling hidden 4G decoding](https://github.com/xCuri0/ReBarUEFI/wiki/Enabling-hidden-4G-decoding) to set the ASPM settings to what Intel recommends if your BIOS doesn't show those options.