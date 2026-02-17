## 1. Overview

TripWrapper is a Swift SDK that acts as the integration layer between your iOS application and the SCPSmartDrive trip-recording framework. It handles the full trip lifecycle — detection, recording, validation, and server upload — so your application code stays clean and focused on user experience.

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

⚠️  Critical rule: only TripWrapper may register as SCPSmartDriveManagerDelegate. Registering any other class as a delegate for trip lifecycle events will cause missed or duplicate callbacks.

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

