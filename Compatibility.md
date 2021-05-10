# Scripts

Scripts that you write in script manager run on the native mir shell binary of android.<br />  
Available commands can be found [here](https://android.googlesource.com/platform/system/core/+/master/shell_and_utilities/README.md) and builtins [here](https://linux.die.net/man/1/mksh).<br />  
```bash
BSD: dd du grep
toolbox: df getevent iftop ioctl ionice log ls lsof mount nandread newfs_msdos ps prlimit renice sendevent start stop top uptime watchprops
toybox (0.5.2-ish): acpi basename blockdev bzcat cal cat chcon chgrp chmod chown chroot cksum clear comm cmp cp cpio cut date dirname dmesg dos2unix echo env expand expr fallocate false find free getenforce getprop groups head hostname h>
```

# API

Script manager API is an interpretation layer that uses IPC (filesystem, signals) to grant access to android API.<br />  
It is roughly a mapping 1:1 of android properties.<br />  
Each property is compatible with every device.<br />  
In case the feature is not available on your device, you will receive a warning.<br />  
<br />  
<br />  
If you use only properties above, scripts that you write are compatible android 6+.<br />  

