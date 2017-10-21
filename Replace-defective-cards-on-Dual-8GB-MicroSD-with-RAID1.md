# Replace defective cards on Dual 8GB MicroSD with RAID1
<br>
Should you like to replace a defective device "HP Dual 8GB microSD", saving your OS setup instead of perform a fresh new setup, first of all, you must check the system ROM version:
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
Once all new devices are set, I suggest you to open a ssh connection to esxi os in order to check volumes and partition table.
<br>
<br>
First of all, you should identify the device names as known by the operating system. There are different ways to do this on linux-based os, but esxi has some limitations compared to the usual linux set of commands.
<br>
<br>
For instance, common base linux commands such as "mount" or "blkid" are not available on esxi because of architectural differences; also the "/proc" filesystem has a special structure. Even if most of OS informations are available, the way to gain thems could not be standard compared to std linux OS.
<br>
<br>
A simple way to discover the device name where the esxi OS is installed, would be to use "vmkfstools -P /bootbank" command:

![](https://andreoidb64.github.io/img/vmware0007.png)
<br>
<br>This will return the device partition name among other informations.
<br>Now you're able to retrieve the name of device and partitions, simply listing the "/dev/disks" filesystem:

![](https://andreoidb64.github.io/img/vmware0008.png)
<br>
<br>The command "**partedUtil**" is commonly used to manage the esxi GPT partitions table. (see also: 
[Using the partedUtil command line utility on ESXi and ESX](https://kb.vmware.com/kb/1036609) )
The partedUtil command line only is supported for disk partitioning from ESXi 5.x.
<br> NOTE: The command line utility "fdisk" does not work with LUNs formatted with VMFS5. The command is still available but you can safely use for OS disk only with "-l" option (list disk partitions).

![](https://andreoidb64.github.io/img/vmware0008a.png)
<br>
<br>
<br>Run "**partedUtil**" without parameters to retrieve the lists of available arguments:

![](https://andreoidb64.github.io/img/vmware0009.png)
<br>
<br>Run the command "partedUtil getptbl _DeviceName_" to identify the MSDOS volumes:

![](https://andreoidb64.github.io/img/vmware0010.png)
<br>
<br>The highlighted GUIDS in above pictures (called "Basic Data" in human readable language) contains MSDOS partitions.
<br>To get the full list of GUIDS vs "Partition Type" description, just run "partedUtil showGuids":

![](https://andreoidb64.github.io/img/vmware0011.png)
<br>
<br>
(Should you see errors in partition table geometry, use the "fix" or "fixGpt" option):

<code>
# partedUtil fixGpt /dev/disks/mpx.vmhba32:C0:T0:L0
</code>

<br>Finally, check the MSDOS volume(s) using the command "dosfsck". Here is the list of available option:

![](https://andreoidb64.github.io/img/vmware0012.png)
<br>
<br>
Here is an example of "dosfsck" session:

![](https://andreoidb64.github.io/img/vmware0013.png)

