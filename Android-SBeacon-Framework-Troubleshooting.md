# Troubleshooting

Common issues and solutions when working with the SBeacon SDK.

---

## Connection Issues

### Beacon Not Found During Scan

**Symptoms:**
- `startBeaconsScan()` doesn't find any beacons
- Beacon appears in other BLE apps but not in your app

**Solutions:**

1. **Check Bluetooth permissions**
```kotlin
// Required permissions for Android 12+
<uses-permission android:name="android.permission.BLUETOOTH_SCAN" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
<uses-permission android:name="android.permission.BLUETOOTH_ADVERTISE" />

// Required for Android 11 and below
<uses-permission android:name="android.permission.BLUETOOTH" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

2. **Verify runtime permissions are granted**
```kotlin
if (ContextCompat.checkSelfPermission(context, Manifest.permission.BLUETOOTH_SCAN)
    != PackageManager.PERMISSION_GRANTED) {
    // Request permission
}
```

3. **Ensure Bluetooth is enabled**
```kotlin
val bluetoothAdapter = BluetoothAdapter.getDefaultAdapter()
if (!bluetoothAdapter.isEnabled) {
    // Prompt user to enable Bluetooth
}
```

4. **Check beacon battery** - Low battery may reduce advertisement range

5. **Restart scanning**
```kotlin
bleManager.stopBeaconsScan()
delay(1000)
bleManager.startBeaconsScan()
```

---

### Connection Drops Frequently

**Symptoms:**
- `MyCarNotDetected` events fire unexpectedly
- Connection unstable

**Solutions:**

1. **Reduce distance between phone and beacon** - Stay within 10 meters

2. **Check for interference** - Move away from WiFi routers, microwaves, other BLE devices

3. **Verify foreground service is running**
```kotlin
bleManager.startForegroundBluetoothService()
```

4. **Check battery optimization** - Disable for your app in device settings

5. **Update beacon firmware** - Older firmware may have connectivity issues

---

### Pairing Fails

**Symptoms:**
- `pairBeacon()` returns `false`
- Beacon connects but doesn't stay paired

**Solutions:**

1. **Ensure beacon is in pairing mode** - Some beacons require button press

2. **Verify subscription ID**
```kotlin
val success = bleManager.pairBeacon(
    beacon = beacon,
    subscriptionId = validSubscriptionId,  // Must be valid
    subscriptionUnitSerialNumber = "UNIT001"
)
```

3. **Unpair and retry**
```kotlin
lifecycleScope.launch {
    bleManager.unpairBeacon(beacon)
    delay(2000)
    bleManager.pairBeacon(beacon, subscriptionId, serialNumber)
}
```

4. **Clear Android Bluetooth cache**
   - Go to Settings > Apps > Bluetooth > Storage > Clear Cache
   - Or toggle Bluetooth off/on

---

## Trip Detection Issues

### Trip Not Starting

**Symptoms:**
- Vehicle is moving but `TripStatus.START` never fires
- `TripStatus` stays at `IDLE`

**Solutions:**

1. **Verify beacon is connected**
```kotlin
if (!bleManager.isBeaconConnected(beacon)) {
    Log.w("Trip", "Beacon not connected")
}
```

2. **Check beacon is calibrated**
```kotlin
val beacon = bleManager.getBeacon(macAddress)
if (beacon?.isCalibrated != true) {
    bleManager.requestAccelerometerCalibration(macAddress)
}
```

3. **Request trip information to check status**
```kotlin
bleManager.requestTripInformation(beaconMac)
```

4. **Ensure sufficient movement** - Brief stops at traffic lights shouldn't end trip

---

### Trip Not Ending

**Symptoms:**
- Vehicle stopped but trip remains `ACTIVE`
- `TripStatus.END` never fires

**Solutions:**

1. **Wait for timeout** - Trip typically ends after 5 minutes of no movement

2. **Check beacon connection** - Lost connection may prevent trip end detection

3. **Verify beacon hasn't moved** - Any vibration resets the idle timer

---

## Driving Behavior Issues

### No Events Detected

**Symptoms:**
- Driving aggressively but no `RealTimeDrivingBehaviorEvent` fires
- `DrivingBehaviorEventsReceived` returns empty list

**Solutions:**

1. **Verify feature is enabled**
```kotlin
bleManager.enableDrivingBehavior(beaconMac)
```

2. **Check calibration**
```kotlin
bleManager.requestAccelerometerConfig(beaconMac)
// Ensure isCalibrated = true
```

3. **Lower thresholds for testing**
```kotlin
bleManager.configureDrivingBehaviorThresholds(
    beaconMac = beaconMac,
    corneringThreshold = 200,   // Very sensitive
    brakingThreshold = 150,     // Very sensitive
    accelerationThreshold = 100, // Very sensitive
    durationThreshold = 200      // Short duration
)
```

4. **Register events receiver before requesting data**
```kotlin
// CORRECT - register in onResume
override fun onResume() {
    super.onResume()
    IBFHelper.registerEventsReceiver(requireContext(), eventsReceiver)
    bleManager.startBeaconsScan()
}

