# iOS Consolidated SPM documentation

This document describes how the ScopeTechnology framework ConsolidatedSPM-iOS works and how to integrate it into your application.

****ConsolidatedSPM-iOS**** is a Swift Package that provides unified access to multiple framework dependencies:

* **BLEFramework** - Bluetooth Low Energy functionality
* **SCPSmartDrive** - SmartDrive integration
* **SDApiManager** - API management
* **BiosenseSignal** - Biosense signal processing
* **Wellness_iOS** - Wellness features
* **TripWrapper_iOS** - Trip lifecycle management (detection, recording, upload, and retry)

> **Recording modes.** Trips are recorded in one of two modes: **Smart** (no extra hardware — the phone detects driving) or **Beacon / mHub** (a Scope BLE device in the vehicle). Which mode you build for affects the permissions and configuration below.

## Table of Contents

1. [Quick start](#1-quick-start)
2. [Prerequisites & authentication](#2-prerequisites--authentication)
3. [Installation](#3-installation)
4. [Required App Configuration](#4-required-app-configuration)
5. [Usage in Code](#5-usage-in-code)
6. [Coexistence with CocoaPods](#6-coexistence-with-cocoapods)
7. [Updating the Package](#7-updating-the-package)
8. [Troubleshooting](#8-troubleshooting)
9. [Framework Documentation](#9-framework-documentation)
10. [Integration Guides](#10-integration-guides)

---

## 1. Quick start

The happy path from zero to a recorded trip. Each step links to its detailed section; skim
it if you're experienced, follow the links if you're new.

1. **Get org access + authenticate GitHub in Xcode** so the private package resolves — [§2](#2-prerequisites--authentication).
2. **Add the package** `ConsolidatedSPM-iOS` and its products to your target — [§3](#3-installation).
3. **Declare permissions & capabilities** (Info.plist keys, Background Modes, BGTask identifiers) — [§4](#4-required-app-configuration).
4. **Choose your integration style** — for new apps, the **ScopeSDK façade** (recommended) — [§5.2](#52-choose-an-integration-style).
5. **Arm recording after login + account fetch** so the vehicle's unit serial is set before a trip starts — [§5.3](#53-recording-a-trip).
6. **Record a trip on a real device** (automotive detection does not work in the Simulator) and verify it in the diagnostic log.

> For a complete, running example of all of the above, see the
> [SmartDriveDemo — App Overview](https://github.com/scopetech/Mobile-Public/wiki/SmartDriveDemo-—-App-Overview)
> and the [SmartDriveDemo-iOS repository](https://github.com/scopetech/SmartDriveDemo-iOS).

---

## 2. Prerequisites & authentication

You need a GitHub account with access to the **`scopetech`** organization — contact your
Scope Technology representative to be added as a collaborator. The `ConsolidatedSPM-iOS`
repository is **private**, so you must configure GitHub authentication in Xcode **before**
adding the package (Step 3), or the URL will fail to resolve.

### 2.1 Create a Personal Access Token (PAT)

1. Sign in to GitHub and go to **Settings → Developer settings → Personal access tokens → Tokens (classic)**.
2. Click **Generate new token (classic)**.
3. Set a name (e.g., `Xcode SPM access`) and an expiration.
4. Enable at least the following scope:
   - `repo` — required for read access to private repositories.
5. Click **Generate token** and **copy the value immediately**. GitHub will not show it again.

### 2.2 Authorize SSO (if your organization requires it)

If the `scopetech` organization enforces SAML SSO, your PAT must be authorized separately:

1. After creating the token, find it in the tokens list.
2. Next to `scopetech`, click **Authorize** and complete the SSO flow.

Without this step, the token will appear valid but every package fetch will fail with a 403.

### 2.3 Add your GitHub account to Xcode

1. In Xcode, open **Settings → Accounts**.
2. Click the **+** button at the bottom-left and choose **GitHub**.
3. Enter your GitHub username and paste the **PAT as the password**.
4. Click **Sign In**.

You should now see your GitHub account listed under Accounts. Xcode will use this credential when resolving Swift packages from `github.com/scopetech/...`.

### 2.4 SSH alternative (optional, for CI environments)

If you prefer SSH (recommended for CI runners and headless build agents):

1. Generate an SSH key pair if you don't have one: `ssh-keygen -t ed25519 -C "your_email@example.com"`.
2. Add the public key to your GitHub account under **Settings → SSH and GPG keys**.
3. If your org enforces SSO, click **Configure SSO** next to the new key and authorize `scopetech`.
4. Test access: `ssh -T git@github.com`.

When using SSH, choose the SSH URL in installation Step 3 below.

---

## 3. Installation

### 3.1 Add the ConsolidatedSPM-iOS dependency in Xcode

**Step 1.** Open your project in Xcode. If your project uses CocoaPods, open the `.xcworkspace` file (not `.xcodeproj`) so the package is visible to all workspace targets.

**Step 2.** From the menu, choose **File → Add Package Dependencies…**

**Step 3.** In the search bar (top right of the dialog), enter the repository URL:

**HTTPS (recommended for individual developers):**

```
https://github.com/scopetech/ConsolidatedSPM-iOS.git
```

**SSH (recommended for CI):**

```
git@github.com:scopetech/ConsolidatedSPM-iOS.git
```

For the differences between HTTPS and SSH remotes, see the [GitHub documentation on remote repositories](https://docs.github.com/en/get-started/git-basics/about-remote-repositories).

**Step 4.** Configure the dependency rule:

- **Recommended:** select **Up to Next Major Version** with starting version **`1.0.0`**.
- This will pull bug fixes and new features automatically. The version will update across any `1.x.x` release, but not to `2.0.0`.

**Step 5.** Choose the target(s) the package products should be added to, then click **Add Package**. Wait for Xcode to finish resolving and downloading the dependency.

### 3.2 Verify installation

1. In the **Project Navigator** (left sidebar), select your project (the blue icon at the top).
2. In the project editor, select the project (not a target) from the left section.
3. Open the **Package Dependencies** tab.
4. You should see `ConsolidatedSPM-iOS` listed with its resolved version.
5. Open the **General** tab for each target you intend to use the SDK in, and confirm the relevant package products appear under **Frameworks, Libraries, and Embedded Content**. If a target is missing the dependency, add it manually here.

If the package failed to resolve, see [Troubleshooting](#8-troubleshooting).

---

## 4. Required App Configuration

The frameworks in this package use Bluetooth, location, motion, notifications, and background execution. Your app **must** declare the corresponding usage descriptions, capabilities, and background task identifiers — otherwise the SDK will fail at runtime even if the build succeeds. Some of these are Info.plist keys, some are runtime prompts, and one (Background App Refresh) is a device setting the user controls — see the table below.

### Permissions at a glance

| Capability | Set / requested via | Needed for | If missing or off |
|---|---|---|---|
| Location — **Always + Precise** | Info.plist keys (§4.1) + runtime prompt, escalated to Always (§4.4) | All background trip recording | No background trips |
| Motion & Fitness | `NSMotionUsageDescription` + runtime prompt | Trip detection (smart mode), driving events | Trips not detected reliably |
| Bluetooth | `NSBluetooth…` keys (§4.1) + runtime prompt | **Beacon mode only** | No beacon trips |
| Notifications | Runtime prompt (§4.6) | Trip start / end alerts | No trip notifications |
| Background Modes | Signing & Capabilities (§4.2) | Background execution | SDK fails at runtime |
| BGTaskScheduler identifiers | Info.plist (§4.3) | Scheduling periodic tasks | Scheduling fails (`error 3`) |
| **Background App Refresh** | **Device setting — not a prompt** (§4.5) | Periodic tasks actually *running* (retry, upload, periodic check) | Periodic background work never runs |

### 4.1 Info.plist usage descriptions

Add the following keys to your `Info.plist`. Use copy that is appropriate for your app — these strings are shown to end users in iOS permission prompts.

```
<key>NSBluetoothAlwaysUsageDescription</key>
<string>This app uses Bluetooth to detect your vehicle.</string>

<key>NSBluetoothPeripheralUsageDescription</key>
<string>This app needs to collect and display the data sent from the device.</string>

<key>NSLocationWhenInUseUsageDescription</key>
<string>This app uses your location to record trips.</string>

<key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
<string>This app records trips automatically in the background.</string>

<key>NSMotionUsageDescription</key>
<string>This app uses motion data to detect driving.</string>
```

> **Note:** The two `NSBluetooth…` keys are only required if you use **beacon mode**. Smart (no-BLE) mode does not need Bluetooth.

### 4.2 Background Modes

In the target's **Signing & Capabilities** tab, add the **Background Modes** capability and enable:

- bluetooth-central
- fetch
- location
- remote-notification

### 4.3 BGTaskScheduler identifiers

The SDK schedules background tasks using `BGTaskScheduler`. Every identifier the SDK schedules must be declared in your `Info.plist` under `BGTaskSchedulerPermittedIdentifiers`, otherwise scheduling fails with `error 3 (notPermitted)`.

```
<key>BGTaskSchedulerPermittedIdentifiers</key>
<array>
    <string>com.scope.aio.periodicCheck</string>
</array>
```

### 4.4 Location authorization and accuracy

The Info.plist keys in §4.1 only allow the prompts to appear — the SDK still needs the user to grant the right **level** of access:

- **Always** authorization is required for background trip recording. With only **When In Use**, trips will not record while the app is backgrounded. Request When In Use first, then escalate to Always.
- **Precise / Full Accuracy** is required. If the user turns **Precise Location** off (reduced accuracy, iOS 14+), trips may not record. 

If either is missing, prompt the user to enable Always and Precise Location in iOS Settings. You can read the current state with `CLLocationManager.authorizationStatus` and `accuracyAuthorization`.

### 4.5 Background App Refresh

Background App Refresh is a **device setting** (Settings → General → Background App Refresh, and per app), **not** an Info.plist permission and **not** an in-app prompt. It controls whether iOS runs your app's background fetch and `BGTaskScheduler` work — the `fetch` mode (§4.2) and the identifiers in §4.3.

- **Trip detection still works with it off.** Location-triggered wake-ups (significant location change, region monitoring, Always location) relaunch the app even when terminated, independent of this setting — so a trip can still start.
- **Periodic background work needs it on.** The SDK's periodic task (`com.scope.aio.periodicCheck`) and the retry/upload/finalization it drives only run when Background App Refresh is enabled. With it off, pending uploads may not retry and periodic checks will not fire — background reliability degrades.

There is no API to request it, so detect its status and guide the user:

```swift
switch UIApplication.shared.backgroundRefreshStatus {
case .available:
    break                    // good
case .denied:
    // User has turned it off — prompt them to enable
    // Settings → General → Background App Refresh
    break
case .restricted:
    // Disabled by parental controls / MDM — the user cannot change it
    break
@unknown default:
    break
}
```

> **Recommendation:** treat Background App Refresh as required for dependable background trip recording and upload. Surface a message when it is `denied` so the user can re-enable it.

### 4.6 Notifications

Trip start / end notifications are delivered as local notifications, which require **runtime** authorization (there is no Info.plist key). Request it once during setup:

```swift
UNUserNotificationCenter.current().requestAuthorization(options: [.alert, .sound, .badge]) { granted, _ in
    // ...
}
```

If not granted, trip recording still works — only the start/end notifications are suppressed.

---

## 5. Usage in Code

### 5.1 Import

You can import all frameworks with a single import statement:

```swift
import ConsolidatedSPM
```

Alternatively, import individual frameworks if you only need a subset:

```swift
import BLEFramework
import SCPSmartDrive
import SDApiManager
import BiosenseSignal
import Wellness_iOS
import TripWrapper_iOS
```

### 5.2 Choose an integration style

Trip recording can be integrated three ways. **New apps should use the ScopeSDK façade** —
the others exist for existing integrations and lower-level control.

| Style | What it is | Use it when |
|---|---|---|
| **ScopeSDK façade** ✅ *recommended / latest* | Two files (`ScopeSDK.swift` copied verbatim + one app-written `AppScopeHost.swift`). Owns TripWrapper init and the protocol wiring for you. | **New integrations.** Least code, hardest to get wrong. |
| **TripWrapper coordinator** | You implement TripWrapper's protocols (API bridge, device ID, config, logging) on your own coordinator class and call `TripWrapper.initialize(...)`. This is the layer the façade automates. | You need lower-level control, or you already integrated this way. |
| **Direct SCPSmartDrive** *(legacy)* | Your app implements `SCPSmartDriveManagerDelegate` and drives trip sending/retry itself. | Legacy only — migrate off this. |

> **"Simplified" = the ScopeSDK façade.** It is the newest and recommended path; the
> coordinator and direct-delegate paths are the older, more manual alternatives it replaces.
> Full walkthrough: [iOS Simplified SDK Integration](https://github.com/scopetech/Mobile-Public/wiki/iOS-Simplified-SDK-Integration).
> Adopting TripWrapper from a direct SCPSmartDrive integration:
> [iOS TripWrapper Migration Guide](https://github.com/scopetech/Mobile-Public/wiki/iOS-TripWrapper-Migration-Guide).

### 5.3 Recording a trip

Recording is **automatic** once the SDK is configured and armed — you do not call a
"record trip" method. Trips start when driving is detected (smart mode) or a paired beacon
is in range (beacon/mHub mode), and are uploaded automatically. The essentials:

1. **Authenticate first.** No SDK feature works without a logged-in session (`SDApiManager.login`), and trips are tagged with the selected vehicle's **unit serial number**, which is set during account fetch (`SDApiManager.getAccountWithComplete`).
2. **Arm *after* account fetch.** Configure SmartDrive for your mode (smart vs beacon) and initialize the trip layer. With the façade this is `ScopeSDK.shared.start(configuration:host:)` then `ScopeSDK.shared.authenticated()`. Arming before the unit serial is set means trips cannot be matched to a vehicle.
3. **Grant permissions** — Always + Precise location and Motion (§4.4); beacon mode also needs Bluetooth.
4. **Stop on logout** — `ScopeSDK.shared.stop()` (façade) so recording doesn't continue for an unauthenticated user.

For the exact configuration setters (mode, autostart, end-trip timer, MOT, distracted
driving, realtime sending) and how to read the live trip (status, distance, duration,
speed), see the [iOS SmartDrive framework](https://github.com/scopetech/Mobile-Public/wiki/iOS-SmartDrive-framework)
page. For the end-to-end wiring, see the
[SmartDriveDemo — App Overview](https://github.com/scopetech/Mobile-Public/wiki/SmartDriveDemo-—-App-Overview).

### 5.4 Other frameworks

Each non-trip framework has its own initialization API — see the per-framework docs in
[Section 9](#9-framework-documentation) for API credentials, subscribing to events, and
delegates.

---

## 6. Coexistence with CocoaPods

If your app already uses CocoaPods, watch for the following:

- **Duplicate symbols.** If the SPM and a Pod both ship the same dependency (for example `SSKeychain`, `ZIPFoundation`, or `DTError`), the linker will fail with duplicate symbol errors. Pin the dependency to a single source — either remove it from your `Podfile`, or exclude it from the SPM target — but do not include both.
- **Same dependency, different versions.** Even when symbols don't collide outright, pulling a dependency in via both SPM and CocoaPods can cause subtle runtime issues. Prefer a single source of truth.
- **`use_frameworks!` vs static linkage.** If your `Podfile` uses static linkage, confirm your SPM products are compatible with that mode. Mixed linkage is supported but can surface module-map conflicts.

If you hit duplicate symbol errors, see [Troubleshooting](#8-troubleshooting).

---

## 7. Updating the Package

For a full list of releases and changelogs, see the [ConsolidatedSPM-iOS Releases](https://github.com/scopetech/ConsolidatedSPM-iOS/releases) page.

### Update to the latest version

1. In Xcode, choose **File → Packages → Update to Latest Package Versions**.
2. Xcode fetches the latest version compatible with your dependency rule.
3. Build to confirm everything still works.

### Update only ConsolidatedSPM-iOS

1. Open **Project → Package Dependencies**.
2. Right-click `ConsolidatedSPM-iOS` and choose **Update Package**.

### Check the current resolved version

1. Open **Project → Package Dependencies**.
2. The version is shown in the **Resolved Version** column.

---

## 8. Troubleshooting

### Authentication and resolution

| Symptom | Likely cause | Fix |
|---|---|---|
| `xcodebuild: error: Could not resolve package dependencies` with 401 / 403 | PAT missing, expired, or not SSO-authorized | Re-check Section 2. Confirm the token has `repo` scope and is SSO-authorized for `scopetech`. |
| "Authentication failed" prompt in Xcode | Wrong credentials in **Xcode → Settings → Accounts** | Remove the GitHub account and re-add it with a fresh PAT. |
| `Repository not found` | Your GitHub user is not a collaborator on the `scopetech` repos | Contact your Scope Technology representative to be added. |
| Resolution hangs forever | Stale package cache | `rm -rf ~/Library/Caches/org.swift.swiftpm` and **File → Packages → Reset Package Caches**. |

### Build errors

| Symptom | Likely cause | Fix |
|---|---|---|
| Duplicate symbol errors at link time | Same dependency provided by both SPM and a Pod | See [Section 6](#6-coexistence-with-cocoapods). Remove the duplicate from one source. |
| `No such module 'ConsolidatedSPM'` after a successful resolve | The package isn't added to that target | In the target's **General → Frameworks, Libraries, and Embedded Content**, add the relevant package product. |
| `Cannot find type 'X' in scope` after `import ConsolidatedSPM` | Umbrella import doesn't re-export the inner module | Import the framework directly (e.g., `import SCPSmartDrive`). |
| Build hangs indefinitely | `XCBBuildService` is stuck | `killall -9 XCBBuildService` and rebuild. |
| Archive succeeds, debug build fails (or vice versa) | Stale build artifacts | **Product → Clean Build Folder** (`⇧⌘K`), then rebuild. If the issue persists, delete `~/Library/Developer/Xcode/DerivedData`. |

### Runtime issues

| Symptom | Likely cause | Fix |
|---|---|---|
| Permission prompts never appear | Missing `Info.plist` usage descriptions | See [Section 4.1](#41-infoplist-usage-descriptions). |
| Background tasks never run | Background Modes capability not enabled, or BGTaskScheduler identifier not registered | See [Sections 4.2](#42-background-modes) and [4.3](#43-bgtaskscheduler-identifiers). |
| BLE features don't activate | `NSBluetoothAlwaysUsageDescription` missing or user denied permission | Verify the key is present and prompt the user to re-enable Bluetooth in iOS Settings. |

---

## 9. Framework Documentation

- **BLEFramework** — [iOS BLE framework](https://github.com/scopetech/Mobile-Public/wiki/iOS-SBeacon-Framework)
- **SCPSmartDrive** — [iOS SmartDrive framework](https://github.com/scopetech/Mobile-Public/wiki/iOS-SmartDrive-framework)
- **SDApiManager** — [iOS SDApiManager Framework](https://github.com/scopetech/Mobile-Public/wiki/iOS-SDApiManager-Framework)
- **BiosenseSignal** — the signal-processing framework that powers Wellness features
- **Wellness_iOS** — [iOS Wellness Framework](https://github.com/scopetech/Mobile-Public/wiki/iOS-Wellness-Framework)
- **TripWrapper_iOS** — [SDK Reference](https://github.com/scopetech/Mobile-Public/wiki/iOS-TripWrapper-SDK) · [Migration Guide](https://github.com/scopetech/Mobile-Public/wiki/iOS-TripWrapper-Migration-Guide) · [Demo app](https://github.com/scopetech/SmartDriveDemo-iOS)

---

## 10. Integration Guides

Beyond installation and per-framework APIs, these guides cover how to build your app correctly around the SDKs. They apply across frameworks, for both native iOS and Flutter.

**Demo app** — a complete worked integration (smart **and** beacon / mHub) and a per-component reference:
- [SmartDriveDemo — App Overview](https://github.com/scopetech/Mobile-Public/wiki/SmartDriveDemo-—-App-Overview)
- [SmartDriveDemo-iOS repository](https://github.com/scopetech/SmartDriveDemo-iOS)

**Session & app lifecycle** — keep users logged in and recording across screen-off, background, and termination:
- [iOS Session & App Lifecycle Management](https://github.com/scopetech/Mobile-Public/wiki/iOS-Session-and-App-Lifecycle-Management)
- [Flutter Session & App Lifecycle Management](https://github.com/scopetech/Mobile-Public/wiki/Flutter-Session-and-App-Lifecycle-Management)

**Diagnostic logs & export** — capture and export logs for support:
- [iOS Diagnostic Logs & Export](https://github.com/scopetech/Mobile-Public/wiki/iOS-Diagnostic-Logs-&-Export)
- [Flutter Diagnostic Logs & Export](https://github.com/scopetech/Mobile-Public/wiki/Flutter-Diagnostic-Logs-&-Export)

**Migration & integration guides:**
- [iOS Simplified SDK Integration](https://github.com/scopetech/Mobile-Public/wiki/iOS-Simplified-SDK-Integration) — the recommended (ScopeSDK façade) integration style; evergreen.
- [iOS TripWrapper Migration Guide](https://github.com/scopetech/Mobile-Public/wiki/iOS-TripWrapper-Migration-Guide) — adopting TripWrapper from a direct SCPSmartDrive integration.

**Release notes**:
- [All ConsolidatedSPM-iOS releases](https://github.com/scopetech/ConsolidatedSPM-iOS/releases)

**Earlier versioned migration guides:**
- ConsolidatedSPM 1.1.1 — [iOS](https://github.com/scopetech/Mobile-Public/wiki/Migrating-to-the-Scope-SDKs-%28ConsolidatedSPM-1.1.1%29-%E2%80%94-iOS) · [Flutter](https://github.com/scopetech/Mobile-Public/wiki/Migrating-to-the-Scope-SDKs-%28ConsolidatedSPM-1.1.1%29-%E2%80%94-Flutter)
