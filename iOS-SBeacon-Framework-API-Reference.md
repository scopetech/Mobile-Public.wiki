# API Reference

**iOS SBeacon Framework v1.0.8**

Complete API reference for the iOS SBeacon Framework.

---

## Singleton Access

All managers use singleton pattern:

```swift
let sbeaconManager = SBeaconManager.shared
let beaconManager = SCPBeaconManager.shared
let coreDataManager = BeaconCoreDataManager.shared
```

---

## Scanning Methods

### startScan()

Start scanning for unpaired SBeacon devices.

```swift
func startScan()
```

**Returns:** `Void`

**Side Effects:**
- Increments scan request counter
- Subscribes to BLE scanner if first request
- Starts device expiration timer (20 seconds)

**Example:**
```swift
SBeaconManager.shared.startScan()
```

---

### stopScan()

Stop scanning for unpaired SBeacon devices.

```swift
func stopScan()
```

**Returns:** `Void`

**Side Effects:**
- Decrements scan request counter
- Unsubscribes from BLE scanner if counter reaches 0
- Stops device expiration timer

**Example:**
```swift
SBeaconManager.shared.stopScan()
```

---

### scanForBeacons()

Perform a timed scan (10 seconds).

```swift
func scanForBeacons()
```

**Returns:** `Void`

**Behavior:** Automatically starts scan and stops after 10 seconds

**Example:**
```swift
SBeaconManager.shared.scanForBeacons()  // Auto-stops after 10s
```

---

### resetScan()

Reset scan counter to zero and stop scanning.

```swift
func resetScan()
```

**Returns:** `Void`

**Example:**
```swift
SBeaconManager.shared.resetScan()
```

---

## Pairing Methods

### beaconPaired(beacon:)

Initiate pairing workflow for unpaired beacon.

```swift
func beaconPaired(beacon: UnpairedSBeacon)
```

**Parameters:**
- `beacon`: Unpaired beacon to pair

**Side Effects:**
- Removes beacon from `unpairedSBeacons` array
- Initiates BLE connection
- Starts MAC address retrieval process

**Callback:** `macAddressReceived` when MAC is retrieved

**Example:**
```swift
SBeaconManager.shared.beaconPaired(beacon: unpairedBeacon)
```

---

### beaconUnpaired(beacon:)

Disconnect and remove paired beacon.

```swift
func beaconUnpaired(beacon: SCPBeacon)
```

**Parameters:**
- `beacon`: Paired beacon to unpair

**Side Effects:**
- Cancels BLE connection
- Removes from discovered peripherals
- Posts `beaconUnpairedNotification`

**Example:**
```swift
SBeaconManager.shared.beaconUnpaired(beacon: pairedBeacon)
```

---

## Connection Methods

### getConnectedBeacons()

Get all currently connected beacons.

```swift
func getConnectedBeacons() -> [SCPBeacon]
```

**Returns:** Array of connected `SCPBeacon` objects

**Example:**
```swift
let connectedBeacons = SBeaconManager.shared.getConnectedBeacons()
print("Connected: \(connectedBeacons.count) beacons")
```

---

### beaconIsConnected(beacon:)

Check if specific beacon is connected.

```swift
func beaconIsConnected(beacon: SCPBeacon) -> Bool
```

**Parameters:**
- `beacon`: Beacon to check

**Returns:** `true` if connected, `false` otherwise

**Example:**
```swift
if SBeaconManager.shared.beaconIsConnected(beacon: myBeacon) {
    print("Beacon is connected")
}
```

---

## Trip Management Methods

### requestTripInformation(beacon:)

Request trip data counts from beacon.

```swift
func requestTripInformation(beacon: SCPBeacon)
```

**Parameters:**
- `beacon`: Connected beacon

**Callback:** `tripInformationReceived(Int, Int, Int)`
- Parameter 1: Trip count
- Parameter 2: Incident count
- Parameter 3: Driving behavior event count

**Example:**
```swift
SBeaconManager.shared.requestTripInformation(beacon: myBeacon)
```

---

### requestTripRecords(beacon:)

Request all trip records from beacon.

```swift
func requestTripRecords(beacon: SCPBeacon)
```

**Parameters:**
- `beacon`: Connected beacon

**Callback:** `tripRecordsReceived([TripRecord])`