// WRONG - register too late
override fun onResume() {
    super.onResume()
    bleManager.startBeaconsScan()
    IBFHelper.registerEventsReceiver(requireContext(), eventsReceiver)  // Too late!
}
```

---

### Too Many False Positives

**Symptoms:**
- Events triggered by normal driving
- Rough roads trigger events

**Solutions:**

1. **Increase thresholds**
```kotlin
bleManager.configureDrivingBehaviorThresholds(
    beaconMac = beaconMac,
    corneringThreshold = 600,     // Less sensitive
    brakingThreshold = 500,       // Less sensitive
    accelerationThreshold = 400,  // Less sensitive
    durationThreshold = 800       // Longer duration required
)
```

2. **Ensure both filters are enabled**
```kotlin
val config = DrivingBehaviorConfig(
    enabled = true,
    highPassFilterEnabled = true,  // Removes gravity
    lowPassFilterEnabled = true,   // Smooths bumps
    // ... thresholds
)
bleManager.writeDrivingBehaviorConfig(beaconMac, config)
```

3. **Recalibrate beacon** - Position may have shifted

---

### Events Not Clearing

**Symptoms:**
- `clearAllDrivingBehaviorEvents()` called but events still returned
- Same events retrieved repeatedly

**Solutions:**

1. **Wait for confirmation event**
```kotlin
private val eventsReceiver = object : IBFHelper.EventsReceiver() {
    override fun onDrivingBehaviorEventsClearConfirmed(
        beaconMac: String,
        clearedIndex: Int
    ) {
        if (clearedIndex == 0xFF) {
            Log.d("DB", "All events confirmed cleared")
        }
    }
}

bleManager.clearAllDrivingBehaviorEvents(beaconMac)
```

2. **Verify beacon is connected** - Clear command requires active connection

3. **Check event index** - Clear specific index if all clear fails
```kotlin
bleManager.clearDrivingBehaviorEvent(beaconMac, index = 0)
```

---

## Calibration Issues

### Calibration Not Completing

**Symptoms:**
- `requestAccelerometerCalibration()` called but no completion event
- Beacon remains uncalibrated

**Solutions:**

1. **Ensure vehicle is stationary** - Any movement aborts calibration

2. **Wait longer** - Calibration can take several seconds

3. **Check connection stability** - Disconnection interrupts calibration

4. **Verify receiver is registered before starting**
```kotlin
private val eventsReceiver = object : IBFHelper.EventsReceiver() {
    override fun onAutoCalibrationReceived(mac: String) {
        Log.d("Cal", "Success!")
    }
}

// Register in onResume
override fun onResume() {
    super.onResume()
    IBFHelper.registerEventsReceiver(requireContext(), eventsReceiver)
}

// Then start calibration
bleManager.requestAccelerometerCalibration(beaconMac)
```

---

### Inaccurate Readings After Calibration

**Symptoms:**
- Events triggered incorrectly
- Axis data seems wrong

**Solutions:**

1. **Recalibrate on level surface** - Parking on slope affects baseline

2. **Check beacon mounting** - Must be firmly attached

3. **Verify beacon orientation hasn't changed** - Any rotation requires recalibration

---

## Event Handling Issues

### Events Not Received

**Symptoms:**
- Called request methods but no events arrive
- EventsReceiver callbacks never execute

**Solutions:**

1. **Register receiver before requesting**
```kotlin
// Register first
override fun onResume() {
    super.onResume()
    IBFHelper.registerEventsReceiver(requireContext(), eventsReceiver)
}

