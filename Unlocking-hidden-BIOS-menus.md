An alternative method to <a href="https://github.com/xCuri0/ReBarUEFI/wiki/Enabling-hidden-4G-decoding">Enabling hidden 4G decoding</a> is by using AMIBCP (Aptio IV, typically from before ~2016) or <a href="https://boringboredom.github.io/UEFI-Editor/">UEFI-Editor</a> (Aptio V, AMIBCP will give error on these) to enable access to the hidden menu. This method <b>is not recommended</b> as it requires modifications to the BIOS file and can result in boot failure if done incorrectly. This method also won't work on any non-Aptio BIOS such as prebuilts.
<h2>AMIBCP</h2>

* Locate the hidden menu with 4G Decoding.

![image](https://github.com/xCuri0/ReBarUEFI/assets/29529557/db6c2599-286c-4b2d-808d-37391a2c4b5e)

 * Change Access to **USER**.

![image](https://github.com/xCuri0/ReBarUEFI/assets/29529557/fdc7d389-1123-41dc-b172-82a98c4ae9c7)

* File -> Save to save the modified BIOS.

<h2>UEFI-Editor</h2>
TODO, usually these will already have the 4G decoding option exposed.

<br/>
<br/>

See <a href="https://winraid.level1techs.com/t/tool-uefi-editor/91500">[TOOL] UEFI Editor</a> for more information.