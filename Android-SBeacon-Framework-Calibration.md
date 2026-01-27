# Accelerometer Calibration

Calibration ensures accurate driving behavior detection by establishing a baseline reference for the beacon's accelerometer. This is a **required step** before using driving behavior features.

---

## Why Calibration Matters

The SBeacon's accelerometer measures G-forces in three axes. Without calibration:
- Gravity may be incorrectly attributed to movement
- Event detection thresholds will be inaccurate
- False positives/negatives will occur

Calibration establishes:
- The orientation of the beacon in the vehicle
- The baseline gravity vector
- Proper axis mapping for driving events

---

## Prerequisites

Before calibrating:

1. **Beacon must be paired** - See [Beacon Pairing](Beacon-Pairing.md)
2. **Beacon must be connected** - Ensure active BLE connection
3. **Vehicle must be stationary** - Park on a level surface
4. **Beacon must be mounted** - Install in final position

---

## Calibration Process

### Step 1: Check Current Calibration Status

```kotlin
val bleManager = BLEManager.retrieveInstance(context)

// Request calibration state
bleManager.requestAccelerometerConfig(beaconMac)

// Handle response via EventsReceiver
private val eventsReceiver = object : IBFHelper.EventsReceiver() {
    override fun onUpdateBeaconCalibrationStateReceived(mac: String, isCalibrated: Boolean) {
        if (isCalibrated) {
            Log.d("Calibration", "Beacon is already calibrated")
        } else {
            Log.d("Calibration", "Beacon needs calibration")
        }
    }
}

// Register in onResume
override fun onResume() {
    super.onResume()
    IBFHelper.registerEventsReceiver(requireContext(), eventsReceiver)
}
```

You can also check the beacon's local state:

```kotlin
lifecycleScope.launch {
    val beacon = bleManager.getBeacon(beaconMac)
    val isCalibrated = beacon?.isCalibrated ?: false
    Log.d("Calibration", "Local state: calibrated = $isCalibrated")
}
```

### Step 2: Start Calibration

```kotlin
// Ensure vehicle is stationary and beacon is in final position
bleManager.requestAccelerometerCalibration(beaconMac)
```

The calibration process:
1. Enables the rotation bit (internal prerequisite)
2. Waits 500ms for command completion
3. Initiates auto-calibration
4. Beacon measures baseline accelerometer values
5. Stores calibration data in flash memory

### Step 3: Handle Completion

```kotlin
private val eventsReceiver = object : IBFHelper.EventsReceiver() {
    override fun onAutoCalibrationReceived(mac: String) {
        Log.d("Calibration", "Calibration successful for $mac")
        // Beacon is now ready for driving behavior detection
    }
}
```

---

## Resetting Calibration

If the beacon position changes or calibration seems incorrect:

```kotlin
// This is an internal method - typically not exposed via BLEManager
// Contact support if recalibration is needed after initial setup
```

After reset, the beacon's `isCalibrated` flag will be set to `false`, and you must perform calibration again.

---

## Calibration States

| State | Description |
|-------|-------------|
| **Not Calibrated** | `isCalibrated = false` - Calibration required |
| **Calibrated** | `isCalibrated = true` - Ready for use |

The calibration state is:
- Stored in the beacon's flash memory (persists across power cycles)
- Cached locally in the app's database
- Updated automatically when calibration completes or resets

---

## Best Practices

### Before Calibration

1. **Park on level ground** - Avoid slopes or uneven surfaces
2. **Stop the engine** - Minimize vibration
3. **Mount the beacon firmly** - Loose mounting affects accuracy
4. **Wait for settling** - Allow the beacon to stabilize after mounting

### Beacon Placement

For optimal driving behavior detection:

| Placement | Pros | Cons |
|-----------|------|------|
| Behind rearview mirror | Protected, stable | May block driver view |
| On dashboard | Easy access | Sun exposure |
| In glovebox | Protected | May muffle signals |
| OBD port area | Near center | Access limitations |

**Recommended:** Behind the rearview mirror or in the OBD port area for best accelerometer readings.

### After Calibration

1. **Verify with a test drive** - Confirm events are detected correctly
2. **Check threshold sensitivity** - Adjust if too many/few events
3. **Recalibrate if moved** - Any position change requires recalibration

---

## Troubleshooting

### Calibration Not Starting

**Problem:** `requestAccelerometerCalibration` doesn't respond

**Solutions:**
1. Verify beacon is connected (`isBeaconConnected(beacon)`)
2. Check Bluetooth permissions are granted
3. Ensure beacon firmware is up to date
4. Try disconnecting and reconnecting

