## 1. Overview

**TripWrapper** is a Swift SDK that acts as the integration layer between your iOS application and the SCPSmartDrive trip-recording framework. It handles the full trip lifecycle — detection, recording, validation, and server upload — so your application code stays clean and focused on user experience.

### 1.1. What TripWrapper Does
* Implements SCPSmartDriveManagerDelegate so your app code never needs to
* Automatically detects trip start and stop events
* Validates, packages, and uploads trip data to your server
* Retries failed uploads without any app-side logic
* Delivers trip lifecycle events to your app via a simple delegate
* Routes push notifications through an optional delegate

### 1.2. Architecture
TripWrapper sits between the SCPSmartDrive SDK and your application, acting as the single owner of all trip-related SDK callbacks.

<img width="472" height="202" alt="image" src="https://github.com/user-attachments/assets/c0654f03-3dec-494d-a644-84005fbb8eca" />

⚠️  **Critical rule**: only TripWrapper may register as SCPSmartDriveManagerDelegate. Registering any other class as a delegate for trip lifecycle events will cause missed or duplicate callbacks.

## 2. Requirements

<img width="472" height="135" alt="image" src="https://github.com/user-attachments/assets/787bf4fb-0083-4486-8038-de222bd322be" />

### 2.1 Required Entitlements & Permissions

Add the following keys to your **Info.plist**:

<img width="472" height="123" alt="image" src="https://github.com/user-attachments/assets/72ceef82-7709-4426-9ca7-7abe775e8fe7" />

In your Xcode target → **Signing & Capabilities**, enable:
* Background Modes → Location updates
* Background Modes → Background fetch

## 3. Quick Start

### Step 1 — Create a coordinator class

Create a single class that implements all required TripWrapper protocols. A coordinator pattern keeps the bridge code isolated from your business logic.

<img width="472" height="827" alt="image" src="https://github.com/user-attachments/assets/0946c573-8f75-4cce-a240-6c2ce7eff404" />

### Step 2 — Initialise in AppDelegate

<img width="472" height="561" alt="image" src="https://github.com/user-attachments/assets/4178c607-fede-4c34-9137-0cc4bc1a05aa" />

### Step 3 — Handle trip events

<img width="472" height="425" alt="image" src="https://github.com/user-attachments/assets/b8d31e64-41a6-40d9-b03d-5b211b871088" />

## 4. Protocol Reference

TripWrapper uses a protocol-based design. Each protocol has a single responsibility and must be satisfied at initialisation time unless marked optional.

<img width="594" height="172" alt="Screenshot 2026-02-17 at 16 50 59" src="https://github.com/user-attachments/assets/fc1faa46-828e-455f-9c58-9b426ac9d916" />

### 4.1 APIManagerProtocol

Bridges TripWrapper's outbound API calls to your networking layer.

<img width="472" height="224" alt="image" src="https://github.com/user-attachments/assets/49602e97-3765-429f-bc87-47ac8df8b707" />

### 4.2 DeviceIDProvider

Supplies the unique identifier that links each trip to a physical device.

<img width="472" height="102" alt="image" src="https://github.com/user-attachments/assets/e928953b-9193-4c07-b7e1-f1ceab652d03" />

### 4.3 TripConfigProvider

Controls trip recording and upload behaviour. TripWrapper queries these values at runtime so you can change them without re-initialising.

<img width="472" height="305" alt="image" src="https://github.com/user-attachments/assets/f745239b-2973-46ac-be21-6b5158a16736" />

### 4.4 LoggingProtocol

Routes TripWrapper internal events to your app’s logging infrastructure.

<img width="472" height="123" alt="image" src="https://github.com/user-attachments/assets/de2a5bd3-5ed8-4ae4-9e9a-32d7238b2293" />

### 4.5 TripWrapperDelegate

Delivers trip lifecycle events to your application. Set **TripWrapper.shared.delegate** before any trips can start.

<img width="472" height="204" alt="image" src="https://github.com/user-attachments/assets/9e1b35d1-1759-469b-ab3b-e0ba7cb776c5" />

### 4.6 TripNotificationDelegate (Optional)

All methods are **@objc optional**. Implement only the notifications your app needs. TripWrapper checks configuration before calling each method.

<img width="472" height="285" alt="image" src="https://github.com/user-attachments/assets/4ae34f76-2916-43a0-891a-0160df151580" />

## 5. TripRecord Data Model

TripRecord is the read-only data object passed to your delegate and returned by all query methods.

