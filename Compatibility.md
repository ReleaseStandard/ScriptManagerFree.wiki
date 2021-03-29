# Compatiblity
## Application
Inside, we use tools below:
<table>
<th><td>name</td><td>android version</td></th>
<tr><td></td><td>mksh</td><td>Android 4.0 (IceCreamSandwich)</td></tr>
<tr><td></td><td>cat</td><td>Android 2.3 (Gingerbread)</td></tr>
<tr><td></td><td>printf</td><td>Android 6.0 (Marshmallow)</td></tr>
<tr><td></td><td>kill</td><td>Android 2.3 (Gingerbread)</td></tr>
</table>
So you application require android 6+ to be compatible. 

## Scripts
What about compatibility of scripts in the application ? <br />  
Depends of what tools you're using. Since we need Android 6+ avaliable tools for scripts are:
```bash
BSD: dd du grep
toolbox: df getevent iftop ioctl ionice log ls lsof mount nandread newfs_msdos ps prlimit renice sendevent start stop top uptime watchprops
toybox (0.5.2-ish): acpi basename blockdev bzcat cal cat chcon chgrp chmod chown chroot cksum clear comm cmp cp cpio cut date dirname dmesg dos2unix echo env expand expr fallocate false find free getenforce getprop groups head hostname hwclock id ifconfig inotifyd insmod kill load_policy ln logname losetup lsmod lsusb md5sum mkdir mknod mkswap mktemp modinfo more mountpoint mv netstat nice nl nohup od paste patch pgrep pidof pkill pmap printenv printf pwd readlink realpath restorecon rm rmdir rmmod route runcon sed seq setenforce setprop setsid sha1sum sleep sort split stat strings swapoff swapon sync sysctl tac tail tar taskset tee time timeout touch tr true truncate umount uname uniq unix2dos usleep vmstat wc which whoami xargs yes
```
plus [mksh builtins](https://linux.die.net/man/1/mksh)<br />  
plus [scriptmanager handlers](API)<br />  
Maybe more feature if you are in a more recent version of android check [here](https://android.googlesource.com/platform/system/core/+/master/shell_and_utilities/README.md).<br />  
Other utilities with [termux](https://github.com/termux).<br />  

## Sh API
What about compatibility of function in the sh API ?<br />  
They follow the same compatility rules as regular android application<br />  
For example: to receive sms we use android.provider.Telephony.SMS_RECEIVED added in API 19 (Android 4.4+)<br />  
So scripts that you write will be compatible Android 4.4+ for sms reception.<br />  
