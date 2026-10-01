# Android Simplified SDK Integration — ScopeSDK & AppScopeHost

_For teams integrating SmartDrive trip recording on Android. Companion pages:
[Android Consolidated SDK documentation](https://github.com/scopetech/Mobile-Public/wiki/Android-Consolidated-SDK-documentation),
[SmartDriveDemo Android — App Overview](https://github.com/scopetech/Mobile-Public/wiki/SmartDriveDemo-Android-%E2%80%94-App-Overview),
[Android Diagnostics and Health Snapshot](https://github.com/scopetech/Mobile-Public/wiki/Android-Diagnostics-and-Health-Snapshot).
Last updated: 1 Oct 2026 for Consolidated SDK 1.1.5 / SmartDrive 1.6.5._

The simplified integration is built from **two files you write**. The working reference is the
[SmartDriveDemo repository](https://github.com/scopetech/SmartDriveDemo-Android).

| File | Role | Portability |
|---|---|---|
| **`AppScopeHost.kt`** | The one question the SDK asks the app: is a user logged in. | App-specific, and usually one line. |
| **`AppScopeConfiguration.kt`** | The values the SDK cannot guess, and whichever engine settings your app changes from the defaults. | App-specific. |

A second branch of the demo, [`individual_sdks`](https://github.com/scopetech/SmartDriveDemo-Android/tree/individual_sdks), is the same app on the five SDKs as separate dependencies, integrating at `TripWrapper` instead of `ScopeSDK`; see [Android TripWrapper SDK](https://github.com/scopetech/Mobile-Public/wiki/Android-TripWrapper-SDK). Nothing is copied from the demo verbatim. On iOS the `ScopeSDK` facade is a source file each app carries; on Android it ships inside the artifact, so there is no third file and nothing to keep byte-identical between apps.

What the design retires: the app-side helper that wrote engine preferences in a particular order, seeded the vehicle serial number, started the recording service, registered broadcast receivers and drove trip sending. The demo's helper went from 492 lines to 150, and what is left turns the SDK's callbacks into LiveData for its screens. The direct manager API remains fully supported; this page describes the recommended style going forward.

## 1. The principles

1. **The host answers, the app never pushes.** The SDK asks `isAuthorized()` whenever something may have changed. Your app keeps no SDK state in sync; it answers from what it already knows.
2. **Values, not mechanics.** Your configuration says what you want: mode, names, which features are on, which thresholds. Setter order, preference keys, the recording service and the transport are the SDK's business. A configuration that cannot work is refused at `start` with an exception naming the field.
3. **The SDK decides when to record.** Recording arms once three things are true: a session exists, a vehicle is known, and every required permission is granted. `start`, `authenticated` and `permissionsChanged` each re-check, so the order in which your app reaches them does not matter.
4. **One list of permissions.** `ScopeSDK.requiredPermissions(configuration)` is both what you request and what the SDK gates on. There is no second list to keep in step.

## 2. Integration, step by step

**Step 1 — add the dependency** as in the [hub page](https://github.com/scopetech/Mobile-Public/wiki/Android-Consolidated-SDK-documentation#3-installation): one line, `implementation 'com.scopetechnology:sdk:1.1.5'`, with the GitHub Packages repository configured.

**Step 2 — write [`AppScopeHost.kt`](https://github.com/scopetech/SmartDriveDemo-Android/blob/master/app/src/main/java/com/scope/smartdrivedemo/AppScopeHost.kt):**

```kotlin
class AppScopeHost : ScopeHost {
    override fun isAuthorized(): Boolean = BasePortalApi.isLoggedIn()
}
```

Three more questions have defaults you leave alone unless you have a reason:

| Question | Default | Override when |
|---|---|---|
| `deviceID()` | null, meaning the vehicle PortalAPI announced | Your app does not use PortalAPI, or picks the vehicle by its own rule. Then call `ScopeSDK.vehicleChanged()` when your answer changes. |
| `vehicleUnitType()` | null, meaning `mode` decides | Your vehicles include MHub units recorded by the phone. |
| `onBeaconTripStart()` | no-op | You want to snapshot the beacon in range when a trip starts. |

**Step 3 — write [`AppScopeConfiguration.kt`](https://github.com/scopetech/SmartDriveDemo-Android/blob/master/app/src/main/java/com/scope/smartdrivedemo/AppScopeConfiguration.kt):**

```kotlin
object AppScopeConfiguration {
    fun build(context: Context) = ScopeConfiguration(
        mode = ScopeConfiguration.Mode.SMART,          // or BEACON: record only while the vehicle's beacon is in range
        appName = context.getString(R.string.app_name),// on the recording notification
        appNameAbbreviation = BuildConfig.APP_NAME,    // short prefix for logs and file names
        notificationActivity = MainActivity::class.java,
        smartDrive = SmartDriveConfiguration(
            resendFailedTrips = true,                  // retry a failed upload; off by default
            distractedDrivingEnabled = true,
            distractedDrivingPhoneCallEnabled = false, // phone use only; call detection would need READ_PHONE_STATE
            distractionMinSpeedKmh = 5,
        ),
    )
}
```

Four values the SDK cannot guess, then only the engine settings you change. Every field is documented on `ScopeConfiguration` and `SmartDriveConfiguration`; turning a feature on is one named argument. The defaults that matter most: trips are sent when they end, the trip-end timer is 5 minutes, the minimum trip is 102 metres, finished trips stay on the phone for 30 days, and distraction, mode-of-transport checks and accident detection are off. Real-time sending to MProfiler is `realtimeSending = true` plus the MProfiler settings Scope support gives you. Java callers use `ScopeConfiguration.Builder` and `SmartDriveConfiguration.Builder`.

**Step 4 — wire the four calls**, as the demo's [`MyApp.kt`](https://github.com/scopetech/SmartDriveDemo-Android/blob/master/app/src/main/java/com/scope/smartdrivedemo/MyApp.kt) and [`LoginActivity.kt`](https://github.com/scopetech/SmartDriveDemo-Android/blob/master/app/src/main/java/com/scope/smartdrivedemo/LoginActivity.kt) do:

```kotlin
// Application.onCreate, after PortalAPI is initialised, before login and before any permission dialog:
Timber.plant(FileLoggingTree(this))                        // the SDK logs through Timber
ScopeSDK.start(applicationContext, AppScopeConfiguration.build(this), AppScopeHost())

// After a successful login (safe to repeat):
ScopeSDK.authenticated()

// Once every permission in ScopeSDK.requiredPermissions(configuration) is granted:
ScopeSDK.permissionsChanged()

// On logout, the only place:
ScopeSDK.logout()
```

**Step 5 — request the permissions the SDK names.** [`PermissionsUtil.kt`](https://github.com/scopetech/SmartDriveDemo-Android/blob/master/app/src/main/java/com/scope/smartdrivedemo/PermissionsUtil.kt) filters a fixed request order through `ScopeSDK.requiredPermissions(configuration)` and returns the groups still to ask for: location first, background location in a dialog of its own, then activity recognition, Bluetooth, phone state and notifications. The main screen requests the next missing group on resume and calls `permissionsChanged()` when nothing is missing.

**Step 6 — receive trips.** The SDK reports on the main thread through four callbacks. The demo's [`SmartDriveHelper.kt`](https://github.com/scopetech/SmartDriveDemo-Android/blob/master/app/src/main/java/com/scope/smartdrivedemo/SmartDriveHelper.kt) sets them once and turns them into LiveData its screens observe:

```kotlin
ScopeSDK.onTripStarted = { trip -> }                                          // TripRecord
ScopeSDK.onTripUpdated = { distanceMeters, durationSeconds, speedKmh -> }
ScopeSDK.onTripEnded   = { trip -> }
ScopeSDK.onTripSent    = { trip, error -> }                                   // error is null when delivered
```

Java hosts implement `TripListener` instead. Compose screens collect `ScopeSDK.tripState` and `ScopeSDK.tripCounts`. A trip already recording when the app restarts arrives through `onTripStarted`.

## 3. What the facade guarantees for you

- **Ordering is encoded once.** Configuration is applied to the engine before the recording service starts, and the event source is attached after it. No app re-derives this.
- **Recording waits for what it needs.** No session, no vehicle, or a missing permission each leave recording disarmed, logged by name, until the next check finds them satisfied.
- **The vehicle arrives on its own.** PortalAPI announces the vehicle it selects, at login and on every change; the SDK hears it and remembers it across restarts. An app on PortalAPI writes no vehicle code.
- **Permissions cannot desync.** The request list and the recording gate read the same function.
- **Impossible configurations fail at launch**, not at trip end: real-time sending without MProfiler settings, MHub tracking without real-time sending, a manual-sending delay combined with real-time sending, or a field out of range, each refused by name.
- **Health at a glance.** `ScopeSDK.isHealthy()` wraps `getDiagnostics()`, and the SDK writes a `TRIPWRAPPER HEALTH SNAPSHOT` block to the log at start, trip start and trip end, so an integration mistake shows in the first screen of a support log. See [Android Diagnostics and Health Snapshot](https://github.com/scopetech/Mobile-Public/wiki/Android-Diagnostics-and-Health-Snapshot).

## 4. Pitfalls

- **No Timber tree.** Without one the SDK is silent and you will not see why recording waits. `getMissingProtocols()` reports it.
- **Forgetting `permissionsChanged()`.** Granting a permission does not wake the SDK by itself. Call it from the permission-result callback, or from the place where you know everything is granted.
- **Overriding `deviceID()` when PortalAPI already answers.** Two sources of truth for the vehicle. Override it only when your app picks the vehicle by a rule PortalAPI does not know, or does not use PortalAPI at all.
- **Turning on phone-call detection without the permission.** `distractedDrivingPhoneCallEnabled` adds `READ_PHONE_STATE` to the required list, and your manifest must declare it. Phone-use detection needs neither.
- **Leaving retry off in a field-test app.** `resendFailedTrips` is off by default, and a trip that fails to upload is then never retried automatically. Turn it on, or offer a button that calls `ScopeSDK.retryFailedTrips()`.
- **Expecting a desk-bound test trip to upload.** Trips shorter than 102 metres are discarded at trip end.
- **Configuring the manager directly for something the configuration covers.** The facade re-applies its configuration, so a direct write can be overwritten. Anything without a typed field goes in the `configureSmartDrive` closure inside `SmartDriveConfiguration`, which runs after every field.
- **Using `stop()` where `logout()` is meant.** `stop()` pauses recording and keeps local trips; `logout()` also clears the vehicle and the trips.

## 5. Differences from iOS

Teams integrating both platforms will notice the Android host asks less. Each difference removes work from the client.

| iOS | Android | Why |
|---|---|---|
| Host implements a logging protocol | Plant a Timber tree | Every Android app already has one. |
| Host implements a notification delegate | The SDK posts its own notifications, behind typed switches | The recording notification is a platform requirement on Android. |
| Host uploads trip batches through the app's API layer | The SDK owns its transport and retry rules | The app cannot get them wrong. |
| Host answers `username()` | Removed | The Android engine never read it. |
| App relays the selected vehicle | The SDK hears PortalAPI's announcement | PortalAPI already publishes it on the shared bus. |
| `stopSmartDrive` closure on the configuration | Removed | The facade's own `stop()` disarms the engine. |
| `configureSmartDrive` on the top-level configuration | Inside `SmartDriveConfiguration` | Every engine setting in one object. |
| MHub as a recording mode | A tenant switch plus the vehicle's unit type | That is how the data arrives on Android. |

Two engine defaults also differ: phone-call distraction detection is on by default on Android and off on iOS, and the distraction minimum speed defaults to zero on Android and five on iOS. The demo names both explicitly so the two demos behave the same.