**Example:**
```swift
SBeaconManager.shared.requestTripRecords(beacon: myBeacon)
```

---

## Driving Behavior Methods

### requestDrivingBehaviorEvents(beacon:)

Request all driving behavior events from beacon.

```swift
func requestDrivingBehaviorEvents(beacon: SCPBeacon)
```

**Parameters:**
- `beacon`: Connected beacon

**Callback:** `drivingBehaviorEventsReceived([DrivingBehaviorEvent])`

**Max Events:** 80 (circular buffer, index 0-79)

**Example:**
```swift
SBeaconManager.shared.requestDrivingBehaviorEvents(beacon: myBeacon)
```

---

### clearDrivingBehaviorEvent(index:beacon:)

Clear specific driving behavior event.

```swift
func clearDrivingBehaviorEvent(index: UInt8, beacon: SCPBeacon)
```

**Parameters:**
- `index`: Event index (0-79)
- `beacon`: Connected beacon

**Validation:** Index must be 0-79

**Example:**
```swift
SBeaconManager.shared.clearDrivingBehaviorEvent(index: 5, beacon: myBeacon)
```

---

### clearAllDrivingBehaviorEvents(beacon:)

Clear all driving behavior events from beacon.

```swift
func clearAllDrivingBehaviorEvents(beacon: SCPBeacon)
```

**Parameters:**
- `beacon`: Connected beacon

**Example:**
```swift
SBeaconManager.shared.clearAllDrivingBehaviorEvents(beacon: myBeacon)
```

---

## Configuration Methods

### enableDrivingBehavior(_:beacon:commit:)

Enable or disable all driving behavior detection.

```swift
func enableDrivingBehavior(
    _ enabled: Bool,
    beacon: SCPBeacon,
    commit: Bool = true
)
```

**Parameters:**
- `enabled`: `true` to enable, `false` to disable
- `beacon`: Connected beacon
- `commit`: Auto-commit changes (default: `true`)

**Example:**
```swift
SBeaconManager.shared.enableDrivingBehavior(true, beacon: myBeacon)
```

---

### setCorneringThreshold(_:beacon:commit:)

Set cornering detection threshold.

```swift
func setCorneringThreshold(
    _ threshold: UInt16,
    beacon: SCPBeacon,
    commit: Bool = true
)
```

**Parameters:**
- `threshold`: Threshold in milli-G (50-5000)
- `beacon`: Connected beacon
- `commit`: Auto-commit changes (default: `true`)

**Validation:** 50 ≤ threshold ≤ 5000

**Example:**
```swift
SBeaconManager.shared.setCorneringThreshold(300, beacon: myBeacon)  // 0.3G
```

---

### setBrakingThreshold(_:beacon:commit:)

Set braking detection threshold.

```swift
func setBrakingThreshold(
    _ threshold: UInt16,
    beacon: SCPBeacon,
    commit: Bool = true
)
```

**Parameters:**
- `threshold`: Threshold in milli-G (50-5000)
- `beacon`: Connected beacon
- `commit`: Auto-commit changes (default: `true`)

**Validation:** 50 ≤ threshold ≤ 5000

**Example:**
```swift
SBeaconManager.shared.setBrakingThreshold(400, beacon: myBeacon)  // 0.4G
```

---

### setAccelerationThreshold(_:beacon:commit:)

Set acceleration detection threshold.

```swift
func setAccelerationThreshold(
    _ threshold: UInt16,
    beacon: SCPBeacon,
    commit: Bool = true
)
```

**Parameters:**
- `threshold`: Threshold in milli-G (50-5000)
- `beacon`: Connected beacon
- `commit`: Auto-commit changes (default: `true`)

**Validation:** 50 ≤ threshold ≤ 5000

**Example:**
```swift
SBeaconManager.shared.setAccelerationThreshold(350, beacon: myBeacon)  // 0.35G
```

---

### setDurationThreshold(_:beacon:commit:)

Set minimum event duration threshold.

```swift
func setDurationThreshold(
    _ threshold: UInt16,
    beacon: SCPBeacon,
    commit: Bool = true
)
```

**Parameters:**
- `threshold`: Threshold in milliseconds (1-10000)
- `beacon`: Connected beacon
- `commit`: Auto-commit changes (default: `true`)

