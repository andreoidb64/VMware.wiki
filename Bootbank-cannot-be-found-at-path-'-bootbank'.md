# Bootbank cannot be found at path '/bootbank'
<br>
Have you ever seen this error host alarm on your vSphere client console?
<br>
<br>


![](https://andreoidb64.github.io/img/vmware0000.png)
<br>
<br>
Yeah, you have an issue, but the host is still working, so ... first of all ... NO PANIC!
<br>
<br>
The message says that the OS (esxi) boot storage is not responding. This means that your configuration changes will not be commit to the host and they will not be available on next boot.
<br>
In other terms, if you simply don't change anything on the vSphere configuration, you will not have further issue on next reboot.
<br>
<br>
Now, you should <u>move the active VMs</u> to other working host(s) before to analyze/repair the trouble.
<br>
<br>
Once you moved the guests to other hosts, open a ssh connection to the host to check OS in order to read debug logs and informations.
<br>
For instance, using "dmesg" you will see that the trouble is related to USB device:
<br>

![](https://andreoidb64.github.io/img/vmware0001.png)
<br>
<br>
Again, you can retrieve useful informations from "Active Health System Logs" on the iLO server console.
<br>In my case I found a trouble related to "HP Dual 8GB MicroSD EM USB Kit" (P/N=741281-001):
<br>

![](https://andreoidb64.github.io/img/vmware0003.png)
<br>
<br>
I've open a support case to the vendor (HPE) but, after a long queue of email, phone call, and tons of firmware and software upgrades that didn't solve the issue, I give up to find a resolution of the problem.



 
