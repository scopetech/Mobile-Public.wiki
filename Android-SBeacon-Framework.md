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
CommunicationEventBus.subscribe(lifecycleScope) { event ->
    when (event) {
        is BluetoothDevicesEvent.TripStatusChanges -> {
            // Handle trip status change
        }
        is BluetoothDevicesEvent.RealTimeDrivingBehaviorEvent -> {
            // Handle real-time driving event
        }
    }
}
```

---

## Documentation

| Page | Description |
|------|-------------|
| [Installation](Android-SBeacon-Framework/Installation.md) | SDK setup, dependencies, and permissions |
| [Initialization](Android-SBeacon-Framework/Initialization.md) | Application class setup and SDK configuration |
| [Beacon Scanning](Android-SBeacon-Framework/Beacon-Scanning.md) | Discovering and listing SBeacon devices |
| [Beacon Pairing](Android-SBeacon-Framework/Beacon-Pairing.md) | Pairing and connection management |
| [Trip Management](Android-SBeacon-Framework/Trip-Management.md) | Trip lifecycle and data retrieval |
| [Driving Behavior](Android-SBeacon-Framework/Driving-Behavior.md) | Harsh driving detection and configuration |
| [Calibration](Android-SBeacon-Framework/Calibration.md) | Accelerometer calibration for accurate detection |
| [Event Handling](Android-SBeacon-Framework/Event-Handling.md) | Subscribing to SDK events |
| [Data Models](Android-SBeacon-Framework/Data-Models.md) | Model classes reference |
| [API Reference](Android-SBeacon-Framework/API-Reference.md) | Complete method documentation |
| [Troubleshooting](Android-SBeacon-Framework/Troubleshooting.md) | Common issues and solutions |
| [Complete Example](Android-SBeacon-Framework/Complete-Example.md) | Full working implementation |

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