<img width="472" height="284" alt="image" src="https://github.com/user-attachments/assets/252d26c6-795f-488f-9725-9f4888ea8792" />

## 6. TripWrapper API Reference

### 6.1 Initialisation

<img width="472" height="162" alt="image" src="https://github.com/user-attachments/assets/11a26674-c20a-4741-b10b-faa29f470ce9" />

Call once, early in your application lifecycle. Calling initialize() a second time is a no-op.

### 6.2 Trip Access

<img width="472" height="225" alt="image" src="https://github.com/user-attachments/assets/75eda950-77f8-4209-9aef-715bcb6f74d4" />

Call once, early in your application lifecycle. Calling initialize() a second time is a no-op.


### 6.3 Trip Actions

<img width="472" height="203" alt="image" src="https://github.com/user-attachments/assets/e56ba412-bf61-4874-b346-8c0ae6f2a32d" />

### 6.4 Diagnostics

<img width="472" height="244" alt="image" src="https://github.com/user-attachments/assets/c7ce6415-23e7-4063-8f82-452fac6a7261" />

## 7. Migrating from Direct SCPSmartDrive Integration

If your app previously used SCPSmartDriveManagerDelegate directly, follow this guide to migrate cleanly.

## 7.1 Key Rule

<img width="472" height="44" alt="image" src="https://github.com/user-attachments/assets/3ccce251-f6ef-40c5-b94d-77be43f559bd" />

## 7.2 Migration Steps

1. Remove all SCPSmartDriveManagerDelegate conformances except TripWrapper’s
2. Remove any addNewDelegateObject() calls that register non-TripWrapper objects for trip events
3. Remove all local trip sending, retry, and lifecycle logic (TripWrapper owns this now)
4. Create your TripCoordinator class implementing all TripWrapper protocols
5. Call TripWrapper.shared.initialize() in AppDelegate
6. Implement TripWrapperDelegate on AppDelegate (or a dedicated class)
7. Replace all SCPSmartDriveManager trip access calls with TripWrapper equivalents

## 7.3 API Mapping

<img width="472" height="156" alt="image" src="https://github.com/user-attachments/assets/568ca2df-67bd-442b-82d4-ada8cde3c962" />

## 8. Integration Checklist

Use this checklist before submitting your integration for review.

