Complete configuration parameters / values for the Arribada Horizon V4 kit, firmware version RC 10.1, Horizon Tools 2.0.1

| Command | Description |
| --- | --- |
| **system** | System parameters |
| version | Set a version number of the configuration file for your own purposes / records |
| deviceName | Set a name for your tag |
| **gps** | GPS parameters |
|lastKnownPosition |Last known GPS location recorded with date and time (read-only) |
|accuracyHorizontal |Number (read-only) |
|accuracyVertical |Number (read-only) |
|height |Number (read-only) |
|iTOW |Number (read-only) |
|latitude |Number (read-only) |
|longitude |Number (read-only) |
|day |Number (read-only) |
|month |Number (read-only) |
|year |Number (read-only) |
|hours |Number (read-only) |
|minutes |Number (read-only) |
|seconds |Number (read-only) |
|logPositionEnable |Log GPS positions in the main system log file (boolean) |
|logTTFFEnable |Log GPS TimeToFirstFix values in the main system log file (boolean) |
|logDebugEnable |Log GPS debug events in the main system log file (boolean) |
|maximumAcquisitionTime |The maximum number of seconds that should be spent trying to aquire a GPS fix. 0=infinite) |
|scheduledAcquisitionInterval |GPS scheduling period in seconds, i.e the number of seconds between each fix attempt. 0=continuous |
|scheduledAcquisitionNoFixTimeout |The number of seconds to time out and stop trying to aquire a fix when scheduled. 0=indefinite |
|testFixHoldTime |The hold period in seconds when running a test GPS fix before shutting down. 0=disabled |
|maxFixes |The maximum number of GPS fixes to aquire after the first successful fix. 0=unlimited. NOTE: This field has no effect when processing the test fixhold time. |
|mode | "SWITCH_TRIGGERED", "SCHEDULED", "HYBRID", "ONE_SHOT" |
|**rtc** | Real time clock |
|syncToGPS | boolean |
|dateTime | string, e.g., "Wed, 21 Feb 2020 16:17:13 GMT (read only)
|**logging** |    |
|enable | boolean, enable or disable logging in general |
|bytesWritten | Number (read-only) |
|fileSize | Number (read-only) |

