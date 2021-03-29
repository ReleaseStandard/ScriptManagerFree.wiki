# Limitations from plateform

## Script scheduling precision
Script scheduling is exact except for immediate schedulding ( alias start job ). Can be deferred by several seconds.

## Application killing
There seem to be no way to keep scripts running when application is killed see. <br />  
So when the app is killed each script running is restarted.<br />  
Each schedulded job that have been triggered is restarted.<br />  
Other schedulded jobs are left untouched (killing persistence is managed by AlarmManager).<br />  
After application been killed the restart time depends on [WorkManager](https://developer.android.com/topic/libraries/architecture/workmanager) to start (with some OEM specific feature it can take several minutes).<br />  
