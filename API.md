
# API reference
To receive an event in your script, you have to implement corresponding handler.<br />  
<br />  
To execute an action you have to use below defined mksh functions.<br />  
<br />  
Functionnalities are grouped by topic.<br />  
Android API compatibility [level](https://en.wikipedia.org/wiki/Android_version_history), Underlying object are described.<br />  
Functionnalities are described like this:<br />  
```bash
usage
```
```
expected output
```


 
## Bluetooth  
### activate
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#enable())  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#disable())  
Android API level : 5+  
```bash
bluetooth activate false;
sleep 1;
bluetooth activate true;
sleep 5;
```
### setName
           
```bash
bluetooth setName "myadaptater"
```
```bash
```
### getAddress
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#getAddress())  
API 23 will return 02:00:00:00:00:00  
Android API level : 5-22  
```bash
bluetooth getAddress;
```
```bash
02:00:00:00:00:00
```
### getLeMaximumAdvertisingDataLength
               
```bash
bluetooth getLeMaximumAdvertisingDataLength
```
```bash
0 => LE unsupported
5
```
### getName
               
```bash
bluetooth getName
```
```bash
```
### getProfileConnectionState
               
```bash
bluetooth getProfileConnectionState HEADSET;
bluetooth getProfileConnectionState A2DP;
```
```bash
STATE_DISCONNECTED
STATE_DISCONNECTING
STATE_CONNECTED
STATE_CONNECTING
```
### getScanMode
               
```bash
bluetooth getScanMode
```
```bash
SCAN_MODE_NONE
SCAN_MODE_CONNECTABLE
SCAN_MODE_CONNECTABLE_DISCOVERABLE
```
### getState
               
```bash
bluetooth getState;
```
```bash
STATE_OFF
STATE_TURNING_ON
STATE_ON
STATE_TURNING_OFF
```
### isDiscovering
               
```bash
bluetooth isDiscovering;
```
```bash
true
false
```
### isEnabled
               
```bash
bluetooth isEnabled
```
```bash
true
false
```
### isLe2MPhySupported
               
```bash
bluetooth isLe2MPhySupported
```
```bash
true
false
```
### isLeCodedPhySupported
               
```bash
bluetooth isLeCodedPhySupported;
```
```bash
true
false
```
### isLeExtendedAdvertisingSupported
               
```bash
bluetooth isLeExtendedAdvertisingSupported;
```
```bash
```
### isLePeriodicAdvertisingSupported
               
```bash
bluetooth isLePeriodicAdvertisingSupported;
```
```bash
```
### isMultipleAdvertisementSupported
               
```bash
bluetooth isMultipleAdvertisementSupported
```
```bash
true
false
```
### isOffloadedFilteringSupported
               
```bash
bluetooth isOffloadedFilteringSupported
```
```bash
true
false
```
### isOffloadedScanBatchingSupported
               
```bash
bluetooth isOffloadedScanBatchingSupported
```
```bash
true
false
```
### checkAddress
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#checkBluetoothAddress(java.lang.String))  
```bash
bluetooth checkAddress "11:22:33:44:55:66";
bluetooth checkAddress "azeknaze";
```
```bash
true
false
```
  
## Notification  
### show
Icon could be "alert", "play", "pause", "delete", "power", "lock"  
Android API level : 14  
Implementation [here](https://developer.android.com/reference/androidx/core/app/NotificationManagerCompat)  
```bash
notification show "Test" "something play" "play";
notification show "Test" "pause notification" "pause";
notification show "Test" "delete notification" "delete";
notification show "Test" "power notification" "power";
notification show "Test" "lock notification" "lock";
notification show "Test" "alert notification" "alert";
```
  
## Wifi  
### wifiGetConfiguredNetworksReceived
           
```bash
function wifiGetConfiguredNetworksReceived() {
ssid="$1";
bssid="$2";
hidden="$3";
echo "Hotspot: ${ssid}(${bssid})/hidden=${hidden}";
}
wifi getConfiguredNetworks;
```
```bash
Hotspot: . .. .git .github .gitignore .gradle .idea
```
### wifiGetScanResultsRecv
To use this function, you have to manually activate wifi, otherwise it will raise an error notification  
```bash
function wifiGetScanResultsRecv() {
ssid="$1";bssid="$2";capabilities="$3";
frequency="$4";level="$5";
timestamp="$6"; # empty if API < 17
## empty if API < 23
centerFreq0="$7";centerFreq1="$8";channelWidth="$9";
##
echo "Wifi AP found : ssid=$ssid,bssid=$bssid,capabilities=$capabilities,frequency=$frequency,level=$level,timestamp=$timestamp,centerFreq0=$centerFreq0,centerFreq1=$centerFreq1,channelWidth=$channelWidth";
}
wifi getScanResults;
```
```bash
Wifi AP found : ssid=testnet,bssid=00:00:00:00:00:00,capabilities=[WPA2-PSK-CCMP],frequency=2412,level=-80,timestamp=1615469755,centerFreq0=0,centerFreq1=0,channelWidth=0
```
### getScanResults
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#getScanResults())  
```bash
wifi getScanResults ;
```
### getConfiguredNetworks
Android API level : 1-28  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#getConfiguredNetworks())  
```bash
wifi getConfiguredNetworks;
```
### activate
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#setWifiEnabled(boolean))  
Android API level : 1-28  
```bash
wifi activate true ;
sleep 5;
wifi activate false ;
```
### isEnabled
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isWifiEnabled())  
Android API level : 1+  
```bash
wifi isEnabled;
```
```bash
true
false
```
### getState
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#getWifiState())  
Android API level : 1+  
```bash
wifi getState;
```
```bash
enabled
disabled
enabling
disabling
unknow
```
### getMaxSignalLevel
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#getMaxSignalLevel())  
Android API level : 30+  
```bash
wifi getMaxSignalLevel;
```
```bash
```
### calculateSignalLevel
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#calculateSignalLevel(int))  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#calculateSignalLevel(int,%20int))  
Android API level : 30+  
```bash
wifi calculateSignalLevel -60;
```
```bash
```
### compareSignalLevel
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#compareSignalLevel(int,%20int))  
Android API level : 1+  
```bash
wifi compareSignalLevel -60 -65;
```
```bash
Returns <0 if the first signal is weaker than the second signal, 0 if the two signals have the same strength, and >0 if the first signal is stronger than the second signal.
```
### is5GHzBandSupported
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#is5GHzBandSupported())  
Android API level : 21  
```bash
wifi is5GHzBandSupported;
```
```bash
true
false
```
### is6GHzBandSupported
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#is6GHzBandSupported())  
Android API level : 30+  
```bash
wifi is6GHzBandSupported;
```
```bash
true
false
```
### isAutoWakeupEnabled
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isAutoWakeupEnabled())  
Android API level : 30+  
```bash
wifi isAutoWakeupEnabled;
```
```bash
true
false
```
### isDeviceToApRttSupported
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isDeviceToApRttSupported())  
Android API level : 21+  
```bash
wifi isDeviceToApRttSupported
```
```bash
true
false
```
### isEasyConnectSupported
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isEasyConnectSupported())  
Android API level : 29+  
```bash
wifi isEasyConnectSupported
```
```bash
true
false
```
### isEnhancedOpenSupported
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isEnhancedOpenSupported())  
Android API level : 29+  
```bash
wifi isEnhancedOpenSupported
```
```bash
true
false
```
### isEnhancedPowerReportingSupported
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isEnhancedPowerReportingSupported())  
Android API level : 21  
```bash
wifi isEnhancedPowerReportingSupported
```
```bash
true
false
```
### isP2pSupported
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isP2pSupported())  
Android API level : 21  
```bash
wifi isP2pSupported
```
```bash
true
false
```
### isPreferredNetworkOffloadSupported
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isPreferredNetworkOffloadSupported())  
Android API level : 21  
```bash
wifi isPreferredNetworkOffloadSupported
```
```bash
true
false
```
### isScanAlwaysAvailable
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isScanAlwaysAvailable())  
Android API level : 18-28  
```bash
wifi isScanAlwaysAvailable
```
```bash
true
false
```
### isStaApConcurrencySupported
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isStaApConcurrencySupported())  
Android API level : 30  
```bash
wifi isStaApConcurrencySupported
```
```bash
true
false
```
### isScanThrottleEnabled
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isScanThrottleEnabled())  
Android API level : 30+  
```bash
wifi isScanThrottleEnabled
```
```bash
true
false
```
### isTdlsSupported
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isTdlsSupported())  
Android API level : 21+  
```bash
wifi isTdlsSupported
```
```bash
true
false
```
### isWapiSupported
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isWapiSupported())  
Android API level : 30+  
```bash
wifi isWapiSupported
```
```bash
true
false
```
### isStandardSupported
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isStandardSupported())  
Android API level : 30+  
```bash
wifi isStandardSupported unknow
wifi isStandardSupported legacy
wifi isStandardSupported 11n
wifi isStandardSupported 11ac
wifi isStandardSupported 11ax
```
```bash
true
false
```
### isWpa3SaeSupported
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isWpa3SaeSupported())  
Android API level : 29+  
```bash
wifi isWpa3SaeSupported
```
```bash
true
false
```
### isWpa3SuiteBSupported
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#createWifiLock(int,%20java.lang.String))  
Android API level : 29+  
```bash
wifi isWpa3SuiteBSupported
```
```bash
true
false
```
### wakeLockAcquire
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager.WifiLock#acquire())  
```bash
wifi wakeLockAcquire
```
### wakeLockRelease
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager.WifiLock#release())  
```bash
wifi wakeLockRelease
```
### wakeLockIsHeld
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager.WifiLock#isHeld())  
```bash
wifi wakeLockIsHeld
```
```bash
true
false
```
### setTdlsEnabled
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#setTdlsEnabled(java.net.InetAddress,%20boolean))  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#setTdlsEnabledWithMacAddress(java.lang.String,%20boolean))  
```bash
wifi setTdlsEnabled "02:00:00:00:00:00" true;
wifi setTdlsEnabled "02:00:00:00:00:00" false;
wifi setTdlsEnabled "127.0.0.1" false;
wifi setTdlsEnabled "127.0.0.1" true;
```
```bash
```
### getConnectionInfo
Android API level : 1-30  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#getConnectionInfo())  
```bash
wifi getConnectionInfo;
```
```bash

testnet 02:00:00:00:00:00 false 02:00:00:00:00:00 5 2412 test 2.1 0.5 11n
```
### multicastIsHeld
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager.MulticastLock#isHeld())  
```bash
wifi multicastIsHeld
```
```bash
true
false
```