<p style="margin: 0.0px 0.0px 5.0px 0.0px; font: 14.0px Arial; color: #2560a7"><b>Installation</b></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 2.0px 0.0px; font: 11.0px Arial; color: #141414"><span style="font: 10.0px 'Times New Roman'; color: #000000"></span>All Swift packages are added to the project</li>
<li style="margin: 0.0px 0.0px 2.0px 0.0px; font: 11.0px Arial; color: #141414"><span style="font: 10.0px 'Times New Roman'; color: #000000"></span>Info.plist contains NSLocationAlwaysAndWhenInUseUsageDescription</li>
<li style="margin: 0.0px 0.0px 2.0px 0.0px; font: 11.0px Arial; color: #141414"><span style="font: 10.0px 'Times New Roman'; color: #000000"></span>Background Modes: Location updates and Background fetch enabled</li>
</ul>
<p style="margin: 0.0px 0.0px 15.0px 0.0px; font: 10.0px 'Times New Roman'; color: #000000; min-height: 11.0px"><br></p>
<p style="margin: 0.0px 0.0px 5.0px 0.0px; font: 14.0px Arial; color: #2560a7"><b>Initialisation</b></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 2.0px 0.0px; font: 11.0px Arial; color: #141414"><span style="font: 10.0px 'Times New Roman'; color: #000000"></span>TripWrapper.shared.initialize() called in didFinishLaunchingWithOptions</li>
<li style="margin: 0.0px 0.0px 2.0px 0.0px; font: 11.0px Arial; color: #141414"><span style="font: 10.0px 'Times New Roman'; color: #000000"></span>All four required protocols provided (APIManager, Logger, DeviceID, Config)</li>
<li style="margin: 0.0px 0.0px 2.0px 0.0px; font: 11.0px Arial; color: #141414"><span style="font: 10.0px 'Times New Roman'; color: #000000"></span>TripWrapper.shared.delegate set before any trip can start</li>
</ul>
<p style="margin: 0.0px 0.0px 15.0px 0.0px; font: 10.0px 'Times New Roman'; color: #000000; min-height: 11.0px"><br></p>
<p style="margin: 0.0px 0.0px 5.0px 0.0px; font: 14.0px Arial; color: #2560a7"><b>Architecture</b></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 2.0px 0.0px; font: 11.0px Arial; color: #141414"><span style="font: 10.0px 'Times New Roman'; color: #000000"></span>Only TripWrapper implements SCPSmartDriveManagerDelegate</li>
<li style="margin: 0.0px 0.0px 2.0px 0.0px; font: 11.0px Arial; color: #141414"><span style="font: 10.0px 'Times New Roman'; color: #000000"></span>No addNewDelegateObject() calls for other classes in trip lifecycle</li>
<li style="margin: 0.0px 0.0px 2.0px 0.0px; font: 11.0px Arial; color: #141414"><span style="font: 10.0px 'Times New Roman'; color: #000000"></span>No local trip sending or retry logic in app code</li>
</ul>
<p style="margin: 0.0px 0.0px 15.0px 0.0px; font: 10.0px 'Times New Roman'; color: #000000; min-height: 11.0px"><br></p>
<p style="margin: 0.0px 0.0px 5.0px 0.0px; font: 14.0px Arial; color: #2560a7"><b>Notifications (if applicable)</b></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 2.0px 0.0px; font: 11.0px Arial; color: #141414"><span style="font: 10.0px 'Times New Roman'; color: #000000"></span>Notification permission requested at app launch</li>
<li style="margin: 0.0px 0.0px 2.0px 0.0px; font: 11.0px Arial; color: #141414"><span style="font: 10.0px 'Times New Roman'; color: #000000"></span>TripNotificationDelegate checks application state before scheduling</li>
<li style="margin: 0.0px 0.0px 2.0px 0.0px; font: 11.0px Arial; color: #141414"><span style="font: 10.0px 'Times New Roman'; color: #000000"></span>cancelTripEndNotification() implemented if scheduleTripEndNotification() is</li>
</ul>
<p style="margin: 0.0px 0.0px 15.0px 0.0px; font: 10.0px 'Times New Roman'; color: #000000; min-height: 11.0px"><br></p>
<p style="margin: 0.0px 0.0px 5.0px 0.0px; font: 14.0px Arial; color: #2560a7"><b>Testing</b></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 2.0px 0.0px; font: 11.0px Arial; color: #141414"><span style="font: 10.0px 'Times New Roman'; color: #000000"></span>TripWrapper.shared.getDiagnostics().isHealthy returns true</li>
<li style="margin: 0.0px 0.0px 2.0px 0.0px; font: 11.0px Arial; color: #141414"><span style="font: 10.0px 'Times New Roman'; color: #000000"></span>TripWrapper.shared.getMissingProtocols() returns empty array</li>
<li style="margin: 0.0px 0.0px 2.0px 0.0px; font: 11.0px Arial; color: #141414"><span style="font: 10.0px 'Times New Roman'; color: #000000"></span>A full trip (start → drive → stop → upload) verified on a real device</li>
<li style="margin: 0.0px 0.0px 2.0px 0.0px; font: 11.0px Arial; color: #141414"><span style="font: 10.0px 'Times New Roman'; color: #000000"></span>Failed trip retry verified (disable network, complete trip, re-enable)</li>
<li style="margin: 0.0px 0.0px 2.0px 0.0px; font: 11.0px Arial; color: #141414"><span style="font: 10.0px 'Times New Roman'; color: #000000"></span>Background notification verified with app in background</li>
</ul>
<p style="margin: 0.0px 0.0px 15.0px 0.0px; font: 10.0px 'Times New Roman'; color: #000000; min-height: 11.0px"><br></p>
<p style="margin: 0.0px 0.0px 5.0px 0.0px; font: 14.0px Arial; color: #2560a7"><b>Logging</b></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 2.0px 0.0px; font: 11.0px Arial; color: #141414"><span style="font: 10.0px 'Times New Roman'; color: #000000"></span>LoggingProtocol implementation routes all events to your log store</li>
<li style="margin: 0.0px 0.0px 2.0px 0.0px; font: 11.0px Arial; color: #141414"><span style="font: 10.0px 'Times New Roman'; color: #000000"></span>Diagnostic report generation tested and output reviewed</li>
</ul>
<p style="margin: 0.0px 0.0px 2.0px 0.0px; font: 10.0px 'Times New Roman'; color: #000000; min-height: 11.0px"><br></p>
<br class="Apple-interchange-newline">
<img width="472" height="29" alt="image" src="https://github.com/user-attachments/assets/e5db8f1f-2a14-4d4c-8e8a-2ec949b162e7" />