// Then request
bleManager.requestDrivingBehaviorEvents(beaconMac)
```

2. **Use correct lifecycle methods**
```kotlin
// Fragment - use onResume/onPause
override fun onResume() {
    super.onResume()
    IBFHelper.registerEventsReceiver(requireContext(), eventsReceiver)
}

override fun onPause() {
    super.onPause()
    IBFHelper.unregisterEventsReceiver(requireContext(), eventsReceiver)
}
```

3. **Check receiver is not null**
```kotlin
if (lifecycleScope.isActive) {
    bleManager.requestDrivingBehaviorEvents(beaconMac)
}
```

---

### Duplicate Events

**Symptoms:**
- Same event received multiple times
- Event handlers run repeatedly

**Solutions:**

1. **Register only in lifecycle methods**
```kotlin
// CORRECT - register/unregister with lifecycle
override fun onResume() {
    super.onResume()
    IBFHelper.registerEventsReceiver(requireContext(), eventsReceiver)
}

override fun onPause() {
    super.onPause()
    IBFHelper.unregisterEventsReceiver(requireContext(), eventsReceiver)
}

// WRONG - registering multiple times
fun onViewCreated() {
    IBFHelper.registerEventsReceiver(requireContext(), eventsReceiver)  // Don't do this here
}
```

2. **Deduplicate by event ID**
```kotlin
private val processedEvents = mutableSetOf<String>()

private fun handleEvent(event: DrivingBehaviorEvent) {
    val id = "${event.beaconMacAddress}_${event.recordIndex}"
    if (processedEvents.add(id)) {
        // Process (first time only)
    }
}
```

---

## Service Issues

### Service Stops in Background

**Symptoms:**
- App works in foreground but stops tracking in background
- Events stop arriving when app is minimized

**Solutions:**

1. **Ensure foreground service is running**
```kotlin
bleManager.startForegroundBluetoothService()
```

2. **Disable battery optimization** for your app

3. **Add foreground service type** in manifest (Android 14+)
```xml
<service
    android:name=".BluetoothService"
    android:foregroundServiceType="connectedDevice" />
```

4. **Keep notification visible** - Required for foreground services

---

### Service Crashes

**Symptoms:**
- App crashes on startup
- "Service not registered" errors

**Solutions:**

1. **Initialize in Application.onCreate()**
```kotlin
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        // Initialize SDK here
    }
}
```

2. **Handle Bluetooth not available**
```kotlin
if (BluetoothAdapter.getDefaultAdapter() == null) {
    // Device doesn't support Bluetooth
    return
}
```

3. **Check for null context**
```kotlin
val bleManager = BLEManager.retrieveInstance(applicationContext)  // Use applicationContext
```

---

## Debug Logging

Enable detailed logging for troubleshooting:

```kotlin
// Enable Timber logging (if using Timber)
Timber.plant(Timber.DebugTree())

// SDK uses Timber internally for logging
// Look for tags: "BLEManager", "SBeaconManager", "SBeaconCharacteristicsUtils"
```

Filter logcat:
```
adb logcat -s BLEManager SBeaconManager SBeaconCharacteristicsUtils
```

---

## Getting Help

If issues persist:

1. **Check SDK version** - Ensure using latest release
2. **Update beacon firmware** - Use `runFirmwareUpdate()`
3. **Collect logs** - Filter by SDK tags
4. **Report issue** - Include device model, Android version, SDK version, and logs

**Support:**
- GitHub Issues: [BLE Framework SDK Issues](https://github.com/scopetech/BLEFramework-Android/issues)
- Email: support@scopetechnology.com

---

## Related Pages

- [Installation](Android-SBeacon-Framework-Installation) - SDK setup and permissions
- [Initialization](Android-SBeacon-Framework-Initialization) - Proper SDK initialization
- [Calibration](Android-SBeacon-Framework-Calibration) - Calibration procedures
- [Event Handling](Android-SBeacon-Framework-Event-Handling) - Event subscription patterns