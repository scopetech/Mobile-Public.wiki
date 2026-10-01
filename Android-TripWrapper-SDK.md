# Android TripWrapper SDK

_The SmartDrive-level facade, `com.scope.mhub.TripWrapper`, for apps that integrate the SmartDrive SDK on its own. Apps on the consolidated SDK use the same calls and types through `ScopeSDK`; see [Android Simplified SDK Integration](https://github.com/scopetech/Mobile-Public/wiki/Android-Simplified-SDK-Integration). Last updated: 1 Oct 2026 for SmartDrive 1.6.5._

## 1. Overview

**TripWrapper** is the integration layer between your app and the SmartDrive recording engine. It owns the order of operations, decides when recording may run, applies your configuration to the engine, and delivers trip events, so your code supplies values and receives results.

### 1.1 What TripWrapper does

- Arms and disarms the recording service when a session, a vehicle and the required permissions are all present.
- Applies a typed, validated configuration to the engine, in the order the engine needs.
- Remembers the vehicle PortalAPI announces, or asks the host for one.
- Delivers trip start, update, end and upload results on the main thread.
- Reports diagnostics, a health verdict, and a health snapshot in the log.
- Lists the runtime permissions your configuration needs.

### 1.2 Architecture

```
Your app  ─ host (one question) + configuration ─►  TripWrapper  ─►  SCPSmartDriveManager / RecordTripService
          ◄─ callbacks, tripState, tripCounts, diagnostics ─┘
```

`TripWrapper` is the only class in the root package `com.scope.mhub`; the types a host handles live in `com.scope.mhub.tripwrapper`. It is additive: the direct manager API keeps working, and the `configureSmartDrive` closure lets you reach it for anything without a typed field.

> **Rule:** once you integrate through TripWrapper, do not also start or stop the recording service, write engine preferences, or select the vehicle through `SCPSmartDriveManager` directly. The facade re-applies its configuration and would overwrite you. Anything without a typed field goes in `configureSmartDrive`, which runs after every field.

## 2. Requirements

- `minSdk 24`. Kotlin or Java; the host interface has default methods, so a Java host implements one method.
- Runtime permissions, from `TripWrapper.requiredPermissions(configuration)`:

| Permission | When |
|---|---|
| `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION` | always; Android 12 requires both in one request |
| `ACCESS_BACKGROUND_LOCATION` | Android 10 and later |
| `ACTIVITY_RECOGNITION` | Android 10 and later, unless recording is beacon gated |
| `POST_NOTIFICATIONS` | Android 13 and later |
| `READ_PHONE_STATE` | `distractedDrivingEnabled` together with `distractedDrivingPhoneCallEnabled`, or `speakerOffAfterCall` |
| `BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT` | Android 12 and later, when recording is beacon gated |

- A Timber tree. The SDK logs through Timber and is silent without one.

## 3. Quick start

The SmartDriveDemo [`individual_sdks` branch](https://github.com/scopetech/SmartDriveDemo-Android/tree/individual_sdks) is this integration in working form: [`AppTripWrapperHost.kt`](https://github.com/scopetech/SmartDriveDemo-Android/blob/individual_sdks/app/src/main/java/com/scope/smartdrivedemo/AppTripWrapperHost.kt), [`AppTripWrapperConfiguration.kt`](https://github.com/scopetech/SmartDriveDemo-Android/blob/individual_sdks/app/src/main/java/com/scope/smartdrivedemo/AppTripWrapperConfiguration.kt) and [`SmartDriveHelper.kt`](https://github.com/scopetech/SmartDriveDemo-Android/blob/individual_sdks/app/src/main/java/com/scope/smartdrivedemo/SmartDriveHelper.kt), with the five SDKs as individual dependencies. Its `master` branch is the same app through the consolidated SDK.

**Step 1 — write the host**

```kotlin
class AppHost : TripWrapperHost {
    override fun isAuthorized(): Boolean = /* a user session exists */
}
```

**Step 2 — start in `Application.onCreate`**

```kotlin
val configuration = TripWrapperConfiguration(
    mode = TripWrapperConfiguration.Mode.SMART,   // or BEACON
    appName = getString(R.string.app_name),
    appNameAbbreviation = "APP",
    notificationActivity = MainActivity::class.java,
    smartDrive = SmartDriveConfiguration(resendFailedTrips = true),
)
TripWrapper.start(applicationContext, configuration, AppHost())
```

Then `TripWrapper.authenticated()` after login, `TripWrapper.permissionsChanged()` once every required permission is granted, and `TripWrapper.logout()` on logout. Any order.

**Step 3 — handle trip events**

```kotlin
TripWrapper.onTripStarted = { trip -> }
TripWrapper.onTripUpdated = { distanceMeters, durationSeconds, speedKmh -> }
TripWrapper.onTripEnded   = { trip -> }
TripWrapper.onTripSent    = { trip, error -> }   // error is null when delivered
```

## 4. Host reference

`TripWrapperHost` is the one interface your app implements. The SDK asks it whenever something may have changed.

| Question | Required | Meaning |
|---|---|---|
| `isAuthorized(): Boolean` | yes | A user session exists. Recording is armed only while this is true. |
| `deviceID(): String?` | no, default `null` | Unit serial number of the vehicle trips are recorded for. Null means the vehicle PortalAPI announced when it selected one; the facade listens for that on its own and remembers it across restarts. A non-null answer wins over the announcement. Call `vehicleChanged()` when your answer changes. |
| `vehicleUnitType(): VehicleUnitType?` | no, default `null` | Unit type of the selected vehicle, for the recording decision. Null means `mode` decides. |
| `onBeaconTripStart()` | no, default no-op | Called when a beacon starts a trip; hosts with BLE can snapshot the beacon in range. |

**Who overrides `deviceID()`.** Two kinds of host: an app without PortalAPI, which nothing announces the vehicle for, and an app on PortalAPI whose vehicle rule differs from PortalAPI's. PortalAPI announces only SmartDrive vehicles whose portal permissions are all granted. Leave `deviceID()` alone when PortalAPI picks your vehicle; override it when your app picks it.

**Recording decision**, from `vehicleUnitType()` and `smartDrive.trackMHubVehicles`:

| Unit type | `trackMHubVehicles` | Result |
|---|---|---|
| `MHUB` | true | Distraction-only trips, beacon gated |
| `MHUB` | false | No recording service |
| `VIRTUAL_BLE` | any | Normal recording, beacon gated |
| `VIRTUAL_SMART`, `UNKNOWN` | any | Normal recording |
| null | any | Normal recording; gated when `mode` is `BEACON` |

Logging and notifications are not part of the host: the SDK logs through Timber and posts its own notifications behind typed switches.

## 5. Data model

| Type | Fields |
|---|---|
| `TripRecord` | `tripId`, `portalId`, `startDate`, `endDate` (null while recording), `startLocation`, `endLocation`, `distanceMeters`, `durationSeconds`, `maxSpeedKmh`, `status`, `unitSerialNumber`, `distractionOnly`, `events` (a list of `TripRecord.Event`) |
| `TripStatus` | `RECORDING`, `READY_TO_SEND`, `PENDING`, `SENDING`, `DELIVERED`, `FAILED` |
| `TripCounts` | `local`, `unsent`, `failed`, `delivered`; unsent and failed count finished trips only |
| `TripState` | `Idle`; `Recording(trip, distanceMeters, durationSeconds, speedKmh)`; `Ended(trip)` |
| `VehicleUnitType` | `MHUB`, `VIRTUAL_BLE`, `VIRTUAL_SMART`, `UNKNOWN` |
| `TripWrapperDiagnostics` | See [Android Diagnostics and Health Snapshot](https://github.com/scopetech/Mobile-Public/wiki/Android-Diagnostics-and-Health-Snapshot) |

Units are in the names: metres, seconds, km/h.

## 6. API reference

Every member of `TripWrapper` is static (`@JvmStatic`).

### 6.1 Lifecycle

| Call | Effect |
|---|---|
| `start(context, configuration, host)` | One-time setup. Refuses a configuration that cannot work with an `IllegalArgumentException` naming the field. Schedules the SDK's daily trip-retention sweep for `smartDrive.tripRetentionDays`. Safe before or after login. |
| `authenticated()` | Re-checks the session and arms recording if everything else is present. Safe to repeat. |
| `permissionsChanged()` | Re-checks the required permissions. Call from the permission-result callback. |
| `vehicleChanged()` | For hosts that answer `deviceID()` themselves: re-reads it. Hosts that leave the vehicle to PortalAPI never need it. |
| `stop()` | Stops recording, keeps configuration and local trips. `authenticated()` arms again. |
| `logout()` | Stops recording and clears the vehicle selection and local trips. |
| `isInitialized` | True after `start` accepted a configuration. |

### 6.2 Trip events

| Member | Delivery |
|---|---|
| `onTripStarted: (TripRecord) -> Unit` | Main thread, when a trip starts, including a trip already recording when the facade arms after an app restart. |
| `onTripUpdated: (distanceMeters, durationSeconds, speedKmh) -> Unit` | Main thread, on every position while recording. |
| `onTripEnded: (TripRecord) -> Unit` | Main thread, when a trip stops recording. |
| `onTripSent: (TripRecord, error: String?) -> Unit` | Main thread, when an upload finishes; `error` is the failure name or null. `tripCounts` is refreshed first. |
| `listener: TripListener?` | Java-friendly alternative to the four lambdas. |
| `tripState: StateFlow<TripState>` | For Compose, or Views through `asLiveData()`. |
| `tripCounts: StateFlow<TripCounts>` | For a Pending trips screen. |

### 6.3 Trip access and actions

| Call | Returns |
|---|---|
| `getCurrentTrip()` | The trip being recorded, or null. |
| `getLocalTrips()` | Every trip stored on the phone. |
| `getTargetTrips()` | Trips not yet delivered, failed ones included. |
| `retryFailedTrips()` | Sends unsent trips now, honouring the mode-of-transport settings. The SDK also retries on its own when `resendFailedTrips` is on. |

### 6.4 Diagnostics

| Call | Returns |
|---|---|
| `getDiagnostics()` | A `TripWrapperDiagnostics` picture of the integration. |
| `isHealthy()` | Its verdict. |
| `getMissingProtocols()` | Integration gaps that stay silent at runtime: no session after `authenticated`, no vehicle once there is a session, no Timber tree. |
| `logHealthSnapshot(trigger = MANUAL)` | Writes the snapshot block to the log, as the SDK does itself at start, trip start and trip end. |
| `requiredPermissions(configuration)` | The runtime permissions this configuration needs on this device. |

### 6.5 Configuration

`TripWrapperConfiguration(mode, appName, appNameAbbreviation, notificationActivity, realtimeSending = false, autoSend = true, realtime = null, smartDrive = SmartDriveConfiguration())`. Java uses `TripWrapperConfiguration.Builder`.

`SmartDriveConfiguration` holds every engine setting, with the SDK's own defaults, so an empty one changes nothing:

| Group | Fields |
|---|---|
| Trip end | `autostopThresholdSeconds` (300), `minTripDistanceMeters` (102), `locationAccuracy` (320 m) |
| Sending | `resendFailedTrips` (false), `beaconTripAutoSend` (null: follow `autoSend`), `pendingTripsManualSendingHoursDelay` (0) |
| Retention | `tripRetentionDays` (30): days a finished trip stays on the phone before the daily sweep deletes it; unsent trips get twice that, never past the Portal's 30-day processing horizon. `null` keeps trips |
| Notifications | `showNotificationForValidTripOnly` (false), `showDistractedDriverNotification` (false), `showOldTripReminders` (true) |
| Distraction | `distractedDrivingEnabled` (false), `distractedDrivingPhoneUseEnabled` (true), `distractedDrivingPhoneCallEnabled` (true), `distractionMinSpeedKmh` (0), `distractionSensor` |
| Mode of transport | `motEnabled` (false), `motSkipTypes`, `motElevationKey`, `motStaticMapsKey`, `motChecks` |
| Accident | `accidentDetectionEnabled` (false), `accidentValidation` (required when enabled), `positionAfterIncidentDurationSeconds` (300), `positionAfterIncidentIntervalSeconds` (20), `speakerOffAfterCall` (false) |
| Driving behaviour | `drivingBehaviour` (0.29 g, 0.31 g, 0.25 g, all detectors on, 1000 ms) |
| MHub | `trackMHubVehicles` (false; requires `realtimeSending`) |
| Escape hatch | `configureSmartDrive: ((SCPSmartDriveManager) -> Unit)?`, runs after every field |

Refused at `start`: `realtimeSending` without `realtime`, `trackMHubVehicles` without `realtimeSending`, `pendingTripsManualSendingHoursDelay` combined with `realtimeSending`, `motEnabled` without `motStaticMapsKey`, `accidentDetectionEnabled` without `accidentValidation`, and any field out of its range.

## 7. Migrating from direct `SCPSmartDriveManager` integration

### 7.1 Key rule

The facade owns the engine. Delete the code that started and stopped the recording service, wrote preferences and selected the vehicle, and express the same intent as configuration.

### 7.2 Migration steps

1. Replace your configure routine with a `TripWrapperConfiguration`; the mapping table below says where each setting went.
2. Write a host that answers `isAuthorized()`. Delete the code that seeded the vehicle serial number, unless your app picks the vehicle by its own rule, in which case that rule becomes `deviceID()`.
3. Replace start and stop calls with `start` / `authenticated` and `logout`, and add `permissionsChanged()` where your permission flow finishes.
4. Replace broadcast receivers and helper LiveData with the four callbacks.
5. Run once and read the health snapshot in the log; it names anything still missing.

The full walkthrough is the [Android TripWrapper Migration Guide](https://github.com/scopetech/Mobile-Public/wiki/Android-TripWrapper-Migration-Guide).

### 7.3 API mapping

| Direct manager use | Through TripWrapper |
|---|---|
| `setAppName`, `setAppNameAbbreviation`, `setTripActivity`, `recordTripServiceHandledFromAppClass` | `appName`, `appNameAbbreviation`, `notificationActivity`; the last is handled |
| `setTripRecordingOnlyWhenBeaconInRange(true)` | `mode = BEACON` |
| `lastSelectedUnitSerialNumber = ...` | PortalAPI's announcement, or `deviceID()` on the host |
| `setTripAutoSendingEnabled`, `setIBeaconTripAutoSending` | `autoSend`, `smartDrive.beaconTripAutoSend` |
| Scheduling `DeleteOldTripsWorker` yourself | `smartDrive.tripRetentionDays`; `start` schedules the sweep |
| `resendFailedTrips(true)` | `smartDrive.resendFailedTrips` |
| `AUTOSTOP_THRESHOLD_PREF` (minutes) | `smartDrive.autostopThresholdSeconds` |
| `setMinimumTripDistance`, `REGULAR_LOCATION_ACCURACY_THRESHOLD_PREF` | `minTripDistanceMeters`, `locationAccuracy` |
| `setMOTEnabled`, `setStaticMapsApiKey`, `setElevationApiKey`, `setSkipTripMOTs`, `setCustom*MOT*` | `motEnabled`, `motStaticMapsKey`, `motElevationKey`, `motSkipTypes`, `motChecks` |
| `setupProfilerConfiguration(...)` | `realtimeSending = true`, `realtime = MProfilerConfiguration(...)` |
| `ACCIDENT_DETECTION_*` preferences, `setPositionAfterIncident*` | `accidentDetectionEnabled`, `accidentValidation`, `positionAfterIncidentDurationSeconds`, `positionAfterIncidentIntervalSeconds` |
| `DISTRACTION_DETECTION_*` preferences | `distractedDrivingEnabled`, `distractedDrivingPhoneUseEnabled`, `distractedDrivingPhoneCallEnabled`, `distractionMinSpeedKmh`, `distractionSensor` |
| `showNotificationForValidTripOnly`, `showDistractedDriverNotification`, `checkForOldTrips` | the three notification fields |
| `enableTripAutoStart()` + `runRecordTripService()` | `start(...)` then `authenticated()` |
| `disableTripAutoStart()` + `stopRecordTripService()` | `stop()` or `logout()` |
| `allTrips`, `allUnsentTrips` | `getLocalTrips()`, `getTargetTrips()` |
| `sendAllTrips()`, `sendAllUnsentTrips(...)` | `retryFailedTrips()` |
| Trip start/end broadcast receivers, `TripManagementHelper` LiveData | the four callbacks, `tripState`, `tripCounts` |
| `sendFakeInVehicleActivityUpdate(context)` | unchanged; a test affordance on the manager, not part of the facade |
| Any setter without a field | `smartDrive.configureSmartDrive = { manager -> ... }` |

## 8. Integration checklist

- [ ] Dependency added and resolving; a Timber tree planted.
- [ ] Host answers `isAuthorized()`; `deviceID()` overridden only if your app picks the vehicle.
- [ ] Configuration built; `start` runs without an exception.
- [ ] `authenticated()` after login, `permissionsChanged()` after the permission flow, `logout()` on logout.
- [ ] Permissions requested from `requiredPermissions(configuration)`, background location in its own dialog.
- [ ] The four callbacks, or `TripListener`, wired.
- [ ] No remaining direct calls that start or stop the service, write engine preferences or select the vehicle.
- [ ] `isHealthy()` true on a logged-in device with permissions; the health snapshot in the log shows no warning marks.