### Calibration Fails Silently

**Problem:** No completion event received

**Solutions:**
1. Ensure vehicle is completely stationary
2. Check for excessive vibration (engine running, nearby traffic)
3. Wait longer (calibration can take several seconds)
4. Verify event subscription is active before starting calibration

### Inaccurate Detection After Calibration

**Problem:** False positives or missed events

**Solutions:**
1. Recalibrate with vehicle on level surface
2. Check if beacon has moved since calibration
3. Verify beacon is firmly mounted (no wobble)
4. Adjust detection thresholds (see [Driving Behavior](Driving-Behavior.md))

### `isCalibrated` Shows False After Calibration

**Problem:** State not updating

**Solutions:**
1. Request calibration state explicitly: `requestAccelerometerConfig(beaconMac)`
2. Check local database sync
3. Verify completion event was received

---

## Complete Example

```kotlin
class CalibrationFragment : Fragment() {

    private val bleManager by lazy { BLEManager.retrieveInstance(requireContext()) }
    private var beaconMac: String? = null

    sealed class CalibrationState {
        object Unknown : CalibrationState()
        object NotCalibrated : CalibrationState()
        object InProgress : CalibrationState()
        object Calibrated : CalibrationState()
    }

    private var calibrationState: CalibrationState = CalibrationState.Unknown
        set(value) {
            field = value
            updateUI(value)
        }

    private val eventsReceiver = object : IBFHelper.EventsReceiver() {
        override fun onUpdateBeaconCalibrationStateReceived(
            mac: String,
            isCalibrated: Boolean
        ) {
            if (mac == beaconMac) {
                calibrationState = if (isCalibrated) {
                    CalibrationState.Calibrated
                } else {
                    CalibrationState.NotCalibrated
                }
            }
        }

        override fun onAutoCalibrationReceived(mac: String) {
            if (mac == beaconMac) {
                calibrationState = CalibrationState.Calibrated
            }
        }
    }

    override fun onResume() {
        super.onResume()
        IBFHelper.registerEventsReceiver(requireContext(), eventsReceiver)
        checkCalibrationStatus()
    }

    override fun onPause() {
        super.onPause()
        IBFHelper.unregisterEventsReceiver(requireContext(), eventsReceiver)
    }

    fun checkCalibrationStatus() {
        calibrationState = CalibrationState.Unknown
        beaconMac?.let { bleManager.requestAccelerometerConfig(it) }
    }

    fun startCalibration() {
        calibrationState = CalibrationState.InProgress
        beaconMac?.let { bleManager.requestAccelerometerCalibration(it) }
    }

    private fun updateUI(state: CalibrationState) {
        // Update your UI based on state
    }
}
```

### UI Integration

```kotlin
@Composable
fun CalibrationScreen(
    calibrationManager: CalibrationManager,
    beaconMac: String
) {
    val state by calibrationManager.calibrationState.collectAsState()

    Column(modifier = Modifier.padding(16.dp)) {
        Text("Calibration Status", style = MaterialTheme.typography.h6)

        when (state) {
            is CalibrationState.Unknown -> {
                Text("Checking calibration status...")
                LaunchedEffect(beaconMac) {
                    calibrationManager.checkCalibrationStatus(beaconMac)
                }
            }
            is CalibrationState.NotCalibrated -> {
                Text("Beacon needs calibration")
                Text("1. Park on level ground")
                Text("2. Turn off engine")
                Text("3. Ensure beacon is mounted")
                Button(onClick = { calibrationManager.startCalibration(beaconMac) }) {
                    Text("Start Calibration")
                }
            }
            is CalibrationState.InProgress -> {
                CircularProgressIndicator()
                Text("Calibrating... Keep vehicle stationary")
            }
            is CalibrationState.Calibrated -> {
                Icon(Icons.Default.Check, "Calibrated", tint = Color.Green)
                Text("Beacon is calibrated and ready")
            }
            is CalibrationState.Error -> {
                Text("Error: ${(state as CalibrationState.Error).message}", color = Color.Red)
            }
        }
    }
}
```

---

## Related Pages

- [Beacon Pairing](Android-SBeacon-Framework-Beacon-Pairing) - Pair beacon before calibration
- [Driving Behavior](Android-SBeacon-Framework-Driving-Behavior) - Configure after calibration
- [Troubleshooting](Android-SBeacon-Framework-Troubleshooting) - Common issues and solutions