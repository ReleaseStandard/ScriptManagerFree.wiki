
# API reference
This is the reference of Scriptmanager API.<br />  
For each property you may find :<br />  
 - Android API compatibility level.<br />  
 - Underlying properties.<br />  
 - Usage and expected output if any.<br />  
```bash
usage
```
```
expected output
```


 
## Bluetooth  
### bluetoothLEScanCallback <sub>[try it](tryit://Ymx1ZXRvb3RoTEVTY2FuQ2FsbGJhY2sK__ZnVuY3Rpb24gYmx1ZXRvb3RoTEVTY2FuQ2FsbGJhY2soKSB7CiAgICAgI3Jzc2ksdHMsYXNpZCxkYXRhU3RhdHVzLHJlbW90ZSxwZXJpb2QscGh5LHBoeTIsdHhQLGlzQ29ubmVjdGFibGUsaXNMZWdhY3kKICAgICBlY2hvICIkQCI7Cn0KCg==)</sub>
Implementation [here](https://developer.android.com/reference/android/bluetooth/le/ScanResult)  
```bash
function bluetoothLEScanCallback() {
     #rssi,ts,asid,dataStatus,remote,period,phy,phy2,txP,isConnectable,isLegacy
     echo "$@";
}
```
### activate <sub>[try it](tryit://YWN0aXZhdGUK__Ymx1ZXRvb3RoIGFjdGl2YXRlIGZhbHNlOwpzbGVlcCAxOwpibHVldG9vdGggYWN0aXZhdGUgdHJ1ZTsKc2xlZXAgNTsKCg==)</sub>
Android API level : 5+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#enable())  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#disable())  
```bash
bluetooth activate false;
sleep 1;
bluetooth activate true;
sleep 5;
```
### setName <sub>[try it](tryit://c2V0TmFtZQo=__Ymx1ZXRvb3RoIHNldE5hbWUgIm15YWRhcHRhdGVyIgoK)</sub>
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#setName(java.lang.String))  
```bash
bluetooth setName "myadaptater"
```
### scan <sub>[try it](tryit://c2Nhbgo=__Ymx1ZXRvb3RoIHNjYW47Cgo=)</sub>
LowEnergyScan start the scan the first time then call it to get some results  
Android API level : 18+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/le/BluetoothLeScanner#startScan(android.bluetooth.le.ScanCallback))  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter.LeScanCallback#onLeScan(android.bluetooth.BluetoothDevice,%20int,%20byte[]))  
```bash
bluetooth scan;
```
### stopScan <sub>[try it](tryit://c3RvcFNjYW4K__Ymx1ZXRvb3RoIHN0b3BTY2FuCgo=)</sub>
Stop the scanner  
Implementation [here](https://developer.android.com/reference/android/bluetooth/le/BluetoothLeScanner#stopScan(android.bluetooth.le.ScanCallback))  
```bash
bluetooth stopScan
```
### getAddress <sub>[try it](tryit://Z2V0QWRkcmVzcwo=__Ymx1ZXRvb3RoIGdldEFkZHJlc3M7Cgo=)</sub>
API 23 will return 02:00:00:00:00:00  
Android API level : 5-22  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#getAddress())  
```bash
bluetooth getAddress;
```
```bash
02:00:00:00:00:00
```
### getBondedDevices <sub>[try it](tryit://Z2V0Qm9uZGVkRGV2aWNlcwo=__Ymx1ZXRvb3RoIGdldEJvbmRlZERldmljZXM7Cgo=)</sub>
Android API level : 5+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#getBondedDevices())  
```bash
bluetooth getBondedDevices;
```
```bash
02:00:00:00:00:00
11:22:33:44:55:66
```
### getLeMaximumAdvertisingDataLength <sub>[try it](tryit://Z2V0TGVNYXhpbXVtQWR2ZXJ0aXNpbmdEYXRhTGVuZ3RoCg==__Ymx1ZXRvb3RoIGdldExlTWF4aW11bUFkdmVydGlzaW5nRGF0YUxlbmd0aAoK)</sub>
Android API level : 26+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#getLeMaximumAdvertisingDataLength())  
```bash
bluetooth getLeMaximumAdvertisingDataLength
```
```bash
0 => LE unsupported
5
```
### getName <sub>[try it](tryit://Z2V0TmFtZQo=__Ymx1ZXRvb3RoIGdldE5hbWUKCg==)</sub>
Android API level : 5+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#getName())  
```bash
bluetooth getName
```
### getProfileConnectionState <sub>[try it](tryit://Z2V0UHJvZmlsZUNvbm5lY3Rpb25TdGF0ZQo=__Ymx1ZXRvb3RoIGdldFByb2ZpbGVDb25uZWN0aW9uU3RhdGUgSEVBRFNFVDsKYmx1ZXRvb3RoIGdldFByb2ZpbGVDb25uZWN0aW9uU3RhdGUgQTJEUDsKCg==)</sub>
Android API level : 14+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#getProfileConnectionState(int))  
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
### getScanMode <sub>[try it](tryit://Z2V0U2Nhbk1vZGUK__Ymx1ZXRvb3RoIGdldFNjYW5Nb2RlCgo=)</sub>
Android API level : 5+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#getScanMode())  
```bash
bluetooth getScanMode
```
```bash
SCAN_MODE_NONE
SCAN_MODE_CONNECTABLE
SCAN_MODE_CONNECTABLE_DISCOVERABLE
```
### getState <sub>[try it](tryit://Z2V0U3RhdGUK__Ymx1ZXRvb3RoIGdldFN0YXRlOwoK)</sub>
Android API level : 5+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#getState())  
```bash
bluetooth getState;
```
```bash
STATE_OFF
STATE_TURNING_ON
STATE_ON
STATE_TURNING_OFF
```
### isDiscovering <sub>[try it](tryit://aXNEaXNjb3ZlcmluZwo=__Ymx1ZXRvb3RoIGlzRGlzY292ZXJpbmc7Cgo=)</sub>
Android API level : 5+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#isDiscovering())  
```bash
bluetooth isDiscovering;
```
```bash
true
false
```
### isEnabled <sub>[try it](tryit://aXNFbmFibGVkCg==__Ymx1ZXRvb3RoIGlzRW5hYmxlZAoK)</sub>
Android API level : 5+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#isEnabled())  
```bash
bluetooth isEnabled
```
```bash
true
false
```
### isLe2MPhySupported <sub>[try it](tryit://aXNMZTJNUGh5U3VwcG9ydGVkCg==__Ymx1ZXRvb3RoIGlzTGUyTVBoeVN1cHBvcnRlZAoK)</sub>
Android API level : 26+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#isLe2MPhySupported())  
```bash
bluetooth isLe2MPhySupported
```
```bash
true
false
```
### isLeCodedPhySupported <sub>[try it](tryit://aXNMZUNvZGVkUGh5U3VwcG9ydGVkCg==__Ymx1ZXRvb3RoIGlzTGVDb2RlZFBoeVN1cHBvcnRlZDsKCg==)</sub>
Android API level : 26+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#isLeCodedPhySupported())  
```bash
bluetooth isLeCodedPhySupported;
```
```bash
true
false
```
### isLeExtendedAdvertisingSupported <sub>[try it](tryit://aXNMZUV4dGVuZGVkQWR2ZXJ0aXNpbmdTdXBwb3J0ZWQK__Ymx1ZXRvb3RoIGlzTGVFeHRlbmRlZEFkdmVydGlzaW5nU3VwcG9ydGVkOwoK)</sub>
Android API level : 26+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#isLeExtendedAdvertisingSupported())  
```bash
bluetooth isLeExtendedAdvertisingSupported;
```
### isLePeriodicAdvertisingSupported <sub>[try it](tryit://aXNMZVBlcmlvZGljQWR2ZXJ0aXNpbmdTdXBwb3J0ZWQK__Ymx1ZXRvb3RoIGlzTGVQZXJpb2RpY0FkdmVydGlzaW5nU3VwcG9ydGVkOwoK)</sub>
Android API level : 26+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#isLePeriodicAdvertisingSupported())  
```bash
bluetooth isLePeriodicAdvertisingSupported;
```
### isMultipleAdvertisementSupported <sub>[try it](tryit://aXNNdWx0aXBsZUFkdmVydGlzZW1lbnRTdXBwb3J0ZWQK__Ymx1ZXRvb3RoIGlzTXVsdGlwbGVBZHZlcnRpc2VtZW50U3VwcG9ydGVkCgo=)</sub>
Android API level : 21+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#isMultipleAdvertisementSupported())  
```bash
bluetooth isMultipleAdvertisementSupported
```
```bash
true
false
```
### isOffloadedFilteringSupported <sub>[try it](tryit://aXNPZmZsb2FkZWRGaWx0ZXJpbmdTdXBwb3J0ZWQK__Ymx1ZXRvb3RoIGlzT2ZmbG9hZGVkRmlsdGVyaW5nU3VwcG9ydGVkCgo=)</sub>
Android API level : 21+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#isOffloadedFilteringSupported())  
```bash
bluetooth isOffloadedFilteringSupported
```
```bash
true
false
```
### isOffloadedScanBatchingSupported <sub>[try it](tryit://aXNPZmZsb2FkZWRTY2FuQmF0Y2hpbmdTdXBwb3J0ZWQK__Ymx1ZXRvb3RoIGlzT2ZmbG9hZGVkU2NhbkJhdGNoaW5nU3VwcG9ydGVkCgo=)</sub>
Android API level : 21+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#isOffloadedScanBatchingSupported())  
```bash
bluetooth isOffloadedScanBatchingSupported
```
```bash
true
false
```
### checkAddress <sub>[try it](tryit://Y2hlY2tBZGRyZXNzCg==__Ymx1ZXRvb3RoIGNoZWNrQWRkcmVzcyAiMTE6MjI6MzM6NDQ6NTU6NjYiOwpibHVldG9vdGggY2hlY2tBZGRyZXNzICJhemVrbmF6ZSI7Cgo=)</sub>
Android API level : 5+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#checkBluetoothAddress(java.lang.String))  
```bash
bluetooth checkAddress "11:22:33:44:55:66";
bluetooth checkAddress "azeknaze";
```
```bash
true
false
```
### LEAstartAdvertising <sub>[try it](tryit://TEVBc3RhcnRBZHZlcnRpc2luZwo=__Ymx1ZXRvb3RoIExFQXN0YXJ0QWR2ZXJ0aXNpbmcgQURWRVJUSVNFX01PREVfTE9XX1BPV0VSIHRydWUgMTAwMDAgQURWRVJUSVNFX1RYX1BPV0VSX0hJR0ggMCAiIiAiMDAwMDExMDEtMDAwMC0xMDAwLTgwMDAtMDA4MDVGOUIzNEZCIiAiIiB0cnVlIHRydWU7Cgo=)</sub>
Android API level : 21+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/le/BluetoothLeAdvertiser#startAdvertising(android.bluetooth.le.AdvertiseSettings,%20android.bluetooth.le.AdvertiseData,%20android.bluetooth.le.AdvertiseCallback))  
```bash
bluetooth LEAstartAdvertising ADVERTISE_MODE_LOW_POWER true 10000 ADVERTISE_TX_POWER_HIGH 0 "" "00001101-0000-1000-8000-00805F9B34FB" "" true true;
```
```bash
10000 ADVERTISE_TX_POWER_HIGH true
```

 
## Bluetooth  
### bluetoothLEScanCallback <sub>[try it](tryit://Ymx1ZXRvb3RoTEVTY2FuQ2FsbGJhY2sK__ZnVuY3Rpb24gYmx1ZXRvb3RoTEVTY2FuQ2FsbGJhY2soKSB7CiAgICAgI3Jzc2ksdHMsYXNpZCxkYXRhU3RhdHVzLHJlbW90ZSxwZXJpb2QscGh5LHBoeTIsdHhQLGlzQ29ubmVjdGFibGUsaXNMZWdhY3kKICAgICBlY2hvICIkQCI7Cn0KCg==)</sub>
Implementation [here](https://developer.android.com/reference/android/bluetooth/le/ScanResult)  
```bash
function bluetoothLEScanCallback() {
     #rssi,ts,asid,dataStatus,remote,period,phy,phy2,txP,isConnectable,isLegacy
     echo "$@";
}
```
### activate <sub>[try it](tryit://YWN0aXZhdGUK__Ymx1ZXRvb3RoIGFjdGl2YXRlIGZhbHNlOwpzbGVlcCAxOwpibHVldG9vdGggYWN0aXZhdGUgdHJ1ZTsKc2xlZXAgNTsKCg==)</sub>
Android API level : 5+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#enable())  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#disable())  
```bash
bluetooth activate false;
sleep 1;
bluetooth activate true;
sleep 5;
```
### setName <sub>[try it](tryit://c2V0TmFtZQo=__Ymx1ZXRvb3RoIHNldE5hbWUgIm15YWRhcHRhdGVyIgoK)</sub>
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#setName(java.lang.String))  
```bash
bluetooth setName "myadaptater"
```
### scan <sub>[try it](tryit://c2Nhbgo=__Ymx1ZXRvb3RoIHNjYW47Cgo=)</sub>
LowEnergyScan start the scan the first time then call it to get some results  
Android API level : 18+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/le/BluetoothLeScanner#startScan(android.bluetooth.le.ScanCallback))  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter.LeScanCallback#onLeScan(android.bluetooth.BluetoothDevice,%20int,%20byte[]))  
```bash
bluetooth scan;
```
### stopScan <sub>[try it](tryit://c3RvcFNjYW4K__Ymx1ZXRvb3RoIHN0b3BTY2FuCgo=)</sub>
Stop the scanner  
Implementation [here](https://developer.android.com/reference/android/bluetooth/le/BluetoothLeScanner#stopScan(android.bluetooth.le.ScanCallback))  
```bash
bluetooth stopScan
```
### getAddress <sub>[try it](tryit://Z2V0QWRkcmVzcwo=__Ymx1ZXRvb3RoIGdldEFkZHJlc3M7Cgo=)</sub>
API 23 will return 02:00:00:00:00:00  
Android API level : 5-22  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#getAddress())  
```bash
bluetooth getAddress;
```
```bash
02:00:00:00:00:00
```
### getBondedDevices <sub>[try it](tryit://Z2V0Qm9uZGVkRGV2aWNlcwo=__Ymx1ZXRvb3RoIGdldEJvbmRlZERldmljZXM7Cgo=)</sub>
Android API level : 5+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#getBondedDevices())  
```bash
bluetooth getBondedDevices;
```
```bash
02:00:00:00:00:00
11:22:33:44:55:66
```
### getLeMaximumAdvertisingDataLength <sub>[try it](tryit://Z2V0TGVNYXhpbXVtQWR2ZXJ0aXNpbmdEYXRhTGVuZ3RoCg==__Ymx1ZXRvb3RoIGdldExlTWF4aW11bUFkdmVydGlzaW5nRGF0YUxlbmd0aAoK)</sub>
Android API level : 26+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#getLeMaximumAdvertisingDataLength())  
```bash
bluetooth getLeMaximumAdvertisingDataLength
```
```bash
0 => LE unsupported
5
```
### getName <sub>[try it](tryit://Z2V0TmFtZQo=__Ymx1ZXRvb3RoIGdldE5hbWUKCg==)</sub>
Android API level : 5+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#getName())  
```bash
bluetooth getName
```
### getProfileConnectionState <sub>[try it](tryit://Z2V0UHJvZmlsZUNvbm5lY3Rpb25TdGF0ZQo=__Ymx1ZXRvb3RoIGdldFByb2ZpbGVDb25uZWN0aW9uU3RhdGUgSEVBRFNFVDsKYmx1ZXRvb3RoIGdldFByb2ZpbGVDb25uZWN0aW9uU3RhdGUgQTJEUDsKCg==)</sub>
Android API level : 14+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#getProfileConnectionState(int))  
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
### getScanMode <sub>[try it](tryit://Z2V0U2Nhbk1vZGUK__Ymx1ZXRvb3RoIGdldFNjYW5Nb2RlCgo=)</sub>
Android API level : 5+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#getScanMode())  
```bash
bluetooth getScanMode
```
```bash
SCAN_MODE_NONE
SCAN_MODE_CONNECTABLE
SCAN_MODE_CONNECTABLE_DISCOVERABLE
```
### getState <sub>[try it](tryit://Z2V0U3RhdGUK__Ymx1ZXRvb3RoIGdldFN0YXRlOwoK)</sub>
Android API level : 5+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#getState())  
```bash
bluetooth getState;
```
```bash
STATE_OFF
STATE_TURNING_ON
STATE_ON
STATE_TURNING_OFF
```
### isDiscovering <sub>[try it](tryit://aXNEaXNjb3ZlcmluZwo=__Ymx1ZXRvb3RoIGlzRGlzY292ZXJpbmc7Cgo=)</sub>
Android API level : 5+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#isDiscovering())  
```bash
bluetooth isDiscovering;
```
```bash
true
false
```
### isEnabled <sub>[try it](tryit://aXNFbmFibGVkCg==__Ymx1ZXRvb3RoIGlzRW5hYmxlZAoK)</sub>
Android API level : 5+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#isEnabled())  
```bash
bluetooth isEnabled
```
```bash
true
false
```
### isLe2MPhySupported <sub>[try it](tryit://aXNMZTJNUGh5U3VwcG9ydGVkCg==__Ymx1ZXRvb3RoIGlzTGUyTVBoeVN1cHBvcnRlZAoK)</sub>
Android API level : 26+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#isLe2MPhySupported())  
```bash
bluetooth isLe2MPhySupported
```
```bash
true
false
```
### isLeCodedPhySupported <sub>[try it](tryit://aXNMZUNvZGVkUGh5U3VwcG9ydGVkCg==__Ymx1ZXRvb3RoIGlzTGVDb2RlZFBoeVN1cHBvcnRlZDsKCg==)</sub>
Android API level : 26+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#isLeCodedPhySupported())  
```bash
bluetooth isLeCodedPhySupported;
```
```bash
true
false
```
### isLeExtendedAdvertisingSupported <sub>[try it](tryit://aXNMZUV4dGVuZGVkQWR2ZXJ0aXNpbmdTdXBwb3J0ZWQK__Ymx1ZXRvb3RoIGlzTGVFeHRlbmRlZEFkdmVydGlzaW5nU3VwcG9ydGVkOwoK)</sub>
Android API level : 26+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#isLeExtendedAdvertisingSupported())  
```bash
bluetooth isLeExtendedAdvertisingSupported;
```
### isLePeriodicAdvertisingSupported <sub>[try it](tryit://aXNMZVBlcmlvZGljQWR2ZXJ0aXNpbmdTdXBwb3J0ZWQK__Ymx1ZXRvb3RoIGlzTGVQZXJpb2RpY0FkdmVydGlzaW5nU3VwcG9ydGVkOwoK)</sub>
Android API level : 26+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#isLePeriodicAdvertisingSupported())  
```bash
bluetooth isLePeriodicAdvertisingSupported;
```
### isMultipleAdvertisementSupported <sub>[try it](tryit://aXNNdWx0aXBsZUFkdmVydGlzZW1lbnRTdXBwb3J0ZWQK__Ymx1ZXRvb3RoIGlzTXVsdGlwbGVBZHZlcnRpc2VtZW50U3VwcG9ydGVkCgo=)</sub>
Android API level : 21+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#isMultipleAdvertisementSupported())  
```bash
bluetooth isMultipleAdvertisementSupported
```
```bash
true
false
```
### isOffloadedFilteringSupported <sub>[try it](tryit://aXNPZmZsb2FkZWRGaWx0ZXJpbmdTdXBwb3J0ZWQK__Ymx1ZXRvb3RoIGlzT2ZmbG9hZGVkRmlsdGVyaW5nU3VwcG9ydGVkCgo=)</sub>
Android API level : 21+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#isOffloadedFilteringSupported())  
```bash
bluetooth isOffloadedFilteringSupported
```
```bash
true
false
```
### isOffloadedScanBatchingSupported <sub>[try it](tryit://aXNPZmZsb2FkZWRTY2FuQmF0Y2hpbmdTdXBwb3J0ZWQK__Ymx1ZXRvb3RoIGlzT2ZmbG9hZGVkU2NhbkJhdGNoaW5nU3VwcG9ydGVkCgo=)</sub>
Android API level : 21+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#isOffloadedScanBatchingSupported())  
```bash
bluetooth isOffloadedScanBatchingSupported
```
```bash
true
false
```
### checkAddress <sub>[try it](tryit://Y2hlY2tBZGRyZXNzCg==__Ymx1ZXRvb3RoIGNoZWNrQWRkcmVzcyAiMTE6MjI6MzM6NDQ6NTU6NjYiOwpibHVldG9vdGggY2hlY2tBZGRyZXNzICJhemVrbmF6ZSI7Cgo=)</sub>
Android API level : 5+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter#checkBluetoothAddress(java.lang.String))  
```bash
bluetooth checkAddress "11:22:33:44:55:66";
bluetooth checkAddress "azeknaze";
```
```bash
true
false
```
### LEAstartAdvertising <sub>[try it](tryit://TEVBc3RhcnRBZHZlcnRpc2luZwo=__Ymx1ZXRvb3RoIExFQXN0YXJ0QWR2ZXJ0aXNpbmcgQURWRVJUSVNFX01PREVfTE9XX1BPV0VSIHRydWUgMTAwMDAgQURWRVJUSVNFX1RYX1BPV0VSX0hJR0ggMCAiIiAiMDAwMDExMDEtMDAwMC0xMDAwLTgwMDAtMDA4MDVGOUIzNEZCIiAiIiB0cnVlIHRydWU7Cgo=)</sub>
Android API level : 21+  
Implementation [here](https://developer.android.com/reference/android/bluetooth/le/BluetoothLeAdvertiser#startAdvertising(android.bluetooth.le.AdvertiseSettings,%20android.bluetooth.le.AdvertiseData,%20android.bluetooth.le.AdvertiseCallback))  
```bash
bluetooth LEAstartAdvertising ADVERTISE_MODE_LOW_POWER true 10000 ADVERTISE_TX_POWER_HIGH 0 "" "00001101-0000-1000-8000-00805F9B34FB" "" true true;
```
```bash
10000 ADVERTISE_TX_POWER_HIGH true
```

 
## Camera  

 
## Http  
### httpResponse <sub>[try it](tryit://aHR0cFJlc3BvbnNlCg==__ZnVuY3Rpb24gaHR0cFJlc3BvbnNlKCkgewogICBtZXRob2Q9IiQxIjsKICAgcmVzcG9uc2VfYm9keT0iJDIiOwogICByZXNwb25zZV9oZWFkZXJzPSIkMyI7CiAgIGVjaG8gImh0dHBSZXNwb25zZSAke21ldGhvZH0iOwogICBlY2hvICIke3Jlc3BvbnNlX2hlYWRlcnN9IjsKICAgZWNobyAiWW91ciBpcCBpcyAke3Jlc3BvbnNlX2JvZHl9IjsKfQplY2hvICJnZXQiOwpodHRwIGdldCAiaHR0cHM6Ly9nb3Jlc3QuY28uaW4vcHVibGljLWFwaS91c2VycyIgIkFjY2VwdDogYXBwbGljYXRpb24vanNvbiIgOwpodHRwIGdldCAiaHR0cHM6Ly9nb3Jlc3QuY28uaW4vcHVibGljLWFwaS91c2VycyIgIkFjY2VwdDogYXBwbGljYXRpb24vaHRtbCIgOwoKZWNobyAiZGVsZXRlIjsKI2h0dHAgZGVsZXRlICJodHRwczovL2dvcmVzdC5jby5pbi9wdWJsaWMtYXBpL3VzZXJzLzEyMyIgIkFjY2VwdDogYXBwbGljYXRpb24vanNvbiIgIkNvbnRlbnQtVHlwZTogYXBwbGljYW5udGlvbi9qc29iYi4gbiIgIkF1dGhvcml6YXRpb246IEJlYWpoaGhyZXIgQUNDRVNTLVRPS0VOIgpodHRwIGRlbGV0ZSAiaHR0cHM6Ly9nb3Jlc3QuY28uaW4vcHVibGljLWFwaS91c2Vycy8xMjMiICJBY2NlcHQ6IGFwcGxpY2F0aW9uL2pzb24iICJDb250ZW50LVR5cGU6IGFwcGxpY2F0aW9uL2pzb24iICJBdXRob3JpemF0aW9uOiBCZWFyZXIgQUNDRVNTLVRPS0VOIgoKZWNobyAicG9zdCI7CmpkPSd7Im5hbWUiOiJUZW5hbGkgUmFtYWtyaXNobmEiLCAiZ2VuZGVyIjoiTWFsZSIsICJlbWFpbCI6InRlbmFsaS5yYW1ha3Jpc2huYUAxNWNlLmNvbSIsICJzdGF0dXMiOiJBY3RpdmUifSc7Cmh0dHAgcG9zdCAiJHtqZH0iICJodHRwczovL2dvcmVzdC5jby5pbi9wdWJsaWMtYXBpL3VzZXJzIiAiQWNjZXB0OmFwcGxpY2F0aW9uL2pzb24iICJDb250ZW50LVR5cGU6YXBwbGljYXRpb24vanNvbiIgIkF1dGhvcml6YXRpb246IEJlYXJlciBBQ0NFU1MtVE9LRU4iCgpzbGVlcCAxMDsKZWNobyAic2V0dGluZ3MiOwpodHRwIHNldHRpbmdzOwpodHRwIHNldHRpbmdzIGxpc3Q7Cmh0dHAgc2V0dGluZ3MgZ2V0IGNvb2tpZXM7Cmh0dHAgc2V0dGluZ3MgcHV0IGNvb2tpZXM9ZmFsc2U7CnNsZWVwIDI7Cmh0dHAgc2V0dGluZ3MgcHV0IGNvb2tpZXM9dHJ1ZTsKc2xlZXAgMjsKaHR0cCBzZXR0aW5nczsKCg==)</sub>
handle http response  
Android API level : 1+  
Implementation [here](https://developer.android.com/reference/java/net/HttpURLConnection)  
```bash
function httpResponse() {
   method="$1";
   response_body="$2";
   response_headers="$3";
   echo "httpResponse ${method}";
   echo "${response_headers}";
   echo "Your ip is ${response_body}";
}
echo "get";
http get "https://gorest.co.in/public-api/users" "Accept: application/json" ;
http get "https://gorest.co.in/public-api/users" "Accept: application/html" ;

echo "delete";
#http delete "https://gorest.co.in/public-api/users/123" "Accept: application/json" "Content-Type: applicanntion/jsobb. n" "Authorization: Beajhhhrer ACCESS-TOKEN"
http delete "https://gorest.co.in/public-api/users/123" "Accept: application/json" "Content-Type: application/json" "Authorization: Bearer ACCESS-TOKEN"

echo "post";
jd='{"name":"Tenali Ramakrishna", "gender":"Male", "email":"tenali.ramakrishna@15ce.com", "status":"Active"}';
http post "${jd}" "https://gorest.co.in/public-api/users" "Accept:application/json" "Content-Type:application/json" "Authorization: Bearer ACCESS-TOKEN"

sleep 10;
echo "settings";
http settings;
http settings list;
http settings get cookies;
http settings put cookies=false;
sleep 2;
http settings put cookies=true;
sleep 2;
http settings;
```
```bash
TODO
```
### http <sub>[try it](tryit://aHR0cAo=__ZWNobyAiZ2V0IjsKaHR0cCBnZXQgImh0dHBzOi8vZ29yZXN0LmNvLmluL3B1YmxpYy1hcGkvdXNlcnMiICJBY2NlcHQ6IGFwcGxpY2F0aW9uL2pzb24iIDsKaHR0cCBnZXQgImh0dHBzOi8vZ29yZXN0LmNvLmluL3B1YmxpYy1hcGkvdXNlcnMiICJBY2NlcHQ6IGFwcGxpY2F0aW9uL2h0bWwiIDsKCmVjaG8gImRlbGV0ZSI7CiNodHRwIGRlbGV0ZSAiaHR0cHM6Ly9nb3Jlc3QuY28uaW4vcHVibGljLWFwaS91c2Vycy8xMjMiICJBY2NlcHQ6IGFwcGxpY2F0aW9uL2pzb24iICJDb250ZW50LVR5cGU6IGFwcGxpY2FubnRpb24vanNvYmIuIG4iICJBdXRob3JpemF0aW9uOiBCZWFqaGhocmVyIEFDQ0VTUy1UT0tFTiIKaHR0cCBkZWxldGUgImh0dHBzOi8vZ29yZXN0LmNvLmluL3B1YmxpYy1hcGkvdXNlcnMvMTIzIiAiQWNjZXB0OiBhcHBsaWNhdGlvbi9qc29uIiAiQ29udGVudC1UeXBlOiBhcHBsaWNhdGlvbi9qc29uIiAiQXV0aG9yaXphdGlvbjogQmVhcmVyIEFDQ0VTUy1UT0tFTiIKCmVjaG8gInBvc3QiOwpqZD0neyJuYW1lIjoiVGVuYWxpIFJhbWFrcmlzaG5hIiwgImdlbmRlciI6Ik1hbGUiLCAiZW1haWwiOiJ0ZW5hbGkucmFtYWtyaXNobmFAMTVjZS5jb20iLCAic3RhdHVzIjoiQWN0aXZlIn0nOwpodHRwIHBvc3QgIiR7amR9IiAiaHR0cHM6Ly9nb3Jlc3QuY28uaW4vcHVibGljLWFwaS91c2VycyIgIkFjY2VwdDphcHBsaWNhdGlvbi9qc29uIiAiQ29udGVudC1UeXBlOmFwcGxpY2F0aW9uL2pzb24iICJBdXRob3JpemF0aW9uOiBCZWFyZXIgQUNDRVNTLVRPS0VOIgoKc2xlZXAgMTA7CmVjaG8gInNldHRpbmdzIjsKaHR0cCBzZXR0aW5nczsKaHR0cCBzZXR0aW5ncyBsaXN0OwpodHRwIHNldHRpbmdzIGdldCBjb29raWVzOwpodHRwIHNldHRpbmdzIHB1dCBjb29raWVzPWZhbHNlOwpzbGVlcCAyOwpodHRwIHNldHRpbmdzIHB1dCBjb29raWVzPXRydWU7CnNsZWVwIDI7Cmh0dHAgc2V0dGluZ3M7Cgo=)</sub>
Android API level : 1+  
Implementation [here](https://developer.android.com/reference/java/net/HttpURLConnection)  
```bash
echo "get";
http get "https://gorest.co.in/public-api/users" "Accept: application/json" ;
http get "https://gorest.co.in/public-api/users" "Accept: application/html" ;

echo "delete";
#http delete "https://gorest.co.in/public-api/users/123" "Accept: application/json" "Content-Type: applicanntion/jsobb. n" "Authorization: Beajhhhrer ACCESS-TOKEN"
http delete "https://gorest.co.in/public-api/users/123" "Accept: application/json" "Content-Type: application/json" "Authorization: Bearer ACCESS-TOKEN"

echo "post";
jd='{"name":"Tenali Ramakrishna", "gender":"Male", "email":"tenali.ramakrishna@15ce.com", "status":"Active"}';
http post "${jd}" "https://gorest.co.in/public-api/users" "Accept:application/json" "Content-Type:application/json" "Authorization: Bearer ACCESS-TOKEN"

sleep 10;
echo "settings";
http settings;
http settings list;
http settings get cookies;
http settings put cookies=false;
sleep 2;
http settings put cookies=true;
sleep 2;
http settings;
```

 
## Mod  

 
## Notification  
### show <sub>[try it](tryit://c2hvdwo=__bm90aWZpY2F0aW9uIHNob3cgIlRlc3QiICJzb21ldGhpbmcgcGxheSIgInBsYXkiOwpub3RpZmljYXRpb24gc2hvdyAiVGVzdCIgInBhdXNlIG5vdGlmaWNhdGlvbiIgInBhdXNlIjsKbm90aWZpY2F0aW9uIHNob3cgIlRlc3QiICJkZWxldGUgbm90aWZpY2F0aW9uIiAiZGVsZXRlIjsKbm90aWZpY2F0aW9uIHNob3cgIlRlc3QiICJwb3dlciBub3RpZmljYXRpb24iICJwb3dlciI7Cm5vdGlmaWNhdGlvbiBzaG93ICJUZXN0IiAibG9jayBub3RpZmljYXRpb24iICJsb2NrIjsKbm90aWZpY2F0aW9uIHNob3cgIlRlc3QiICJhbGVydCBub3RpZmljYXRpb24iICJhbGVydCI7Cm5vdGlmaWNhdGlvbiBzaG93ICJTaW1wbGUgbm90aWZpY2F0aW9uIjsKCg==)</sub>
Icon could be "alert", "play", "pause", "delete", "power", "lock"  
Android API level : 14+  
Implementation [here](https://developer.android.com/reference/androidx/core/app/NotificationManagerCompat)  
```bash
notification show "Test" "something play" "play";
notification show "Test" "pause notification" "pause";
notification show "Test" "delete notification" "delete";
notification show "Test" "power notification" "power";
notification show "Test" "lock notification" "lock";
notification show "Test" "alert notification" "alert";
notification show "Simple notification";
```

 
## Test  

 
## TTS  
### speak <sub>[try it](tryit://c3BlYWsK__dHRzIHNwZWFrICJUaGlzIGlzIGEgdGVzdCIKdHRzIHNwZWFrICJUaGlzIGlzIGEgdGVzdCIgZW5fR0IKCg==)</sub>
Android API level : 4+  
Implementation [here](https://developer.android.com/reference/android/speech/tts/TextToSpeech#speak(java.lang.String,%20int,%20java.util.HashMap%3Cjava.lang.String,%20java.lang.String%3E))  
Implementation [here](https://developer.android.com/reference/android/speech/tts/TextToSpeech#speak(java.lang.CharSequence,%20int,%20android.os.Bundle,%20java.lang.String))  
```bash
tts speak "This is a test"
tts speak "This is a test" en_GB
```
### isLanguageAvailable <sub>[try it](tryit://aXNMYW5ndWFnZUF2YWlsYWJsZQo=__dHRzIGlzTGFuZ3VhZ2VBdmFpbGFibGUgZW5fR0IKCg==)</sub>
Android API level : 4+  
Implementation [here](https://developer.android.com/reference/android/speech/tts/TextToSpeech#isLanguageAvailable(java.util.Locale))  
```bash
tts isLanguageAvailable en_GB
```
```bash
true
false
```
### isSpeaking <sub>[try it](tryit://aXNTcGVha2luZwo=__dHRzIGlzU3BlYWtpbmcKCg==)</sub>
Android API level : 4+  
Implementation [here](https://developer.android.com/reference/android/speech/tts/TextToSpeech#isSpeaking())  
```bash
tts isSpeaking
```
```bash
true
false
```
### setPitch <sub>[try it](tryit://c2V0UGl0Y2gK__dHRzIHNldFBpdGNoIDEuMAp0dHMgc2V0UGl0Y2ggMi4wCgo=)</sub>
Android API level : 4+  
Implementation [here](https://developer.android.com/reference/android/speech/tts/TextToSpeech#setPitch(float))  
```bash
tts setPitch 1.0
tts setPitch 2.0
```
```bash
error
success
```
### setSpeechRate <sub>[try it](tryit://c2V0U3BlZWNoUmF0ZQo=__dHRzIHNldFNwZWVjaFJhdGUgMS4wCgo=)</sub>
Android API level : 4+  
Implementation [here](https://developer.android.com/reference/android/speech/tts/TextToSpeech#setSpeechRate(float))  
```bash
tts setSpeechRate 1.0
```
```bash
error
success
```
### shutdown <sub>[try it](tryit://c2h1dGRvd24K__dHRzIHNodXRkb3duCgo=)</sub>
Android API level : 4+  
Implementation [here](https://developer.android.com/reference/android/speech/tts/TextToSpeech#shutdown())  
```bash
tts shutdown
```

 
## TTS  
### speak <sub>[try it](tryit://c3BlYWsK__dHRzIHNwZWFrICJUaGlzIGlzIGEgdGVzdCIKdHRzIHNwZWFrICJUaGlzIGlzIGEgdGVzdCIgZW5fR0IKCg==)</sub>
Android API level : 4+  
Implementation [here](https://developer.android.com/reference/android/speech/tts/TextToSpeech#speak(java.lang.String,%20int,%20java.util.HashMap%3Cjava.lang.String,%20java.lang.String%3E))  
Implementation [here](https://developer.android.com/reference/android/speech/tts/TextToSpeech#speak(java.lang.CharSequence,%20int,%20android.os.Bundle,%20java.lang.String))  
```bash
tts speak "This is a test"
tts speak "This is a test" en_GB
```
### isLanguageAvailable <sub>[try it](tryit://aXNMYW5ndWFnZUF2YWlsYWJsZQo=__dHRzIGlzTGFuZ3VhZ2VBdmFpbGFibGUgZW5fR0IKCg==)</sub>
Android API level : 4+  
Implementation [here](https://developer.android.com/reference/android/speech/tts/TextToSpeech#isLanguageAvailable(java.util.Locale))  
```bash
tts isLanguageAvailable en_GB
```
```bash
true
false
```
### isSpeaking <sub>[try it](tryit://aXNTcGVha2luZwo=__dHRzIGlzU3BlYWtpbmcKCg==)</sub>
Android API level : 4+  
Implementation [here](https://developer.android.com/reference/android/speech/tts/TextToSpeech#isSpeaking())  
```bash
tts isSpeaking
```
```bash
true
false
```
### setPitch <sub>[try it](tryit://c2V0UGl0Y2gK__dHRzIHNldFBpdGNoIDEuMAp0dHMgc2V0UGl0Y2ggMi4wCgo=)</sub>
Android API level : 4+  
Implementation [here](https://developer.android.com/reference/android/speech/tts/TextToSpeech#setPitch(float))  
```bash
tts setPitch 1.0
tts setPitch 2.0
```
```bash
error
success
```
### setSpeechRate <sub>[try it](tryit://c2V0U3BlZWNoUmF0ZQo=__dHRzIHNldFNwZWVjaFJhdGUgMS4wCgo=)</sub>
Android API level : 4+  
Implementation [here](https://developer.android.com/reference/android/speech/tts/TextToSpeech#setSpeechRate(float))  
```bash
tts setSpeechRate 1.0
```
```bash
error
success
```
### shutdown <sub>[try it](tryit://c2h1dGRvd24K__dHRzIHNodXRkb3duCgo=)</sub>
Android API level : 4+  
Implementation [here](https://developer.android.com/reference/android/speech/tts/TextToSpeech#shutdown())  
```bash
tts shutdown
```

 
## Wifi  
### wifiGetConfiguredNetworksReceived <sub>[try it](tryit://d2lmaUdldENvbmZpZ3VyZWROZXR3b3Jrc1JlY2VpdmVkCg==__ZnVuY3Rpb24gd2lmaUdldENvbmZpZ3VyZWROZXR3b3Jrc1JlY2VpdmVkKCkgewogICAgIHNzaWQ9IiQxIjsKICAgICBic3NpZD0iJDIiOwogICAgIGhpZGRlbj0iJDMiOwogICAgIGVjaG8gIkhvdHNwb3Q6ICR7c3NpZH0oJHtic3NpZH0pL2hpZGRlbj0ke2hpZGRlbn0iOwp9CndpZmkgZ2V0Q29uZmlndXJlZE5ldHdvcmtzOwoK)</sub>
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
Hotspot: .*
```
### wifiGetScanResultsRecv <sub>[try it](tryit://d2lmaUdldFNjYW5SZXN1bHRzUmVjdgo=__ZnVuY3Rpb24gd2lmaUdldFNjYW5SZXN1bHRzUmVjdigpIHsKICAgICBzc2lkPSIkMSI7YnNzaWQ9IiQyIjtjYXBhYmlsaXRpZXM9IiQzIjsKICAgICBmcmVxdWVuY3k9IiQ0IjtsZXZlbD0iJDUiOwogICAgIHRpbWVzdGFtcD0iJDYiOyAjIGVtcHR5IGlmIEFQSSA8IDE3CiAgICAgIyMgZW1wdHkgaWYgQVBJIDwgMjMKICAgICAgIGNlbnRlckZyZXEwPSIkNyI7Y2VudGVyRnJlcTE9IiQ4IjtjaGFubmVsV2lkdGg9IiQ5IjsKICAgICAjIwogICAgIGVjaG8gIldpZmkgQVAgZm91bmQgOiBzc2lkPSRzc2lkLGJzc2lkPSRic3NpZCxjYXBhYmlsaXRpZXM9JGNhcGFiaWxpdGllcyxmcmVxdWVuY3k9JGZyZXF1ZW5jeSxsZXZlbD0kbGV2ZWwsdGltZXN0YW1wPSR0aW1lc3RhbXAsY2VudGVyRnJlcTA9JGNlbnRlckZyZXEwLGNlbnRlckZyZXExPSRjZW50ZXJGcmVxMSxjaGFubmVsV2lkdGg9JGNoYW5uZWxXaWR0aCI7Cn0Kd2lmaSBnZXRTY2FuUmVzdWx0czsKCg==)</sub>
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
### LocalOnlyHotspotCallback <sub>[try it](tryit://TG9jYWxPbmx5SG90c3BvdENhbGxiYWNrCg==__ZnVuY3Rpb24gTG9jYWxPbmx5SG90c3BvdENhbGxiYWNrKCkgewogICAgdHlwZT0iJDEiOwogICAgb3B0aW9ubmFsPSIkMiI7CiAgICBlY2hvICIkdHlwZSAkb3B0aW9ubmFsIjsKfQp3aWZpIHN0YXJ0TG9jYWxPbmx5SG90c3BvdDsKCg==)</sub>
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager.LocalOnlyHotspotCallback#LocalOnlyHotspotCallback())  
```bash
function LocalOnlyHotspotCallback() {
    type="$1";
    optionnal="$2";
    echo "$type $optionnal";
}
wifi startLocalOnlyHotspot;
```
```bash
stopped
started
failed ERROR_TETHERING_DISALLOWED
failed ERROR_GENERIC
failed ERROR_INCOMPATIBLE_MODE
failed ERROR_NO_CHANNEL
```
### getSoftApConfiguration <sub>[try it](tryit://Z2V0U29mdEFwQ29uZmlndXJhdGlvbgo=__d2lmaSBzdGFydExvY2FsT25seUhvdHNwb3QKd2lmaSBnZXRTb2Z0QXBDb25maWd1cmF0aW9uOwoK)</sub>
Android API level : 26+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager.LocalOnlyHotspotReservation#getSoftApConfiguration())  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager.LocalOnlyHotspotReservation#getWifiConfiguration())  
```bash
wifi startLocalOnlyHotspot
wifi getSoftApConfiguration;
```
```bash
AndroidShare_1000 false mymdp SECURITY_TYPE_WPA3_SAE_TRANSITION 02:00:00:00:00:00
AndroidShare_1000 true  mymdp SECURITY_TYPE_WPA3_SAE_TRANSITION 02:00:00:00:00:00
AndroidShare_1000 false mymdp
```
### stopLocalOnlyHotspot <sub>[try it](tryit://c3RvcExvY2FsT25seUhvdHNwb3QK__d2lmaSBzdG9wTG9jYWxPbmx5SG90c3BvdDsKCg==)</sub>
Android API level : 26+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager.LocalOnlyHotspotReservation#close())  
```bash
wifi stopLocalOnlyHotspot;
```
```bash
true
false
```
### startLocalOnlyHotspot <sub>[try it](tryit://c3RhcnRMb2NhbE9ubHlIb3RzcG90Cg==__d2lmaSBzdGFydExvY2FsT25seUhvdHNwb3QKCg==)</sub>
Android API level : 26+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#startLocalOnlyHotspot(android.net.wifi.WifiManager.LocalOnlyHotspotCallback,%20android.os.Handler))  
```bash
wifi startLocalOnlyHotspot
```
### startScan <sub>[try it](tryit://c3RhcnRTY2FuCg==__d2lmaSBzdGFydFNjYW4KCg==)</sub>
On SDK 28 and later the scan is trigger by indirect way rather than startScan  
Android API level : 1+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#startScan())  
```bash
wifi startScan
```
### getConfiguredNetworks <sub>[try it](tryit://Z2V0Q29uZmlndXJlZE5ldHdvcmtzCg==__d2lmaSBnZXRDb25maWd1cmVkTmV0d29ya3M7Cgo=)</sub>
Android API level : 1-28  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#getConfiguredNetworks())  
```bash
wifi getConfiguredNetworks;
```
### addNetwork <sub>[try it](tryit://YWRkTmV0d29yawo=__d2lmaSBhZGROZXR3b3JrICJ0ZXN0bmV0IiAicGFzc3dvcmQiOwp3aWZpIGFkZE5ldHdvcmsgInRlc3RuZXQyIjsKCg==)</sub>
Android API level : 1+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#addNetwork(android.net.wifi.WifiConfiguration))  
```bash
wifi addNetwork "testnet" "password";
wifi addNetwork "testnet2";
```
### activate <sub>[try it](tryit://YWN0aXZhdGUK__d2lmaSBhY3RpdmF0ZSB0cnVlIDsKc2xlZXAgNTsKd2lmaSBhY3RpdmF0ZSBmYWxzZSA7Cgo=)</sub>
Android API level : 1-28  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#setWifiEnabled(boolean))  
```bash
wifi activate true ;
sleep 5;
wifi activate false ;
```
### getScanResults <sub>[try it](tryit://Z2V0U2NhblJlc3VsdHMK__d2lmaSBnZXRTY2FuUmVzdWx0cyA7Cgo=)</sub>
Android API level : 1+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#getScanResults())  
```bash
wifi getScanResults ;
```
### isEnabled <sub>[try it](tryit://aXNFbmFibGVkCg==__d2lmaSBpc0VuYWJsZWQ7Cgo=)</sub>
Android API level : 1+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isWifiEnabled())  
```bash
wifi isEnabled;
```
```bash
true
false
```
### getState <sub>[try it](tryit://Z2V0U3RhdGUK__d2lmaSBnZXRTdGF0ZTsKCg==)</sub>
Android API level : 1+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#getWifiState())  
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
### getMaxSignalLevel <sub>[try it](tryit://Z2V0TWF4U2lnbmFsTGV2ZWwK__d2lmaSBnZXRNYXhTaWduYWxMZXZlbDsKCg==)</sub>
Android API level : 30+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#getMaxSignalLevel())  
```bash
wifi getMaxSignalLevel;
```
### calculateSignalLevel <sub>[try it](tryit://Y2FsY3VsYXRlU2lnbmFsTGV2ZWwK__d2lmaSBjYWxjdWxhdGVTaWduYWxMZXZlbCAtNjA7Cgo=)</sub>
Android API level : 30+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#calculateSignalLevel(int))  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#calculateSignalLevel(int,%20int))  
```bash
wifi calculateSignalLevel -60;
```
### compareSignalLevel <sub>[try it](tryit://Y29tcGFyZVNpZ25hbExldmVsCg==__d2lmaSBjb21wYXJlU2lnbmFsTGV2ZWwgLTYwIC02NTsKCg==)</sub>
Android API level : 1+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#compareSignalLevel(int,%20int))  
```bash
wifi compareSignalLevel -60 -65;
```
```bash
Returns <0 if the first signal is weaker than the second signal, 0 if the two signals have the same strength, and >0 if the first signal is stronger than the second signal.
```
### is5GHzBandSupported <sub>[try it](tryit://aXM1R0h6QmFuZFN1cHBvcnRlZAo=__d2lmaSBpczVHSHpCYW5kU3VwcG9ydGVkOwoK)</sub>
Android API level : 21+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#is5GHzBandSupported())  
```bash
wifi is5GHzBandSupported;
```
```bash
true
false
```
### is6GHzBandSupported <sub>[try it](tryit://aXM2R0h6QmFuZFN1cHBvcnRlZAo=__d2lmaSBpczZHSHpCYW5kU3VwcG9ydGVkOwoK)</sub>
Android API level : 30+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#is6GHzBandSupported())  
```bash
wifi is6GHzBandSupported;
```
```bash
true
false
```
### isAutoWakeupEnabled <sub>[try it](tryit://aXNBdXRvV2FrZXVwRW5hYmxlZAo=__d2lmaSBpc0F1dG9XYWtldXBFbmFibGVkOwoK)</sub>
Android API level : 30+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isAutoWakeupEnabled())  
```bash
wifi isAutoWakeupEnabled;
```
```bash
true
false
```
### isDeviceToApRttSupported <sub>[try it](tryit://aXNEZXZpY2VUb0FwUnR0U3VwcG9ydGVkCg==__d2lmaSBpc0RldmljZVRvQXBSdHRTdXBwb3J0ZWQKCg==)</sub>
Android API level : 21+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isDeviceToApRttSupported())  
```bash
wifi isDeviceToApRttSupported
```
```bash
true
false
```
### isEasyConnectSupported <sub>[try it](tryit://aXNFYXN5Q29ubmVjdFN1cHBvcnRlZAo=__d2lmaSBpc0Vhc3lDb25uZWN0U3VwcG9ydGVkCgo=)</sub>
Android API level : 29+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isEasyConnectSupported())  
```bash
wifi isEasyConnectSupported
```
```bash
true
false
```
### isEnhancedOpenSupported <sub>[try it](tryit://aXNFbmhhbmNlZE9wZW5TdXBwb3J0ZWQK__d2lmaSBpc0VuaGFuY2VkT3BlblN1cHBvcnRlZAoK)</sub>
Android API level : 29+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isEnhancedOpenSupported())  
```bash
wifi isEnhancedOpenSupported
```
```bash
true
false
```
### isEnhancedPowerReportingSupported <sub>[try it](tryit://aXNFbmhhbmNlZFBvd2VyUmVwb3J0aW5nU3VwcG9ydGVkCg==__d2lmaSBpc0VuaGFuY2VkUG93ZXJSZXBvcnRpbmdTdXBwb3J0ZWQKCg==)</sub>
Android API level : 21+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isEnhancedPowerReportingSupported())  
```bash
wifi isEnhancedPowerReportingSupported
```
```bash
true
false
```
### isP2pSupported <sub>[try it](tryit://aXNQMnBTdXBwb3J0ZWQK__d2lmaSBpc1AycFN1cHBvcnRlZAoK)</sub>
Android API level : 21+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isP2pSupported())  
```bash
wifi isP2pSupported
```
```bash
true
false
```
### isPreferredNetworkOffloadSupported <sub>[try it](tryit://aXNQcmVmZXJyZWROZXR3b3JrT2ZmbG9hZFN1cHBvcnRlZAo=__d2lmaSBpc1ByZWZlcnJlZE5ldHdvcmtPZmZsb2FkU3VwcG9ydGVkCgo=)</sub>
Android API level : 21+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isPreferredNetworkOffloadSupported())  
```bash
wifi isPreferredNetworkOffloadSupported
```
```bash
true
false
```
### isScanAlwaysAvailable <sub>[try it](tryit://aXNTY2FuQWx3YXlzQXZhaWxhYmxlCg==__d2lmaSBpc1NjYW5BbHdheXNBdmFpbGFibGUKCg==)</sub>
Android API level : 18-28  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isScanAlwaysAvailable())  
```bash
wifi isScanAlwaysAvailable
```
```bash
true
false
```
### isStaApConcurrencySupported <sub>[try it](tryit://aXNTdGFBcENvbmN1cnJlbmN5U3VwcG9ydGVkCg==__d2lmaSBpc1N0YUFwQ29uY3VycmVuY3lTdXBwb3J0ZWQKCg==)</sub>
Android API level : 30+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isStaApConcurrencySupported())  
```bash
wifi isStaApConcurrencySupported
```
```bash
true
false
```
### isScanThrottleEnabled <sub>[try it](tryit://aXNTY2FuVGhyb3R0bGVFbmFibGVkCg==__d2lmaSBpc1NjYW5UaHJvdHRsZUVuYWJsZWQKCg==)</sub>
Android API level : 30+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isScanThrottleEnabled())  
```bash
wifi isScanThrottleEnabled
```
```bash
true
false
```
### isTdlsSupported <sub>[try it](tryit://aXNUZGxzU3VwcG9ydGVkCg==__d2lmaSBpc1RkbHNTdXBwb3J0ZWQKCg==)</sub>
Android API level : 21+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isTdlsSupported())  
```bash
wifi isTdlsSupported
```
```bash
true
false
```
### isWapiSupported <sub>[try it](tryit://aXNXYXBpU3VwcG9ydGVkCg==__d2lmaSBpc1dhcGlTdXBwb3J0ZWQKCg==)</sub>
Android API level : 30+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isWapiSupported())  
```bash
wifi isWapiSupported
```
```bash
true
false
```
### isStandardSupported <sub>[try it](tryit://aXNTdGFuZGFyZFN1cHBvcnRlZAo=__d2lmaSBpc1N0YW5kYXJkU3VwcG9ydGVkIHVua25vdwp3aWZpIGlzU3RhbmRhcmRTdXBwb3J0ZWQgbGVnYWN5CndpZmkgaXNTdGFuZGFyZFN1cHBvcnRlZCAxMW4Kd2lmaSBpc1N0YW5kYXJkU3VwcG9ydGVkIDExYWMKd2lmaSBpc1N0YW5kYXJkU3VwcG9ydGVkIDExYXgKCg==)</sub>
Android API level : 30+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isStandardSupported())  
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
### isWpa3SaeSupported <sub>[try it](tryit://aXNXcGEzU2FlU3VwcG9ydGVkCg==__d2lmaSBpc1dwYTNTYWVTdXBwb3J0ZWQKCg==)</sub>
Android API level : 29+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isWpa3SaeSupported())  
```bash
wifi isWpa3SaeSupported
```
```bash
true
false
```
### isWpa3SuiteBSupported <sub>[try it](tryit://aXNXcGEzU3VpdGVCU3VwcG9ydGVkCg==__d2lmaSBpc1dwYTNTdWl0ZUJTdXBwb3J0ZWQKCg==)</sub>
Android API level : 29+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#createWifiLock(int,%20java.lang.String))  
```bash
wifi isWpa3SuiteBSupported
```
```bash
true
false
```
### wakeLockAcquire <sub>[try it](tryit://d2FrZUxvY2tBY3F1aXJlCg==__d2lmaSB3YWtlTG9ja0FjcXVpcmUKCg==)</sub>
Android API level : 1+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager.WifiLock#acquire())  
```bash
wifi wakeLockAcquire
```
### wakeLockRelease <sub>[try it](tryit://d2FrZUxvY2tSZWxlYXNlCg==__d2lmaSB3YWtlTG9ja1JlbGVhc2UKCg==)</sub>
Android API level : 1+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager.WifiLock#release())  
```bash
wifi wakeLockRelease
```
### wakeLockIsHeld <sub>[try it](tryit://d2FrZUxvY2tJc0hlbGQK__d2lmaSB3YWtlTG9ja0lzSGVsZAoK)</sub>
Android API level : 1+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager.WifiLock#isHeld())  
```bash
wifi wakeLockIsHeld
```
```bash
true
false
```
### setTdlsEnabled <sub>[try it](tryit://c2V0VGRsc0VuYWJsZWQK__d2lmaSBzZXRUZGxzRW5hYmxlZCAiMDI6MDA6MDA6MDA6MDA6MDAiIHRydWU7CndpZmkgc2V0VGRsc0VuYWJsZWQgIjAyOjAwOjAwOjAwOjAwOjAwIiBmYWxzZTsKd2lmaSBzZXRUZGxzRW5hYmxlZCAiMTI3LjAuMC4xIiBmYWxzZTsKd2lmaSBzZXRUZGxzRW5hYmxlZCAiMTI3LjAuMC4xIiB0cnVlOwoK)</sub>
Android API level : 19+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#setTdlsEnabled(java.net.InetAddress,%20boolean))  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#setTdlsEnabledWithMacAddress(java.lang.String,%20boolean))  
```bash
wifi setTdlsEnabled "02:00:00:00:00:00" true;
wifi setTdlsEnabled "02:00:00:00:00:00" false;
wifi setTdlsEnabled "127.0.0.1" false;
wifi setTdlsEnabled "127.0.0.1" true;
```
### getConnectionInfo <sub>[try it](tryit://Z2V0Q29ubmVjdGlvbkluZm8K__d2lmaSBnZXRDb25uZWN0aW9uSW5mbzsKCg==)</sub>
Android API level : 1-30  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#getConnectionInfo())  
```bash
wifi getConnectionInfo;
```
```bash
#ssid bssid hidden mac rssi frequency passpfn getRxLinkSpeedMbps getTxLinkSpeedMbps getWifiStandard
testnet 02:00:00:00:00:00 false 02:00:00:00:00:00 5 2412 test 2.1 0.5 11n
```

 
## Wifi  
### wifiGetConfiguredNetworksReceived <sub>[try it](tryit://d2lmaUdldENvbmZpZ3VyZWROZXR3b3Jrc1JlY2VpdmVkCg==__ZnVuY3Rpb24gd2lmaUdldENvbmZpZ3VyZWROZXR3b3Jrc1JlY2VpdmVkKCkgewogICAgIHNzaWQ9IiQxIjsKICAgICBic3NpZD0iJDIiOwogICAgIGhpZGRlbj0iJDMiOwogICAgIGVjaG8gIkhvdHNwb3Q6ICR7c3NpZH0oJHtic3NpZH0pL2hpZGRlbj0ke2hpZGRlbn0iOwp9CndpZmkgZ2V0Q29uZmlndXJlZE5ldHdvcmtzOwoK)</sub>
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
Hotspot: .*
```
### wifiGetScanResultsRecv <sub>[try it](tryit://d2lmaUdldFNjYW5SZXN1bHRzUmVjdgo=__ZnVuY3Rpb24gd2lmaUdldFNjYW5SZXN1bHRzUmVjdigpIHsKICAgICBzc2lkPSIkMSI7YnNzaWQ9IiQyIjtjYXBhYmlsaXRpZXM9IiQzIjsKICAgICBmcmVxdWVuY3k9IiQ0IjtsZXZlbD0iJDUiOwogICAgIHRpbWVzdGFtcD0iJDYiOyAjIGVtcHR5IGlmIEFQSSA8IDE3CiAgICAgIyMgZW1wdHkgaWYgQVBJIDwgMjMKICAgICAgIGNlbnRlckZyZXEwPSIkNyI7Y2VudGVyRnJlcTE9IiQ4IjtjaGFubmVsV2lkdGg9IiQ5IjsKICAgICAjIwogICAgIGVjaG8gIldpZmkgQVAgZm91bmQgOiBzc2lkPSRzc2lkLGJzc2lkPSRic3NpZCxjYXBhYmlsaXRpZXM9JGNhcGFiaWxpdGllcyxmcmVxdWVuY3k9JGZyZXF1ZW5jeSxsZXZlbD0kbGV2ZWwsdGltZXN0YW1wPSR0aW1lc3RhbXAsY2VudGVyRnJlcTA9JGNlbnRlckZyZXEwLGNlbnRlckZyZXExPSRjZW50ZXJGcmVxMSxjaGFubmVsV2lkdGg9JGNoYW5uZWxXaWR0aCI7Cn0Kd2lmaSBnZXRTY2FuUmVzdWx0czsKCg==)</sub>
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
### LocalOnlyHotspotCallback <sub>[try it](tryit://TG9jYWxPbmx5SG90c3BvdENhbGxiYWNrCg==__ZnVuY3Rpb24gTG9jYWxPbmx5SG90c3BvdENhbGxiYWNrKCkgewogICAgdHlwZT0iJDEiOwogICAgb3B0aW9ubmFsPSIkMiI7CiAgICBlY2hvICIkdHlwZSAkb3B0aW9ubmFsIjsKfQp3aWZpIHN0YXJ0TG9jYWxPbmx5SG90c3BvdDsKCg==)</sub>
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager.LocalOnlyHotspotCallback#LocalOnlyHotspotCallback())  
```bash
function LocalOnlyHotspotCallback() {
    type="$1";
    optionnal="$2";
    echo "$type $optionnal";
}
wifi startLocalOnlyHotspot;
```
```bash
stopped
started
failed ERROR_TETHERING_DISALLOWED
failed ERROR_GENERIC
failed ERROR_INCOMPATIBLE_MODE
failed ERROR_NO_CHANNEL
```
### getSoftApConfiguration <sub>[try it](tryit://Z2V0U29mdEFwQ29uZmlndXJhdGlvbgo=__d2lmaSBzdGFydExvY2FsT25seUhvdHNwb3QKd2lmaSBnZXRTb2Z0QXBDb25maWd1cmF0aW9uOwoK)</sub>
Android API level : 26+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager.LocalOnlyHotspotReservation#getSoftApConfiguration())  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager.LocalOnlyHotspotReservation#getWifiConfiguration())  
```bash
wifi startLocalOnlyHotspot
wifi getSoftApConfiguration;
```
```bash
AndroidShare_1000 false mymdp SECURITY_TYPE_WPA3_SAE_TRANSITION 02:00:00:00:00:00
AndroidShare_1000 true  mymdp SECURITY_TYPE_WPA3_SAE_TRANSITION 02:00:00:00:00:00
AndroidShare_1000 false mymdp
```
### stopLocalOnlyHotspot <sub>[try it](tryit://c3RvcExvY2FsT25seUhvdHNwb3QK__d2lmaSBzdG9wTG9jYWxPbmx5SG90c3BvdDsKCg==)</sub>
Android API level : 26+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager.LocalOnlyHotspotReservation#close())  
```bash
wifi stopLocalOnlyHotspot;
```
```bash
true
false
```
### startLocalOnlyHotspot <sub>[try it](tryit://c3RhcnRMb2NhbE9ubHlIb3RzcG90Cg==__d2lmaSBzdGFydExvY2FsT25seUhvdHNwb3QKCg==)</sub>
Android API level : 26+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#startLocalOnlyHotspot(android.net.wifi.WifiManager.LocalOnlyHotspotCallback,%20android.os.Handler))  
```bash
wifi startLocalOnlyHotspot
```
### startScan <sub>[try it](tryit://c3RhcnRTY2FuCg==__d2lmaSBzdGFydFNjYW4KCg==)</sub>
On SDK 28 and later the scan is trigger by indirect way rather than startScan  
Android API level : 1+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#startScan())  
```bash
wifi startScan
```
### getConfiguredNetworks <sub>[try it](tryit://Z2V0Q29uZmlndXJlZE5ldHdvcmtzCg==__d2lmaSBnZXRDb25maWd1cmVkTmV0d29ya3M7Cgo=)</sub>
Android API level : 1-28  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#getConfiguredNetworks())  
```bash
wifi getConfiguredNetworks;
```
### addNetwork <sub>[try it](tryit://YWRkTmV0d29yawo=__d2lmaSBhZGROZXR3b3JrICJ0ZXN0bmV0IiAicGFzc3dvcmQiOwp3aWZpIGFkZE5ldHdvcmsgInRlc3RuZXQyIjsKCg==)</sub>
Android API level : 1+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#addNetwork(android.net.wifi.WifiConfiguration))  
```bash
wifi addNetwork "testnet" "password";
wifi addNetwork "testnet2";
```
### activate <sub>[try it](tryit://YWN0aXZhdGUK__d2lmaSBhY3RpdmF0ZSB0cnVlIDsKc2xlZXAgNTsKd2lmaSBhY3RpdmF0ZSBmYWxzZSA7Cgo=)</sub>
Android API level : 1-28  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#setWifiEnabled(boolean))  
```bash
wifi activate true ;
sleep 5;
wifi activate false ;
```
### getScanResults <sub>[try it](tryit://Z2V0U2NhblJlc3VsdHMK__d2lmaSBnZXRTY2FuUmVzdWx0cyA7Cgo=)</sub>
Android API level : 1+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#getScanResults())  
```bash
wifi getScanResults ;
```
### isEnabled <sub>[try it](tryit://aXNFbmFibGVkCg==__d2lmaSBpc0VuYWJsZWQ7Cgo=)</sub>
Android API level : 1+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isWifiEnabled())  
```bash
wifi isEnabled;
```
```bash
true
false
```
### getState <sub>[try it](tryit://Z2V0U3RhdGUK__d2lmaSBnZXRTdGF0ZTsKCg==)</sub>
Android API level : 1+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#getWifiState())  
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
### getMaxSignalLevel <sub>[try it](tryit://Z2V0TWF4U2lnbmFsTGV2ZWwK__d2lmaSBnZXRNYXhTaWduYWxMZXZlbDsKCg==)</sub>
Android API level : 30+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#getMaxSignalLevel())  
```bash
wifi getMaxSignalLevel;
```
### calculateSignalLevel <sub>[try it](tryit://Y2FsY3VsYXRlU2lnbmFsTGV2ZWwK__d2lmaSBjYWxjdWxhdGVTaWduYWxMZXZlbCAtNjA7Cgo=)</sub>
Android API level : 30+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#calculateSignalLevel(int))  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#calculateSignalLevel(int,%20int))  
```bash
wifi calculateSignalLevel -60;
```
### compareSignalLevel <sub>[try it](tryit://Y29tcGFyZVNpZ25hbExldmVsCg==__d2lmaSBjb21wYXJlU2lnbmFsTGV2ZWwgLTYwIC02NTsKCg==)</sub>
Android API level : 1+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#compareSignalLevel(int,%20int))  
```bash
wifi compareSignalLevel -60 -65;
```
```bash
Returns <0 if the first signal is weaker than the second signal, 0 if the two signals have the same strength, and >0 if the first signal is stronger than the second signal.
```
### is5GHzBandSupported <sub>[try it](tryit://aXM1R0h6QmFuZFN1cHBvcnRlZAo=__d2lmaSBpczVHSHpCYW5kU3VwcG9ydGVkOwoK)</sub>
Android API level : 21+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#is5GHzBandSupported())  
```bash
wifi is5GHzBandSupported;
```
```bash
true
false
```
### is6GHzBandSupported <sub>[try it](tryit://aXM2R0h6QmFuZFN1cHBvcnRlZAo=__d2lmaSBpczZHSHpCYW5kU3VwcG9ydGVkOwoK)</sub>
Android API level : 30+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#is6GHzBandSupported())  
```bash
wifi is6GHzBandSupported;
```
```bash
true
false
```
### isAutoWakeupEnabled <sub>[try it](tryit://aXNBdXRvV2FrZXVwRW5hYmxlZAo=__d2lmaSBpc0F1dG9XYWtldXBFbmFibGVkOwoK)</sub>
Android API level : 30+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isAutoWakeupEnabled())  
```bash
wifi isAutoWakeupEnabled;
```
```bash
true
false
```
### isDeviceToApRttSupported <sub>[try it](tryit://aXNEZXZpY2VUb0FwUnR0U3VwcG9ydGVkCg==__d2lmaSBpc0RldmljZVRvQXBSdHRTdXBwb3J0ZWQKCg==)</sub>
Android API level : 21+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isDeviceToApRttSupported())  
```bash
wifi isDeviceToApRttSupported
```
```bash
true
false
```
### isEasyConnectSupported <sub>[try it](tryit://aXNFYXN5Q29ubmVjdFN1cHBvcnRlZAo=__d2lmaSBpc0Vhc3lDb25uZWN0U3VwcG9ydGVkCgo=)</sub>
Android API level : 29+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isEasyConnectSupported())  
```bash
wifi isEasyConnectSupported
```
```bash
true
false
```
### isEnhancedOpenSupported <sub>[try it](tryit://aXNFbmhhbmNlZE9wZW5TdXBwb3J0ZWQK__d2lmaSBpc0VuaGFuY2VkT3BlblN1cHBvcnRlZAoK)</sub>
Android API level : 29+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isEnhancedOpenSupported())  
```bash
wifi isEnhancedOpenSupported
```
```bash
true
false
```
### isEnhancedPowerReportingSupported <sub>[try it](tryit://aXNFbmhhbmNlZFBvd2VyUmVwb3J0aW5nU3VwcG9ydGVkCg==__d2lmaSBpc0VuaGFuY2VkUG93ZXJSZXBvcnRpbmdTdXBwb3J0ZWQKCg==)</sub>
Android API level : 21+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isEnhancedPowerReportingSupported())  
```bash
wifi isEnhancedPowerReportingSupported
```
```bash
true
false
```
### isP2pSupported <sub>[try it](tryit://aXNQMnBTdXBwb3J0ZWQK__d2lmaSBpc1AycFN1cHBvcnRlZAoK)</sub>
Android API level : 21+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isP2pSupported())  
```bash
wifi isP2pSupported
```
```bash
true
false
```
### isPreferredNetworkOffloadSupported <sub>[try it](tryit://aXNQcmVmZXJyZWROZXR3b3JrT2ZmbG9hZFN1cHBvcnRlZAo=__d2lmaSBpc1ByZWZlcnJlZE5ldHdvcmtPZmZsb2FkU3VwcG9ydGVkCgo=)</sub>
Android API level : 21+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isPreferredNetworkOffloadSupported())  
```bash
wifi isPreferredNetworkOffloadSupported
```
```bash
true
false
```
### isScanAlwaysAvailable <sub>[try it](tryit://aXNTY2FuQWx3YXlzQXZhaWxhYmxlCg==__d2lmaSBpc1NjYW5BbHdheXNBdmFpbGFibGUKCg==)</sub>
Android API level : 18-28  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isScanAlwaysAvailable())  
```bash
wifi isScanAlwaysAvailable
```
```bash
true
false
```
### isStaApConcurrencySupported <sub>[try it](tryit://aXNTdGFBcENvbmN1cnJlbmN5U3VwcG9ydGVkCg==__d2lmaSBpc1N0YUFwQ29uY3VycmVuY3lTdXBwb3J0ZWQKCg==)</sub>
Android API level : 30+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isStaApConcurrencySupported())  
```bash
wifi isStaApConcurrencySupported
```
```bash
true
false
```
### isScanThrottleEnabled <sub>[try it](tryit://aXNTY2FuVGhyb3R0bGVFbmFibGVkCg==__d2lmaSBpc1NjYW5UaHJvdHRsZUVuYWJsZWQKCg==)</sub>
Android API level : 30+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isScanThrottleEnabled())  
```bash
wifi isScanThrottleEnabled
```
```bash
true
false
```
### isTdlsSupported <sub>[try it](tryit://aXNUZGxzU3VwcG9ydGVkCg==__d2lmaSBpc1RkbHNTdXBwb3J0ZWQKCg==)</sub>
Android API level : 21+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isTdlsSupported())  
```bash
wifi isTdlsSupported
```
```bash
true
false
```
### isWapiSupported <sub>[try it](tryit://aXNXYXBpU3VwcG9ydGVkCg==__d2lmaSBpc1dhcGlTdXBwb3J0ZWQKCg==)</sub>
Android API level : 30+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isWapiSupported())  
```bash
wifi isWapiSupported
```
```bash
true
false
```
### isStandardSupported <sub>[try it](tryit://aXNTdGFuZGFyZFN1cHBvcnRlZAo=__d2lmaSBpc1N0YW5kYXJkU3VwcG9ydGVkIHVua25vdwp3aWZpIGlzU3RhbmRhcmRTdXBwb3J0ZWQgbGVnYWN5CndpZmkgaXNTdGFuZGFyZFN1cHBvcnRlZCAxMW4Kd2lmaSBpc1N0YW5kYXJkU3VwcG9ydGVkIDExYWMKd2lmaSBpc1N0YW5kYXJkU3VwcG9ydGVkIDExYXgKCg==)</sub>
Android API level : 30+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isStandardSupported())  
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
### isWpa3SaeSupported <sub>[try it](tryit://aXNXcGEzU2FlU3VwcG9ydGVkCg==__d2lmaSBpc1dwYTNTYWVTdXBwb3J0ZWQKCg==)</sub>
Android API level : 29+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#isWpa3SaeSupported())  
```bash
wifi isWpa3SaeSupported
```
```bash
true
false
```
### isWpa3SuiteBSupported <sub>[try it](tryit://aXNXcGEzU3VpdGVCU3VwcG9ydGVkCg==__d2lmaSBpc1dwYTNTdWl0ZUJTdXBwb3J0ZWQKCg==)</sub>
Android API level : 29+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#createWifiLock(int,%20java.lang.String))  
```bash
wifi isWpa3SuiteBSupported
```
```bash
true
false
```
### wakeLockAcquire <sub>[try it](tryit://d2FrZUxvY2tBY3F1aXJlCg==__d2lmaSB3YWtlTG9ja0FjcXVpcmUKCg==)</sub>
Android API level : 1+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager.WifiLock#acquire())  
```bash
wifi wakeLockAcquire
```
### wakeLockRelease <sub>[try it](tryit://d2FrZUxvY2tSZWxlYXNlCg==__d2lmaSB3YWtlTG9ja1JlbGVhc2UKCg==)</sub>
Android API level : 1+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager.WifiLock#release())  
```bash
wifi wakeLockRelease
```
### wakeLockIsHeld <sub>[try it](tryit://d2FrZUxvY2tJc0hlbGQK__d2lmaSB3YWtlTG9ja0lzSGVsZAoK)</sub>
Android API level : 1+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager.WifiLock#isHeld())  
```bash
wifi wakeLockIsHeld
```
```bash
true
false
```
### setTdlsEnabled <sub>[try it](tryit://c2V0VGRsc0VuYWJsZWQK__d2lmaSBzZXRUZGxzRW5hYmxlZCAiMDI6MDA6MDA6MDA6MDA6MDAiIHRydWU7CndpZmkgc2V0VGRsc0VuYWJsZWQgIjAyOjAwOjAwOjAwOjAwOjAwIiBmYWxzZTsKd2lmaSBzZXRUZGxzRW5hYmxlZCAiMTI3LjAuMC4xIiBmYWxzZTsKd2lmaSBzZXRUZGxzRW5hYmxlZCAiMTI3LjAuMC4xIiB0cnVlOwoK)</sub>
Android API level : 19+  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#setTdlsEnabled(java.net.InetAddress,%20boolean))  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#setTdlsEnabledWithMacAddress(java.lang.String,%20boolean))  
```bash
wifi setTdlsEnabled "02:00:00:00:00:00" true;
wifi setTdlsEnabled "02:00:00:00:00:00" false;
wifi setTdlsEnabled "127.0.0.1" false;
wifi setTdlsEnabled "127.0.0.1" true;
```
### getConnectionInfo <sub>[try it](tryit://Z2V0Q29ubmVjdGlvbkluZm8K__d2lmaSBnZXRDb25uZWN0aW9uSW5mbzsKCg==)</sub>
Android API level : 1-30  
Implementation [here](https://developer.android.com/reference/android/net/wifi/WifiManager#getConnectionInfo())  
```bash
wifi getConnectionInfo;
```
```bash
#ssid bssid hidden mac rssi frequency passpfn getRxLinkSpeedMbps getTxLinkSpeedMbps getWifiStandard
testnet 02:00:00:00:00:00 false 02:00:00:00:00:00 5 2412 test 2.1 0.5 11n
```

