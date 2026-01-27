# SBeacon SDK Documentation

**Version 1.6.10**

Welcome to the SBeacon SDK documentation for Android. This SDK enables your Android application to communicate with SBeacon Bluetooth Low Energy (BLE) devices for trip tracking, driving behavior analysis, and incident detection.

---

## Features

- **Trip Tracking**: Automatic detection of trip start/end with status monitoring
- **Driving Behavior Analysis**: Real-time detection of harsh acceleration, braking, and cornering
- **Incident Detection**: Automatic collision/accident detection with detailed event data
- **Beacon Management**: Scan, pair, and manage SBeacon devices
- **Data Synchronization**: Retrieve trip records, incidents, and driving behavior events from beacon storage

---

## Quick Start

```kotlin
// 1. Initialize the SDK in your Application class
class MyApp : Application() {

    fun configureBLEFramework() {
        with(iBFPrefUtil.getInstance(applicationContext)) {
            requiredBluetoothManagers = listOf("SBeaconManager")
            saveString(SharedConstants.PREFERENCES_CONFIG_TYPE, ConfigType.BLE.name)
        }
        BLEManager.retrieveInstance(applicationContext).startForegroundBluetoothService()
    }
}

// 2. Scan for beacons
val bleManager = BLEManager.retrieveInstance(context)
bleManager.startBeaconsScan()

// 3. Pair a beacon
bleManager.pairBeacon(beacon, subscriptionId = 0, serialNumber = "")

// 4. Subscribe to events
private val eventsReceiver = object : IBFHelper.EventsReceiver() {
    override fun onTripStatusChanged(status: String) {
        // Handle trip status change
    }

    override fun onRealTimeDrivingBehaviorEvent(
        beaconMac: String,
        eventType: DrivingBehaviorType,
        timestamp: Long
    ) {
        // Handle real-time driving event
    }
}

// Register in onResume
override fun onResume() {
    super.onResume()
    IBFHelper.registerEventsReceiver(requireContext(), eventsReceiver)
}
```

---

## Documentation

| Page | Description |
|------|-------------|
| [Installation](Android-SBeacon-Framework-Installation) | SDK setup, dependencies, and permissions |
| [Initialization](Android-SBeacon-Framework-Initialization) | Application class setup and SDK configuration |
| [Beacon Scanning](Android-SBeacon-Framework-Beacon-Scanning) | Discovering and listing SBeacon devices |
| [Beacon Pairing](Android-SBeacon-Framework-Beacon-Pairing) | Pairing and connection management |
| [Trip Management](Android-SBeacon-Framework-Trip-Management) | Trip lifecycle and data retrieval |
| [Driving Behavior](Android-SBeacon-Framework-Driving-Behavior) | Harsh driving detection and configuration |
| [Calibration](Android-SBeacon-Framework-Calibration) | Accelerometer calibration for accurate detection |
| [Event Handling](Android-SBeacon-Framework-Event-Handling) | Subscribing to SDK events |
| [Data Models](Android-SBeacon-Framework-Data-Models) | Model classes reference |
| [API Reference](Android-SBeacon-Framework-API-Reference) | Complete method documentation |
| [Troubleshooting](Android-SBeacon-Framework-Troubleshooting) | Common issues and solutions |
| [Complete Example](Android-SBeacon-Framework-Complete-Example) | Full working implementation |

---

## Requirements

- Android SDK 27+ (Android 8.1 Oreo)
- Kotlin 1.8+
- Physical device with BLE capability
- SBeacon hardware device

---

## Support

For SDK-related questions or issues:
- GitHub Issues: [BLE Framework SDK Issues](https://github.com/scopetech/BLEFramework-Android/issues)
- Email: support@scopetechnology.com

---

**Copyright 2024 Scope Technology. All rights reserved.**
