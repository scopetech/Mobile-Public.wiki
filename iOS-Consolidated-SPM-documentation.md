# iOS Consolidated SPM documentation - v1.0.0 (04 Sep, 2025)

This document describes how ScopeTechnology framework "ConsolidatedSPM-iOS" works and how to integrate into your application. 

ConsolidatedSPM-iOS is a Swift Package that provides unified access to multiple framework dependencies:

* **BLEFramework** - Bluetooth Low Energy functionality
* **SCPSmartDrive** - SmartDrive integration
* **TripWrapper_iOS** - the integration layer between your iOS application and the SCPSmartDrive trip-recording framework
* **SDApiManager** - API management
* **BiosenseSignal** - Biosense signal processing
* **Wellness_iOS** - Wellness features


This guide will walk you through adding the package to your Xcode project and using it in your code.

## 1. Installation Guide

### 1.1. Adding the ConsolidatedSPM-iOS Dependency in Xcode

#### Step 1. 

Open your .xcodeproj project in Xcode.

#### Step 2. 

Go to File > Add Package Dependencies....

#### Step 3.

In the top-right search bar, enter the URL of your umbrella package repository:

Cloning with **HTTPS** URLs(Recommended):
```swift
https://github.com/scopetech/ConsolidatedSPM-iOS.git
```
Cloning with **SSH** URLs:
```swift
git@github.com:scopetech/ConsolidatedSPM-iOS.git
```
We recommend to clone SDK via HTTPs URL, but read [here](https://docs.github.com/en/get-started/git-basics/about-remote-repositories) about differences in approaches and choose the appreciate one.

#### Step 4.

Configure the Dependency Rule:

**Recommended**: Select "Up to Next Major Version" (default)
This ensures you get bug fixes and new features automatically
The version will update from 1.0.0 to any 1.x.x release, but not to 2.0.0

#### Step 5.

Click "Add Package".

#### Step 6.

If Github access is not added, please create New personal access token (classic) and connect 
 
<img width="1117" height="774" alt="Screenshot 2026-02-05 at 18 10 40" src="https://github.com/user-attachments/assets/6eea9337-f1ff-434e-98d4-89c153820929" />


### 1.2. Verify Installation

1. In the Project Navigator (left sidebar), select your **project** (the blue icon at the top)
2. In the project editor, select the **project** (not a target) from the left section
3. Go to the **Package Dependencies** tab
4. You should see **ConsolidatedSPM-iOS** listed with its version


### 1.3. Usage in Code

You can now import all frameworks with a single import statement in your Swift files (e.g., ViewController.swift):

```swift
// Import the entire umbrella package
import ConsolidatedSPM

class ViewController: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()
        // This gives you access to all the consolidated frameworks.
        // You can now use classes from BLEFramework, SCPSmartDrive, SDApiManager, Wellness_iOS
    }
}
```

Alternatively, you can import individual frameworks if they were exposed as separate products in the umbrella package's Package.swift:

```swift
// Or import them individually if needed
import BLEFramework
import SCPSmartDrive
import SDApiManager
import Wellness_iOS
```

### 1.5. Updating the Package
#### Update to Latest Version
To update to the latest available version:

1. In Xcode, go to **File → Packages → Update to Latest Package Versions**
2. Xcode will fetch the latest compatible version based on your dependency rule
3. Build your project to ensure everything works with the new version

#### Update a Specific Package
To update only ConsolidatedSPM-iOS:

1. Select your **project → Package Dependencies** tab
2. Right-click on **ConsolidatedSPM-iOS**
3. Select Update Package

#### Check Current Version
To see which version you're currently using:

1. Select your **project → Package Dependencies** tab
2. Find **ConsolidatedSPM-iOS** in the list
3. The version will be displayed in the "Resolved Version" column

## 2. Documentation to the Frameworks

**1.** **SCPSmartDrive** documentation is [here](https://github.com/scopetech/Mobile-Public/wiki/iOS-SmartDrive-framework)

**2.** ** TripWrapper_iOS** documentation is [here](https://github.com/scopetech/Mobile-Public/wiki/iOS-SDApiManager-Framework)

**3.** **SDApiManager** documentation is [here](https://github.com/scopetech/Mobile-Public/wiki/iOS-SDApiManager-Framework)

**4.** **Wellness_iOS** documentation is [here](https://github.com/scopetech/Mobile-Public/wiki/iOS-Wellness-Framework)
