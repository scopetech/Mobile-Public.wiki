# iOS Consolidated SPM documentation - v1.0.0 (04 Sep, 2025)

This document describes how ScopeTechnology framework "ConsolidatedSPM-iOS" works and how to integrate into your application. 
While the target audience is coders/developers, it brings better understanding for those who are not too tech-savvy as well.

## 1. Installation Guide

### 1.1. Adding the Dependency in Xcode

#### Step 1. 

Open your .xcodeproj project in Xcode.

#### Step 2. 

Go to File > Add Package Dependencies....

#### Step 3.

In the top-right search bar, enter the URL of your umbrella package repository:

```swift
git@github.com:scopetech/ConsolidatedSPM-iOS.git
```
#### Step 4.

Click "Add Package".

#### Step 5.

Xcode will fetch the package. On the next screen, ensure the **ConsolidatedSPM-iOS** library is selected and click "Add Package" again. 

### 1.2. Configuring the Target and Embedding Frameworks

**1.** In the Xcode project navigator, select the project file.

**2.** Choose your application target and go to the "General" tab.

**3.** Scroll down to the "Frameworks, Libraries, and Embedded Content" section.

**4.** Click the "+" button to add a new library.

**5.** Find and select the ConsolidatedSPM-iOS library from the list (it will likely be under "Workspace").

**6.** Ensure the "Embed" setting for the library is changed to "Embed & Sign". This is a crucial step for binary frameworks distributed via SPM.

### 1.3. Usage in Code

You can now import all frameworks with a single import statement in your Swift files (e.g., ViewController.swift):

```swift
// Import the entire umbrella package
import ConsolidatedSPM-iOS

class ViewController: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()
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

## 2. Documentation to the Frameworks

**1.** **SCPSmartDrive** documentation is [here](https://github.com/scopetech/Mobile-Public/wiki/iOS-SmartDrive-framework)

**2.** **SDApiManager** documentation is [here](https://github.com/scopetech/Mobile-Public/wiki/iOS-SDApiManager-Framework)

**3.** **Wellness_iOS** documentation is [here](https://github.com/scopetech/Mobile-Public/wiki/iOS-Wellness-Framework)