**Validation:** 1 ≤ threshold ≤ 10000

**Example:**
```swift
SBeaconManager.shared.setDurationThreshold(500, beacon: myBeacon)  // 500ms
```

---

### applyDrivingBehaviorConfig(_:beacon:)

Apply complete driving behavior configuration.

```swift
func applyDrivingBehaviorConfig(
    _ config: DrivingBehaviorConfig,
    beacon: SCPBeacon
)
```

**Parameters:**
- `config`: Configuration object with all thresholds
- `beacon`: Connected beacon

**Behavior:** Writes all settings sequentially, then commits

**Duration:** ~1.2 seconds

**Example:**
```swift
let config = DrivingBehaviorConfig(
    corneringThreshold: 300,
    brakingThreshold: 400,
    accelerationThreshold: 350,
    durationThreshold: 500,
    enableFlagsValue: DrivingBehaviorConfig.enableAllValue
)

SBeaconManager.shared.applyDrivingBehaviorConfig(config, beacon: myBeacon)
```

---

### commitConfiguration(beacon:delay:)

Manually commit pending configuration changes.

```swift
func commitConfiguration(
    beacon: SCPBeacon,
    delay: TimeInterval = 0
)
```

**Parameters:**
- `beacon`: Connected beacon
- `delay`: Delay before committing (seconds)

**Use Case:** After multiple writes with `commit: false`

**Example:**
```swift
// Multiple changes without committing
SBeaconManager.shared.setCorneringThreshold(300, beacon: myBeacon, commit: false)
SBeaconManager.shared.setBrakingThreshold(400, beacon: myBeacon, commit: false)

// Commit all at once
SBeaconManager.shared.commitConfiguration(beacon: myBeacon, delay: 0.3)
```

---

### readDrivingBehaviorEnableFlags(beacon:)

Read current enable flags from beacon.

```swift
func readDrivingBehaviorEnableFlags(beacon: SCPBeacon)
```

**Parameters:**
- `beacon`: Connected beacon

**Callback:** `drivingBehaviorEnableFlagsReceived(DrivingBehaviorEnableFlags)`

**Example:**
```swift
SBeaconManager.shared.readDrivingBehaviorEnableFlags(beacon: myBeacon)
```

---

### readCorneringThreshold(beacon:)

Read current cornering threshold from beacon.

```swift
func readCorneringThreshold(beacon: SCPBeacon)
```

**Parameters:**
- `beacon`: Connected beacon

**Example:**
```swift
SBeaconManager.shared.readCorneringThreshold(beacon: myBeacon)
```

---

### readBrakingThreshold(beacon:)

Read current braking threshold from beacon.

```swift
func readBrakingThreshold(beacon: SCPBeacon)
```

**Parameters:**
- `beacon`: Connected beacon

**Example:**
```swift
SBeaconManager.shared.readBrakingThreshold(beacon: myBeacon)
```

---

### readAccelerationThreshold(beacon:)

Read current acceleration threshold from beacon.

```swift
func readAccelerationThreshold(beacon: SCPBeacon)
```

**Parameters:**
- `beacon`: Connected beacon

**Example:**
```swift
SBeaconManager.shared.readAccelerationThreshold(beacon: myBeacon)
```

---

### readDurationThreshold(beacon:)

Read current duration threshold from beacon.

```swift
func readDurationThreshold(beacon: SCPBeacon)
```

**Parameters:**
- `beacon`: Connected beacon

**Example:**
```swift
SBeaconManager.shared.readDurationThreshold(beacon: myBeacon)
```

---

## Calibration Methods

### calibrateBeacon()

Initiate beacon accelerometer calibration.

```swift
func calibrateBeacon()
```

**Returns:** `Void`

**Prerequisites:** Beacon on flat, stable surface

**Callback:** `calibrationComplete(CalibrationError?)`

**Duration:** ~5-15 seconds

**Example:**
```swift
SBeaconManager.shared.calibrateBeacon()
```

---

### checkBeaconCalibration()

Check if beacon is calibrated.

```swift
func checkBeaconCalibration()
```

**Returns:** `Void`

**Side Effects:** Updates `beacon.isCalibrated` property

