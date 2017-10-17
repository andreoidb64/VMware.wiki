# Manage RAID1 on Dual 8GB MicroSD
<br>
Should you replace a defective device "HP Dual 8GB microSD", saving your OS setup instead of perform a fresh new setup, first of all, you must check the system ROM version:
<br>

![](https://andreoidb64.github.io/img/vmware0005.png)
<br>
You should have the version <b>v2.20</b> or later.
<br>
<br>
Mark your SD old cards (1 and 2) using a pencil before to proceed, in order to remember the original slot position.
<br>
<br>
(Optional) Make a backup of the old SD cards using a linux box - scrubble your toolbox for a USB portable distro like TinyCore, Knoppix, Slax, Puppy ... - then use the "dd" command e.g.:
<br>

<code># dd if=/dev/sdX |gzip > BackupSD1.dd.gz</code>

<br>Replace one SD of the _NEW Dual 8GB MicroSD_ with the old SD card e.g.:

<code>

          NewUSB = NewSD1 + OldSD2
                      A        A
    This_is_empty-----|        |----This_contains_your_esxi_OS
</code>

<br>Here is the HPE operation sequence to configure the RAID1 ( from [HPE Dual 8GB MicroSD - User Guide](https://support.hpe.com/hpsc/doc/public/display?docId=c04630357) )


1. Power on the server.
1. Press the F9 key to enter System Configuration.
1. Select System Health, and then press Enter.
1. Select View System Heath, and then press Enter.
1. Select System BIOS, and then press Enter.
1. Highlight Configuration required and then press Enter. The HPE Dual MicroSD configuration menu appears.
1. Select the Primary SD Card Selection menu, and then select SD1 Primary or SD2 Primary based on which slot contains the primary card from the old device.
1. Press F10 to save changes and exit the configuration menu.
1. Reboot the server.
1. Upon reboot, the device will be reconfigured and your original boot option will appear.

<br>Wait until the sync is completed and the drive status changes from "degraded" to "OK":

![](https://andreoidb64.github.io/img/vmware0006.png)
<br>

<br>Then shutdown the server and replace the old SD with the new one:

<code>

                      NewUSB = NewSD1 + NewSD2
                                   A        A
    This_contains_your_esxi_OS-----|        |----This_is_empty
</code>

<br>
<br>Repeat the steps 1 to 10 as above.
<br>
<br>
Once all new devices are set, open a ssh connection to the system and check partition table and volumes using "partedUtil" and "dosfsck" commands.

Other useful commands:
<br>$ esxcfg-mpath –l
<br>$ ls -al /dev/disks/



 





