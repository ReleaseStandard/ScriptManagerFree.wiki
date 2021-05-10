# State of the art : why another scriptmanager ?
## SL4A
[SL4A](https://android.googlesource.com/platform/external/sl4a/) is the root idea of this project.<br />  
However it is not currently available on production devices (you have to compile it from AOSP and install as system app).<br />  

## Termux
[termux API](https://github.com/termux/termux-api/) open some capabilities on the device by using application manager command line.<br />  
However this currently does not allow fine control over android properties and there no gui to manage and schedule scripts.<br />  

# Project presentation
Scriptmanager is a frontend to launch [mksh](https://linux.die.net/man/1/mksh) scripts.<br />  
You can schedule, repeat scripts as you wish.<br />  
It integrates an API extension, which aim to give access to all the android API.<br />  

# Usages
 - Admins   send commands from phone
 - Hobbyist explore and build tools more quickly
 - Testers  test quickly device capabilities


# Quick start
To turn on bluetooth
```bash
bluetooth activate true
```

To get the name of the local bluetooth adaptater
```bash
bluetooth getName
```

Ready ? go to API !