**Example:**
```swift
SBeaconManager.shared.checkBeaconCalibration()

// Check result after delay
DispatchQueue.main.asyncAfter(deadline: .now() + 1.0) {
    if myBeacon.isCalibrated {
        print("Beacon is calibrated")
    }
}
```

---

## SCPBeaconManager Methods

### createBeacon(...)

Create new beacon in CoreData.

```swift
func createBeacon(
    name: String,
    proximityUUID: String,
    major: NSNumber,
    minor: NSNumber,
    activities: Set<SCPActivity>?,
    location: CLLocation?,
    subscriptionId: Int,
    subscriptionUnitSerialNumber: String?,
    range: NSNumber?,
    macAddress: String?
) -> SCPBeacon?
```

**Returns:** Created `SCPBeacon` or `nil` on failure

**Example:**
```swift
let beacon = SCPBeaconManager.shared.createBeacon(
    name: "",
    proximityUUID: unpairedBeacon.uuid.uuidString,
    major: unpairedBeacon.major,
    minor: unpairedBeacon.minor,
    activities: nil,
    location: nil,
    subscriptionId: 0,
    subscriptionUnitSerialNumber: nil,
    range: unpairedBeacon.range,
    macAddress: unpairedBeacon.macAddressEnding
)
```

---

### deleteBeacon(id:)

Delete beacon from CoreData.

```swift
func deleteBeacon(id: NSManagedObjectID)
```

**Parameters:**
- `id`: Beacon's CoreData object ID

**Example:**
```swift
SCPBeaconManager.shared.deleteBeacon(id: beacon.objectID)
```

---

### getAllSBeacons()

Get all paired SBeacons.

```swift
func getAllSBeacons() -> [SCPBeacon]
```

**Returns:** Array of all paired `SCPBeacon` objects

**Example:**
```swift
let beacons = SCPBeaconManager.shared.getAllSBeacons()
```

---

### isCarBeacon(_:)

Check if beacon is designated as car beacon.

```swift
func isCarBeacon(_ beacon: SCPBeacon) -> Bool
```

**Parameters:**
- `beacon`: Beacon to check

**Returns:** `true` if car beacon (receives trip status updates)

**Example:**
```swift
if SCPBeaconManager.shared.isCarBeacon(myBeacon) {
    // This beacon will receive trip status updates
}
```

---

## Callback Properties

All callbacks are optional closures on `SBeaconManager.shared`:

```swift
// Pairing
var macAddressReceived: ((String) -> Void)?

// Trip management
var tripStatusChanged: ((TripStatus) -> Void)?
var tripInformationReceived: ((Int, Int, Int) -> Void)?
var tripRecordsReceived: (([TripRecord]) -> Void)?
var incidentRecordsReceived: (([IncidentRecord]) -> Void)?

// Driving behavior
var drivingBehaviorEventsReceived: (([DrivingBehaviorEvent]) -> Void)?
var realTimeDrivingBehaviorEventDetected: ((RealTimeDrivingBehaviorEvent) -> Void)?
var drivingBehaviorEnableFlagsReceived: ((DrivingBehaviorEnableFlags) -> Void)?

// Calibration
var calibrationComplete: ((CalibrationError?) -> Void)?

// Connection
var onBeaconConnecting: (() -> Void)?
```

---

## Notification Names

Framework posts NotificationCenter notifications:

```swift
SBeaconManager.beaconConnectedNotification
SBeaconManager.beaconDisconnectedNotification
SBeaconManager.batteryStatusChangedNotification
SBeaconManager.beaconPairedNotification
SBeaconManager.beaconUnpairedNotification
SBeaconManager.beaconInRangeNotification
SBeaconManager.beaconOutOfRangeNotification
```

**Example:**
```swift
NotificationCenter.default.addObserver(
    forName: SBeaconManager.beaconConnectedNotification,
    object: nil,
    queue: .main
) { _ in
    print("Beacon connected")
}
```

---

## Related Pages

- [Event Handling](iOS-SBeacon-Framework-Event-Handling) - Callback usage details
- [Data Models](iOS-SBeacon-Framework-Data-Models) - Type definitions
- [Driving Behavior](iOS-SBeacon-Framework-Driving-Behavior) - Configuration examples
- [Trip Management](iOS-SBeacon-Framework-Trip-Management) - Trip API usage
