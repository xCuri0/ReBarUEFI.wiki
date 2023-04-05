Welcome to the ReBarUEFI wiki, here you will find guides for adding the module along with the various modifications required on some motherboards for full functionality.

You can find the firmware modification guide starting with [Adding FFS module](https://github.com/xCuri0/ReBarUEFI/wiki/Adding-FFS-module).

If you're having any problems after successfully doing all the required modifications see [Common issues (and fixes)](https://github.com/xCuri0/ReBarUEFI/wiki/Common-issues-(and-fixes)) before opening an issue.
<details>
<summary>

## List of tested motherboards (copied from [#11](https://github.com/xCuri0/ReBarUEFI/issues/11))
</summary>

| User  | Motherboard | GPU | BAR size tested | UEFIPatch req (Y/N) | Notes |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| @xCuri0 | Gigabyte B75M-D3H | RX 580 8GB | 8GB | Y | Requires [DSDT modification](https://github.com/xCuri0/ReBarUEFI/wiki/DSDT-Patching#sandyivy-bridge-dsdt-patch)
| @romulus2k4  | ASUS P8Z77-V PRO | RX 570 4GB | 2GB | Y | 4GB BAR works too just not in Windows due to AMD driver bug with 4GB Polaris
| [prazola (win-raid)](https://winraid.level1techs.com/u/prazola)  | ASRock Z97 Extreme9 | RX 6900 XT | 16GB | Y | Requires [DSDT modification to add QWordMemory](https://github.com/xCuri0/ReBarUEFI/wiki/DSDT-Patching#dsdt-broken-4g-decoding-fix-haswell-and-up)
| [Miyconst](https://www.youtube.com/@Miyconst) | Huananzhi X99-QD4 | RTX 3060 | 16GB | N |
| @sidex15 | Jingsha X79M-S 1.0 | RX 570 8GB | 8GB | N |
| @dabm-git | Huananzhi X99-TF | Vega 64 | 8GB | N |
| @Tokobotenkai  | ASUS Z97-Pro | Arc A770 | 16GB | Y |
| @cursemex | ASUS MAXIMUS VII HERO (Z97) | RX 6700 XT | 16GB | Y | 16GB BAR doesn't work with 32GB RAM |
| @val3nt33n  | ASUS Z97i-Plus | Arc A750 | 8GB | Y | 
| @Mak3rde  | ASUS X99-A II | RX 6950 XT | 16GB | Y | 
| @LatiosAeon  | ASUS Z170-WS | Arc A770 | 16GB | Y |
| @LatiosAeon  | ASUS Z170 Sabertooth MARK 1 | Arc A770 | 16GB | Y |
| @kodekq | ASUS Z170-A | RX 5700 XT | 8GB | Y |
| @gyhmz  | Gigabyte MZ32-AR0 | Arc A380 | 8GB | N |
| @CiprianFlorin-Ifrim | Supermicro H11DSi-NT | RTX 4090 | 32GB | N |
| [MD2 (win-raid)](https://winraid.level1techs.com/u/md2/) | Gigabyte B75M-D3H | RX 580 8GB | 8GB | Y | Requires [DSDT modification](https://github.com/xCuri0/ReBarUEFI/wiki/DSDT-Patching#sandyivy-bridge-dsdt-patch). Works with 2500k which is PCIe Gen2
| @kkkyloo | Machinist X99-MR9A PRO V2 | RX 6600 | 8GB | N |
| @SEt-t   | ASUS Z170-P D3 | RTX 3090 | 32GB | Y |
| @allesrebel | ASUS X99-DELUXE II | Arc A770 | 16GB | Y |
| @Intelevande  | MSI Z97 Gaming 5 | RTX 3060 Ti | 8GB | N |
| @DanisMiryasov  | ASUS STRIX X99 GAMING | RTX 3050 | 8GB | Y |
| @terminatorul  | Gigabyte X470 AORUS GAMING 5 WiFi | Arc A770 | 16GB | N | BIOS officially supports ReBar on Zen 3 but not Zen 2 which needs this module
| @Divin1ty666  | ASUS Z97-DELUXE | RX 6700 XT | 16GB | Y |
| @Phil-Libra | ASUS Z170-DELUXE | Arc A380 | 8GB | Y |
| @markmark2009 | ASUS X99-DELUXE | RTX 3080 Ti | 16GB | Y |
| @dsanke | ASUS Z170-DELUXE | RTX 3080 | 16GB | Y |
| @knasiotis | ASUS X99-DELUXE | RTX 3060 Ti | 16GB | Y
| @RafaelDiasCampos | ASRock X99 Extreme4 | RTX 3070 Ti | 8GB | N |
| @triple-octopus | MSI Z270 GAMING M5 | RTX 3080 Ti | 16GB | Y |
| [Adiel235 (win-raid)](https://winraid.level1techs.com/u/adiel235) | Gigabyte B365M Aorus Elite | RTX 3060 Ti | 8GB | N | Have to connect iGPU to HDMI or won't boot
| [68k-dude (win-raid)](https://winraid.level1techs.com/u/68k-dude) | ASUS MAXIMUS VIII GENE (Z170) | Arc A770 | 16GB | Y
| @dsanke  | ASUS Z170-A | RX 5600 XT | 8GB | Y | Sleep doesn't work because of 5600 XT override. Works with other GPUs
| @originalm19 | ASUS P8H61-M LX2 R2.0 | RX 6600M | 8GB | Y 
| @Koekieezz | Gigabyte H77-DS3H | RX 590 GME | 8GB | Y | Requires [DSDT modification](https://github.com/xCuri0/ReBarUEFI/wiki/DSDT-Patching#sandyivy-bridge-dsdt-patch). RTX 3060 Ti also works
| @dsanke | MSI B150M PRO-VDH | RTX 3080 | 16GB | N 
| @necr0n | ASUS Z170-P | RTX 3090 | 32GB | Y
| @dsanke | ASUS H110M-K | RTX 3080 | 16GB | Y
| @JonasGMorsch | Huananzhi X99-F8 | RTX 3060 Ti | 16GB | N | RX 580 2048SP also works
| @terryjx | ASUS X99M-WS | RTX A6000 | 64GB | Y
| @aschor | ASRock X99 Taichi | RTX 3090 | 32GB | Y | Have to disable **Above 4G Decoding Patch** in setup
| @GhoSt-1992 | Asus Maximus VIII Hero (Z170) | RX 480 | 8GB | Y
| @Nutst3r | ASUS X99-A | RX 6600 | 8GB | Y
| @VictorS333 | Huananzhi X79 "Green" | RX 580 | 8GB | N
| @FusionDragon | Gigabyte Aorus B550M Pro-P (rev 1.0) | RX 5600 XT | 8GB | N | Efiflash only works on BIOS F13 and lower
| @robert789011 | MSI Z97 Gaming 3 | RX 6800 | 16GB | N
| @SiliconExarch | ASUS X99-S | RTX 3070 | 8GB | Y
| @therealRandomGenericDude | Supermicro X9DRI-LN4F | Arc A380 | 8GB | N | Had to use MMTool to insert the module
| @Feyd1364 | Asus Maximus VIII Hero (Z170) | RTX 4070 Ti | 16GB | Y
| @dsanke | MSI C236M WORKSTATION | Xe DG1 | 4GB | N | Rebar On is required to boot with this GPU
| @kpwsyang | ASUS H170M-PLUS | RX 480 | 8GB | Y |
| @brafLake | ASUS EX-B150M-V3 | RX 6600M | 8GB | Y |
| @LordAdo96 | Gigabyte B450 Aorus M | RX 580 | 8GB | N | Officially supports rebar only with Zen3 CPU
| @Aushyro | ASUS Z170-E | RX 590 | 8GB | Y |
| @limyz | ASRock H77 Pro4-M | RTX 3080 | 16GB | Y |  Requires [DSDT modification](https://github.com/xCuri0/ReBarUEFI/wiki/DSDT-Patching#sandyivy-bridge-dsdt-patch)
| @Rubio85 | Gigabyte AX370M-DS3H | RX 6700 XT | 16GB | N | Have to use [Flashrom DOS](https://winraid.level1techs.com/t/tool-flashrom-v1-2-dos-amd/36544) to flash
| @Briggzy125 | MSI Z170-A PRO | RX 6650 XT | 8GB | Y | Had to use MMTool
| @newborn2010 | ASRockRack WC621D8A-2T | RTX A4000 | 32GB | N
| @rekh127 | ASUS Maximus IX Hero (Z270) | RX 5700 XT | 8GB | Y | Arc A750 also works
| @pnrxtx | ASRock Z170 Extreme4 | RX 6800 XT | 16GB | 
| @sears-s | ASUS Z170-AR | Arc A380 | 8GB | Y |
| @MissBendy | MSI B150M Bazooka Plus | RX 6600 XT | 8GB | Y |
| @matrixchanger | Asus Maximus V Gene (Z77) | RX 580 | 8GB | Y |
| @dormancygrace | ASUS Z270-A | RX 570 | 2GB | Y |
| @BatoMat | Gigabyte B450 AORUS ELITE | RX 590 | 8GB | N |
| [mhi (win-raid)](https://winraid.level1techs.com/u/mhi) | ASRock Z97 Anniversary | RX Vega | 8GB | Y | Requires [DSDT modification to add QWordMemory](https://github.com/xCuri0/ReBarUEFI/wiki/DSDT-Patching#dsdt-broken-4g-decoding-fix-haswell-and-up)
| [Bilbo571 (win-raid)](https://winraid.level1techs.com/u/Bilbo571) | ASRock Fatal1ty Z97 Killer | Arc A750 | 8GB | Y | Requires [DSDT modification to add QWordMemory](https://github.com/xCuri0/ReBarUEFI/wiki/DSDT-Patching#dsdt-broken-4g-decoding-fix-haswell-and-up)
| @Vlad00n | ASRock Z170 Extreme 4 | RX 580 | 8GB | N
| @Schlappenschleuder | ASUS SABERTOOTH Z97 MARK S | RX 5700 XT | 8GB | Y
| @denisdemaisbr | Machinist X99 MR9A Pro | RX 5500 XT | 8GB | N
| [jo1902 (win-raid)](https://winraid.level1techs.com/u/jo1902) | MSI H97M-G43 | RX 6700 XT | 16GB | N
| @Kurtisdede | ASUS Z97-K | RX 6700 | 16GB | Y
| @Gabus1983 | MSI Z270-A PRO | RTX 3080 | 16GB | Y
| @MissBendy | ASRock Z270M Extreme4 | RX 6600 XT | 8GB | Y
| @CoderArceus | Gigabyte A320M-S2H | RX Vega 11 (iGPU) | 1GB | N
| [Windius (win-raid)](https://winraid.level1techs.com/u/Windius) | Dell Precision Tower 7810 | Arc A770 | 16GB | N
| @Sir-Stroman | Asus Z170-A | Arc A750 | 8GB | Y
| [Scruffy (win-raid)](https://winraid.level1techs.com/u/Scruffy) | Dell R730 | Arc A770 | 16GB | N
| @rys995 | Gigabyte B450M Gaming | RX 6700 XT | 16GB | N | Downgrade BIOS to F52 (AGESA 1.0.0.6) to be able to flash modded latest BIOS (F64a used here)
| @NedDarb | MSI Z170A Gaming M5 | Arc A770 | 16GB | Y
| @kaelso | Jingsha X99 D8 | Arc A770 | 16GB | N
| @zangliu2077 | Gigabyte Z170-HD3 | RX 5700 XT | 8GB | Y | Need to downgrade my BIOS to F22C first (using Qflash) , then update the BIOS using modded BIOS with ReBAR inside (in this case I'm using modded F22C ). but “Invalid BIOS image” appears when flashing，Use the Efiflash_v0.87_DOS_Mod tool, get into FreeDOS, in the command prompt type in “efiflash NAMEOFBIOS.rom”，then it worked
| @katapaltes | Gigabyte Z68MA-D2H-B3 | RX 470 8GB | 8GB | Y | Requires [DSDT modification](https://github.com/xCuri0/ReBarUEFI/wiki/DSDT-Patching#sandyivy-bridge-dsdt-patch). Using U1C beta UEFI
| @cdecaro3 | Gigabyte GA-Z270P-D3 | Arc A770 8GB | 8GB | Y | Needed to use modified Efiflash running from FreeDOS to flash modified BIOS due to Qflash "Invalid bios image" error.
| @janiss561 | ASUS Z97-P | RX 6600 | 8GB | Y 
| @RRM5 | Gigabyte AB350 Gaming | RX 6600 | N
| @u238 | ASUS Z170-A | Arc A750 | 8GB | Y
| @ravetank | ASUS ROG RAMPAGE V EDITION 10 | RTX 3090 | 32GB | Y
| @Fenivan | ASUS PRIME A320M-K | RX 6600 | 8GB | N
| @driehoek91 | ASRock H77 Pro4/MVP | RX 6800 | 16GB | Y | Requires [DSDT modification](https://github.com/xCuri0/ReBarUEFI/wiki/DSDT-Patching#sandyivy-bridge-dsdt-patch). RX 580 8GB also works and OpenCore boots too
| @400Ferrets | Dell Precision T3610 | RTX 3060 | 8GB | N
</details>