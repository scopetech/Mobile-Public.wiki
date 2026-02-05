# iOS Consolidated SPM documentation - v1.0.0 (04 Sep, 2025)

This document describes how ScopeTechnology framework "ConsolidatedSPM-iOS" works and how to integrate into your application. 

ConsolidatedSPM-iOS is a Swift Package that provides unified access to multiple framework dependencies:

* **BLEFramework** - Bluetooth Low Energy functionality
* **SCPSmartDrive** - SmartDrive integration
* **SDApiManager** - API management
* **BiosenseSignal** - Biosense signal processing
* **Wellness_iOS** - Wellness features

This guide will walk you through adding the package to your Xcode project and using it in your code.

## 1. Installation Guide

### 1.1. Connecting Xcode to GitHub
To connect Xcode with your [GitHub](https://github.com/) account, you first need to generate a personal access token (PAT) on GitHub and then add your GitHub account to Xcode using that token.

#### Part 1: Generate a Personal Access Token (PAT) on GitHub

Due to security changes, a personal access token is required instead of your regular GitHub password when connecting with Xcode. 

1. Log in to your GitHub account on the web at github.com.
2. Click on your profile photo in the top-right corner, then select Settings.
3. In the left sidebar, scroll down and click on Developer settings.
4. In the left sidebar under "Personal access tokens," select Tokens (classic), then click Generate new token > Generate new token (classic).
5. Note the token (e.g., "Xcode Integration") so you know what it is for.
6. Set the Expiration (for security, it's a good idea to set an expiration date, but "No expiration" is an option for convenience).
7. Select the necessary scopes (permissions). At a minimum, check the repo scope to grant access to your repositories.
8. Click the Generate token button at the bottom of the page.
9. Crucially, copy the generated token immediately. You will not be able to see it again once you leave the page. 

#### Part 2: Add Your GitHub Account to Xcode 
1. Open Xcode.
2. In the top menu bar, click on Xcode > Settings... (or Preferences... on older versions).
3. Go to the Accounts tab.
4. Click the plus (+) button in the bottom-left corner and select GitHub from the list.
5. In the dialog box that appears:
6. Enter your GitHub account (username or associated email address).
7. In the password field, paste the Personal Access Token (PAT) you copied in Part 1.
8. Click Sign In. 

Your GitHub account should now appear in the accounts list, and you can use Xcode's built-in source control features to manage your projects. 

### 1.2. Adding the ConsolidatedSPM-iOS Dependency in Xcode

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

Configure the Dependency Rule:

**Recommended**: Select "Up to Next Major Version" (default)
This ensures you get bug fixes and new features automatically
The version will update from 1.0.0 to any 1.x.x release, but not to 2.0.0

#### Step 5.

Click "Add Package".

### 1.3. Verify Installation

1. In the Project Navigator (left sidebar), select your **project** (the blue icon at the top)
2. In the project editor, select the **project** (not a target) from the left section
3. Go to the **Package Dependencies** tab
4. You should see **ConsolidatedSPM-iOS** listed with its version


### 1.4. Usage in Code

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

**2.** **SDApiManager** documentation is [here](https://github.com/scopetech/Mobile-Public/wiki/iOS-SDApiManager-Framework)

**3.** **Wellness_iOS** documentation is [here](https://github.com/scopetech/Mobile-Public/wiki/iOS-Wellness-Framework)
