mksh noroot receive sms android 6+ gui

## Description
Scriptmanager is a frontend to launch [mksh](https://linux.die.net/man/1/mksh) scripts, it also can be used to schedule, repeat scripts at a given time. It will start in background, just like a cronjob. Tools avaliable to build your scripts are avaliable [here](https://android.googlesource.com/platform/system/core/+/master/shell_and_utilities/README.md) plus scriptmanager API. We offer an mksh API as a collection of handlers that may be implemented (see below documentation and examples).

## Project presentation
### Why another script manager ?
Because there is a need to open capabilities of android system under command line.<br />  
In various cases it can be useful (eg: sysadmin tasks launched from phone).<br />  
Some project already exists [SL4A](https://android.googlesource.com/platform/external/sl4a/) but to build it we need download all android tree and build it. Better but quite outdated [best i've found](https://github.com/kuri65536/sl4a) (at least buggy on my android 10). Also they don't have a nice gui to schedule and launch. We try to solve theses concerns by a simple application, also difference with sl4a is that scripts that you write run as real processes on the target phone/computer 1 job : 1 unix process.

### Usages
Sysadmin will find it trivial in a first way but combinated with others toolboxes, we believe that it will fit this use case.

## Scripting layer API
### Quick start
```bash
# this is a mksh script
msg_count=0;

function smsReceived() {
   from="$1";
   body="$2";
   ((msg_count=msg_count+1));
   echo "Message \"$body\" received from $from";
}

echo "Script execution";
echo "DONE";

```
Output
```
Script execution
DONE
Message "hi there" received from +33600000000
Message "yeah that's great" received from +33600000000
```
Here are some [examples](https://github.com/ReleaseStandard/ScriptManagerSamples).<br />  
If you need more information, check complete [API](API).
