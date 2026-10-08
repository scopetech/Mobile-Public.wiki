# Android Consolidated SDK documentation

_The entry point for integrating Scope Technology's Android SDKs. Companion pages:
[Android Simplified SDK Integration](https://github.com/scopetech/Mobile-Public/wiki/Android-Simplified-SDK-Integration),
[SmartDriveDemo Android — App Overview](https://github.com/scopetech/Mobile-Public/wiki/SmartDriveDemo-Android-%E2%80%94-App-Overview).
Last updated: 12 Oct 2026 for Consolidated SDK 1.1.9._

One Maven dependency, `com.scopetechnology:sdk`, brings every Scope SDK at versions released together, and one entry point, `com.scope.sdk.ScopeSDK`, drives trip recording. An app writes two small files, a host that answers whether a user is logged in and a typed configuration, and makes five calls. The SDK works out the rest: when to record, which vehicle, which permissions, and how trips reach the Portal.

| Bundled SDK | Version in 1.1.9 | Purpose |
|---|---|---|
| SmartDrive | 1.6.9 | Trip recording, detected from movement or gated on a vehicle beacon. `ScopeSDK` forwards to its `TripWrapper` facade. |
| PortalAPI Base | 1.2.9 | Login, vehicles, trips and settings from the ConnectedCar Portal. |
| BLE | 1.5.6 | Scope beacons and MHub devices. |
| Wellness | 1.1.4 | Camera-based vital sign measurement. |
| Shared classes | 1.1.7 | Models and the event bus shared by the SDKs. |

## Table of Contents

1. [Quick start](#1-quick-start)
2. [Prerequisites & authentication](#2-prerequisites--authentication)
3. [Installation](#3-installation)
4. [Required app configuration](#4-required-app-configuration)
5. [Usage in code](#5-usage-in-code)
6. [Using the SDKs individually](#6-using-the-sdks-individually)
7. [Updating the package](#7-updating-the-package)
8. [Troubleshooting](#8-troubleshooting)
9. [Framework documentation](#9-framework-documentation)
10. [Integration guides](#10-integration-guides)

## 1. Quick start

The whole integration, for an app that logs in through PortalAPI:

```groovy
// app/build.gradle
implementation 'com.scopetechnology:sdk:1.1.9'
```

```kotlin
// The one question the SDK asks the app.
class AppScopeHost : ScopeHost {
    override fun isAuthorized(): Boolean = BasePortalApi.isLoggedIn()
}

// The values the SDK cannot guess. Everything else keeps the SDK's default.
val configuration = ScopeConfiguration(
    mode = ScopeConfiguration.Mode.SMART,           // or BEACON
    appName = getString(R.string.app_name),
    appNameAbbreviation = "APP",
    notificationActivity = MainActivity::class.java,
)

// Five calls, in whatever order your app reaches them.
val host = AppScopeHost()
ScopeSDK.initialize(applicationContext, host)                       // Application.onCreate, in every process
ScopeSDK.start(applicationContext, configuration, host)             // whenever the settings are known or change
ScopeSDK.authenticated()                                            // after login
ScopeSDK.permissionsChanged()                                       // once every required permission is granted
ScopeSDK.logout()                                                   // on logout

// Trip events, on the main thread.
ScopeSDK.onTripStarted = { trip -> }
ScopeSDK.onTripEnded = { trip -> }
```

Recording arms on its own once the host reports a session, a vehicle is known, and every permission in `ScopeSDK.requiredPermissions(configuration)` is granted, whichever happens last. `initialize` restores the configuration the last `start` accepted, so recording resumes as soon as the process starts after a reboot or a service restart, before the app has its settings again; `start` with settings equal to the ones in effect changes nothing. The step-by-step version of this, with the permission flow and the callbacks, is [Android Simplified SDK Integration](https://github.com/scopetech/Mobile-Public/wiki/Android-Simplified-SDK-Integration).

## 2. Prerequisites & authentication

The SDKs are published to GitHub Packages in a private repository. Scope Technology invites your GitHub account; contact support@scopetechnology.com for access and for a test Portal account.

### 2.1 Create a personal access token

In GitHub, create a classic personal access token with the `read:packages` scope. If your organisation enforces SSO, authorise the token for the `scopetech` organisation after creating it.

### 2.2 Store the credentials

Put the user name and token in `gradle.properties`, which stays out of version control:

```properties
github_username=your_github_username
github_key=your_personal_access_token
```

### 2.3 Add the repository

In the root `build.gradle`, alongside `google()` and `mavenCentral()`:

```groovy
maven {
    url "https://maven.pkg.github.com/scopetech/Frameworks-Mobile"
    credentials {
        username = github_username
        password = github_key
    }
}
```

## 3. Installation

### 3.1 Add the dependency

```groovy
implementation 'com.scopetechnology:sdk:1.1.9'
```

### 3.2 Build settings

- **compileSdk** 36 or later is required since 1.1.6: the SDKs are built against API 36 and their AAR metadata says so, and a lower `compileSdk` fails the build at `checkAarMetadata`, naming the artifact.
- **minSdk** 24 is the SDK's floor. The demo app uses 27 because Wellness needs it; use 27 if you include Wellness.
- **targetSdk** stays your choice; the demo app targets 35.
- The Wellness SDK ships native libraries that need legacy packaging:

```groovy
android {
    packagingOptions {
        jniLibs {
            useLegacyPackaging = true
        }
    }
}
```

- The SDKs ship their own R8 keep rules. Minified release builds need no extra configuration.

### 3.3 Verify the installation

After `ScopeSDK.start`, `ScopeSDK.getDiagnostics()` reports `isInitialized = true` and `smartDriveVersion = "1.6.9"`. The demo app shows this as a status line reading "SmartDrive 1.6.9: ready to record", or "waiting for" followed by whatever is still missing.

## 4. Required app configuration

### Permissions at a glance

The SDK tells you which runtime permissions your configuration needs on the device it is running on:

```kotlin
val required: List<String> = ScopeSDK.requiredPermissions(configuration)
```

Recording is gated on the same list, so the permissions you request and the permissions the SDK waits for are always the same set.

| Permission | Required when |
|---|---|
| `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION` | Always. Android 12 requires both in one request. |
| `ACCESS_BACKGROUND_LOCATION` | Android 10 and later. Ask for it in its own dialog, after foreground location, as Android 11 and later require. |
| `ACTIVITY_RECOGNITION` | Android 10 and later, in `SMART` mode. Beacon-gated recording does not use it. |
| `POST_NOTIFICATIONS` | Android 13 and later, for the recording notification. |
| `READ_PHONE_STATE` | Only when phone-call distraction detection is on, or the speaker-off-after-call setting is on. |
| `BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT` | Android 12 and later, in `BEACON` mode. |

### 4.1 Manifest

The SDKs declare the permissions they always need in their own manifests. Two your app declares itself, because they depend on your configuration: `POST_NOTIFICATIONS`, and `READ_PHONE_STATE` if you turn phone-call detection on. The demo app's manifest is the reference.

### 4.2 Requesting permissions

The app decides only the order. The demo requests location first, background location in a dialog of its own, then activity recognition, Bluetooth, phone state and notifications, requesting the next missing group each time its main screen resumes and calling `ScopeSDK.permissionsChanged()` once nothing is missing. Copy its `PermissionsUtil.kt`.

### 4.3 Battery optimisation

Dependable trip detection needs the app excluded from battery optimisation, which is a device setting rather than a permission. The SDK reports the state in its diagnostics and marks it in the health snapshot. Guidance per manufacturer is in the [SmartDrive framework page, section 1.2.4](https://github.com/scopetech/Mobile-Public/wiki/Android-SmartDrive-framework#124-battery-optimisation).

### 4.4 Notifications

The SDK posts its own notifications: the foreground recording notification, and optional distracted-driver and old-trip reminders behind typed configuration switches. Your app supplies the activity to open when the user taps them (`notificationActivity`) and nothing else.

### 4.5 Logging

The SDKs log through Timber. Plant a tree in your `Application` class or SDK logs go nowhere; `ScopeSDK.getMissingProtocols()` reports a missing tree. The demo's `FileLoggingTree` writes to files the user can share with support.

## 5. Usage in code

### 5.1 Import

```kotlin
import com.scope.sdk.ScopeSDK
import com.scope.sdk.ScopeHost
import com.scope.sdk.ScopeConfiguration
import com.scope.mhub.tripwrapper.SmartDriveConfiguration   // engine settings, when you change any
```

### 5.2 Choose an integration style

Trip recording can be integrated three ways. **New apps should use the ScopeSDK facade.**

| Style | What it is | Use it when |
|---|---|---|
| **ScopeSDK facade** ✅ *recommended* | `com.scopetechnology:sdk`. One host class, one typed configuration, five calls. The facade owns ordering, gating, the vehicle, permissions and trip events. | **New integrations**, and any app that also wants PortalAPI, BLE or Wellness. Least code, hardest to get wrong. |
| **TripWrapper facade** | `com.scopetechnology:smartdrive` alone. The same calls and types as `ScopeSDK`, at `com.scope.mhub.TripWrapper`, without the other SDKs. Reference: the demo's [`individual_sdks` branch](https://github.com/scopetech/SmartDriveDemo-Android/tree/individual_sdks). | Your app needs trips only, or ships its own Portal and BLE integrations. |
| **Direct `SCPSmartDriveManager`** *(legacy)* | Your app writes engine preferences, starts the recording service, registers broadcast receivers and drives sending itself. | Existing integrations only. Migrate off this with the [migration guide](https://github.com/scopetech/Mobile-Public/wiki/Android-TripWrapper-Migration-Guide). |

Unlike iOS, where the ScopeSDK facade is a source file copied into each app, on Android both facades ship inside the artifacts. There is nothing to copy and nothing to keep in sync.

### 5.3 Recording a trip

The five lifecycle calls, where the demo makes them:

| Call | Where |
|---|---|
| `ScopeSDK.initialize(context, host)` | `Application.onCreate`, after PortalAPI is initialised, in every process. Restores the configuration the last `start` accepted, so recording resumes at once after a reboot or a service restart. |
| `ScopeSDK.start(context, configuration, host)` | `Application.onCreate`, right after `initialize`, before login and before any permission dialog; again whenever the settings change. Equal settings change nothing. |
| `ScopeSDK.authenticated()` | After a successful login. Safe to repeat. |
| `ScopeSDK.permissionsChanged()` | Once every permission in `requiredPermissions` is granted. |
| `ScopeSDK.logout()` | On logout, next to `BasePortalApi.logout()`. Clears the vehicle and local trips. |

Trips arrive through four main-thread callbacks, `onTripStarted`, `onTripUpdated`, `onTripEnded` and `onTripSent`; Java hosts implement `TripListener`; Compose screens collect `tripState` and `tripCounts`. `ScopeSDK.stop()` pauses recording and keeps local trips; `authenticated()` arms it again. An app without PortalAPI passes the vehicle it selects, with its unit type, to `ScopeSDK.vehicleSelected(unitSerialNumber, unitType)`; an app on PortalAPI writes no vehicle code.

### 5.4 Other frameworks

- **PortalAPI Base** handles login and selects the vehicle. It announces the selected vehicle to the SDK on the shared event bus, so the app relays nothing. [Framework page](https://github.com/scopetech/Mobile-Public/wiki/Android-PortalApiBase-framework).
- **BLE** is needed in `BEACON` mode: configure the beacon manager, start the scanner service after permissions, pair a beacon to the vehicle. [Framework page](https://github.com/scopetech/Mobile-Public/wiki/Android-SBeacon-Framework).
- **Wellness** fetches its licence key from the Portal's mobile settings and needs the camera permission. [Framework page](https://github.com/scopetech/Mobile-Public/wiki/Android-Wellness-framework-documentation-‐-15th-September,-2025).

## 6. Using the SDKs individually

An app that needs only some of the SDKs depends on them directly, at the versions the consolidated SDK bundles:

```groovy
implementation 'com.scopetechnology:shared-classes:1.1.7'
implementation 'com.scopetechnology:smartdrive:1.6.9'
implementation 'com.scopetechnology:portal-api-base:1.2.9'
implementation 'com.scopetechnology:ble:1.5.6'
implementation 'com.scopetechnology:wellness:1.1.4'
```

With SmartDrive alone, integrate at `com.scope.mhub.TripWrapper`; see [Android TripWrapper SDK](https://github.com/scopetech/Mobile-Public/wiki/Android-TripWrapper-SDK). The demo's [`individual_sdks` branch](https://github.com/scopetech/SmartDriveDemo-Android/tree/individual_sdks) is this setup in working form. Do not mix the consolidated artifact with individual ones.

## 7. Updating the package

Bump the one version and rebuild. Confirm what resolved with `./gradlew :app:dependencies --configuration debugRuntimeClasspath`.

| Consolidated SDK | Date | SmartDrive | PortalAPI Base | BLE | Wellness | Shared classes |
|---|---|---|---|---|---|---|
| 1.1.9 | 12 Oct 2026 | 1.6.9 | 1.2.9 | 1.5.6 | 1.1.4 | 1.1.7 |
| 1.1.8 | 12 Oct 2026 | 1.6.8 | 1.2.9 | 1.5.6 | 1.1.4 | 1.1.7 |
| 1.1.7 | 9 Oct 2026 | 1.6.7 | 1.2.9 | 1.5.6 | 1.1.4 | 1.1.7 |
| 1.1.6 | 8 Oct 2026 | 1.6.6 | 1.2.9 | 1.5.6 | 1.1.4 | 1.1.7 |
| 1.1.5 | 1 Oct 2026 | 1.6.5 | 1.2.9 | 1.5.5 | 1.1.4 | 1.1.6 |

1.1.9 brings SmartDrive 1.6.9, whose `retryFailedTrips()` is a manual send: it also sends failed trips while `resendFailedTrips` is off, and trips quarantined after repeated backend rejects; nothing to change in the app. 1.1.8 brings SmartDrive 1.6.8 with `ScopeSDK.confirmProcessingTrips`: an app that shows trips fetched from the Portal next to the processing count calls it before the fetch, `confirmProcessingTrips { fetchTrips() }`, so the two agree; the SDK also runs the check on every return to the foreground, so an app without such a screen changes nothing. 1.1.7 brings SmartDrive 1.6.7, whose `tripCounts` flow stays current through the SDK's own trip deletions and logout; nothing to change in the app. 1.1.6 is the first version that requires `compileSdk` 36 (section 3.2). It adds `ScopeSDK.initialize`, so after updating call it from `Application.onCreate` before `start`; the old sequence keeps working without the restore.

What each SmartDrive version changed is in the [SmartDrive release notes](https://github.com/scopetech/Mobile-Public/wiki/Android-SmartDrive-framework-%E2%80%90-Release-Notes).

## 8. Troubleshooting

**Authentication and resolution**
- `Could not resolve com.scopetechnology:sdk`, or a 401: the token lacks `read:packages`, is not SSO-authorised, or the repository block is missing from the root `build.gradle`. Property names are `github_username` and `github_key`.
- Duplicate class errors: the consolidated artifact and an individual SDK are both on the classpath. Use one or the other.

**Build errors**
- `checkAarMetadata` fails because a `com.scopetechnology` dependency "requires libraries and applications that depend on it to compile against version 36 or later": raise `compileSdk` to 36, section 3.2.
- Native library errors around Wellness: add the `useLegacyPackaging` block from section 3.2.

**Runtime**
- The status line says "waiting for": `ScopeSDK.getDiagnostics().missingProtocols` and `missingPermissions` name exactly what is missing. The common ones are no session yet, no vehicle announced yet, no Timber tree, and background location not granted.
- No SDK log lines at all: no Timber tree is planted.
- A trip failed to upload and never retried: `resendFailedTrips` is off by default. Turn it on, or offer a button that calls `ScopeSDK.retryFailedTrips()`, which sends failed and quarantined trips whatever the setting says (SmartDrive 1.6.9).
- A short test trip vanished: trips under 102 metres are discarded at trip end. Walk or drive further.
- Trips stop on some phones after a while: battery optimisation, section 4.3. The health snapshot marks it with a warning.

## 9. Framework documentation

- **SmartDrive** — [Android SmartDrive framework](https://github.com/scopetech/Mobile-Public/wiki/Android-SmartDrive-framework) (direct manager API) · [Release notes](https://github.com/scopetech/Mobile-Public/wiki/Android-SmartDrive-framework-%E2%80%90-Release-Notes)
- **TripWrapper** — [SDK reference](https://github.com/scopetech/Mobile-Public/wiki/Android-TripWrapper-SDK) · [Migration guide](https://github.com/scopetech/Mobile-Public/wiki/Android-TripWrapper-Migration-Guide)
- **PortalAPI Base** — [Android PortalApiBase framework](https://github.com/scopetech/Mobile-Public/wiki/Android-PortalApiBase-framework)
- **BLE** — [Android SBeacon framework](https://github.com/scopetech/Mobile-Public/wiki/Android-SBeacon-Framework)
- **Wellness** — [Android Wellness framework](https://github.com/scopetech/Mobile-Public/wiki/Android-Wellness-framework-documentation-‐-15th-September,-2025)

## 10. Integration guides

**Simplified integration** — the recommended path, step by step:
- [Android Simplified SDK Integration](https://github.com/scopetech/Mobile-Public/wiki/Android-Simplified-SDK-Integration)

**Demo app** — a complete worked integration, smart and beacon, with a per-component reference:
- [SmartDriveDemo Android — App Overview](https://github.com/scopetech/Mobile-Public/wiki/SmartDriveDemo-Android-%E2%80%94-App-Overview)
- [SmartDriveDemo-Android repository](https://github.com/scopetech/SmartDriveDemo-Android)

**Session & app lifecycle** — keep users logged in and recording across screen-off, background and process death:
- [Android Session and App Lifecycle Management](https://github.com/scopetech/Mobile-Public/wiki/Android-Session-and-App-Lifecycle-Management)

**Diagnostics** — what the SDK can tell you and support about an integration:
- [Android Diagnostics and Health Snapshot](https://github.com/scopetech/Mobile-Public/wiki/Android-Diagnostics-and-Health-Snapshot)

**Support** — support@scopetechnology.com
