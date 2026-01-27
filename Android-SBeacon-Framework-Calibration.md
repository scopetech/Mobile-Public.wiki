# Accelerometer Calibration

Calibration ensures accurate driving behavior detection by establishing a baseline reference for the beacon's accelerometer. This is a **required step** before using driving behavior features.

---

## Why Calibration Matters

The SBeacon's accelerometer measures G-forces in three axes (X, Y, Z) following the ISO8855 vehicle axis system. Without calibration:
- Gravity may be incorrectly attributed to movement
- Event detection thresholds will be inaccurate
- False positives/negatives will occur

### How Calibration Works

Calibration fundamentally changes how incident thresholds are calculated:

**Uncalibrated Mode:**
- Threshold compared against: √(x² + y² + z²)
- Includes the Z-axis gravity component (~1g when stationary)
- Results in inaccurate detection as gravity interferes with motion detection

**Calibrated Mode:**
- Threshold compared against: √(x² + y²)
- Excludes the Z-axis gravity component
- Only horizontal plane motion (actual vehicle movement) is measured
- Significantly more accurate event detection

Calibration establishes:
- The orientation of the beacon in the vehicle
- The baseline gravity vector (typically Z-axis = 1g when stationary)
- Proper axis mapping for driving events
- A rotation matrix for correct force vector interpretation

---

## Prerequisites

Before calibrating:

1. **Beacon must be paired** - See [Beacon Pairing](Android-SBeacon-Framework-Beacon-Pairing)
2. **Beacon must be connected** - Ensure active BLE connection
3. **Vehicle must be stationary** - Park on a **level surface** (critical for accurate calibration)
4. **Beacon must be properly mounted** - Install in final position following mounting guidelines below

### Critical: Mounting Orientation

**The SBeacon MUST be mounted vertically for proper calibration:**

**Standard Mounting (Button Facing Up):**
- Mount beacon vertically with **button facing up**
- Adhesive pad should face toward the **vehicle front**
- This is the default orientation requiring no post-processing

**Logo Beacon Mounting (Button Facing Down):**
- For beacons with logo markings, mount with **button facing down** (logo upright)
- Adhesive pad should face toward the **vehicle front**
- **Important:** This orientation requires X/Y axis inversion in post-processing
- Consult with support if using logo beacons

**Why Vertical Mounting Matters:**
- Ensures Z-axis aligns with gravity (perpendicular to ground)
- Allows calibration to establish proper baseline (Z ≈ 1g when stationary)
- Enables accurate horizontal plane motion detection (X/Y axes)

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
        // Calibration data is stored in beacon's flash memory
    }
}
```

### Step 4: Verify Calibration (Optional)

After calibration completes, you can verify proper calibration by checking accelerometer readings when the vehicle is stationary:

**Expected Values (Vehicle Stationary, Level Surface):**
- **X-axis:** ≈ 0g (lateral - left/right motion)
- **Y-axis:** ≈ 0g (longitudinal - forward/backward motion)
- **Z-axis:** ≈ 1g (vertical - gravity)

If values significantly deviate from this (e.g., Z-axis reads 0.5g or X/Y axes show constant non-zero values), the beacon may not be mounted vertically or calibration failed. In this case:
1. Verify beacon is mounted vertically (not tilted)
2. Check vehicle is on level surface
3. Recalibrate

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

## Technical Details

### ISO8855 Vehicle Axis System

The SBeacon uses the ISO8855 vehicle axis coordinate system:

| Axis | Direction | Positive Value Indicates |
|------|-----------|--------------------------|
| **X** | Lateral | Right turn / Right-side impact |
| **Y** | Longitudinal | Forward acceleration |
| **Z** | Vertical | Upward motion / Away from ground |

When properly calibrated and mounted vertically:
- Gravity acts on the Z-axis (~1g downward = -1g or 1g depending on convention)
- Vehicle motion affects X and Y axes
- Horizontal plane forces √(x² + y²) are isolated from gravitational effects

### Rotation Matrix and Orientation

During calibration, the beacon:
1. Enables the rotation bit (internal flag)
2. Measures current accelerometer values
3. Calculates a rotation matrix to map physical axes to vehicle axes
4. Stores this matrix in flash memory

This rotation matrix allows the beacon to:
- Correctly interpret forces regardless of exact mounting angle
- Compensate for minor mounting variations
- Apply proper axis mapping for event detection

**Note:** For logo beacons mounted button-down, X/Y axis inversion may be required in post-processing to correctly interpret lateral vs. longitudinal forces.

---

## Best Practices

### Before Calibration

1. **Mount the beacon vertically** - Button facing up (or down for logo beacons), adhesive toward vehicle front
2. **Ensure firm mounting** - Beacon must not wobble or move; use proper adhesive surface
3. **Park on level ground** - Vehicle must be on a completely level surface, not on a slope
4. **Stop the engine** - Minimize vibration during calibration
5. **Wait for settling** - Allow 10-30 seconds after mounting for beacon to stabilize
6. **Verify BLE connection** - Beacon must be connected before starting calibration

### Beacon Placement

**Critical Requirement: The beacon MUST be mounted vertically (button up/down) for proper calibration.**

For optimal driving behavior detection, choose a location that:
1. **Allows vertical mounting** (perpendicular to ground)
2. Has a stable, flat vertical surface for adhesive mounting
3. Minimizes vibration from other vehicle components
4. Maintains good BLE signal to the phone

**Recommended Locations:**

| Location | Notes |
|----------|-------|
| **Behind rearview mirror** | ✓ Vertical surface available<br>✓ Protected and stable<br>✓ Near vehicle center<br>⚠ Ensure doesn't obstruct driver view |
| **OBD port area** | ✓ Near vehicle center<br>✓ Usually has vertical mounting surfaces<br>⚠ May require custom mounting bracket |
| **A-pillar trim** | ✓ Vertical surface<br>✓ Good stability<br>⚠ Check for airbag interference |

**Avoid:**
- Dashboard (usually horizontal, not vertical)
- Glovebox (enclosed, may block signal)
- Under seats (horizontal orientation, signal blockage)
- Any location requiring horizontal mounting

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
1. **Verify vertical mounting** - Beacon must be mounted vertically (button up/down), not horizontally
2. Check accelerometer readings when stationary (X≈0, Y≈0, Z≈1)
3. Recalibrate with vehicle on level surface
4. Check if beacon has moved since calibration
5. Verify beacon is firmly mounted (no wobble)
6. Adjust detection thresholds (see [Driving Behavior](Android-SBeacon-Framework-Driving-Behavior))

### Incorrect Accelerometer Readings

**Problem:** Z-axis doesn't read ~1g when stationary, or X/Y axes show constant non-zero values

**Solutions:**
1. **Check mounting orientation** - Beacon likely not mounted vertically
2. Verify vehicle is on level surface during calibration
3. Remount beacon in vertical orientation (button up/down)
4. Recalibrate after correcting mounting position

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