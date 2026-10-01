# Android SmartDrive SDK Release Notes

Release notes for each SmartDrive framework - what was changed, fixed, improved or added.

## Versions
## **v1.6.5** - 1 October, 2026
> [!IMPORTANT]
> **LATEST VERSION** — bundled by Consolidated SDK `com.scopetechnology:sdk:1.1.5`
- New **TripWrapper facade** (`com.scope.mhub.TripWrapper`), the recommended way to integrate: one host class that answers whether a user is logged in, one typed and validated configuration (`TripWrapperConfiguration`, with `SmartDriveConfiguration` for every engine setting: trip end, sending, retention, notifications, distraction, mode of transport, accident detection, driving behaviour), and four calls: `start`, `authenticated`, `permissionsChanged`, `logout`. Replaces hand-written preference writes, service control and ordering rules. See [Android Simplified SDK Integration](https://github.com/scopetech/Mobile-Public/wiki/Android-Simplified-SDK-Integration).
- Recording arms on its own once a session exists, a vehicle is known and every required permission is granted, in whatever order the app reaches them. `requiredPermissions(configuration)` is the one list the app requests and the SDK gates on.
- The facade hears the vehicle PortalAPI selects and remembers it across restarts, so an app on PortalAPI writes no vehicle code. `TripWrapperHost.deviceID()` is optional, for apps that pick the vehicle by their own rule.
- Trip events through four main-thread callbacks (`onTripStarted`, `onTripUpdated`, `onTripEnded`, `onTripSent`), a Java `TripListener`, and `tripState` / `tripCounts` flows. A trip already recording when the app restarts is reported as started.
- Diagnostics: `getDiagnostics()`, `isHealthy()`, `getMissingProtocols()`, and a `TRIPWRAPPER HEALTH SNAPSHOT` block written to the log at start, trip start and trip end, or on demand with `logHealthSnapshot()`.
- Trip retention through the facade: `start` schedules the SDK's daily trip-retention sweep for `SmartDriveConfiguration.tripRetentionDays` (default 30). Delivered trips are deleted after that many days, unsent trips after twice as many, never beyond the Portal's 30-day processing horizon; `null` cancels the sweep. Apps that scheduled `DeleteOldTripsWorker` themselves remove that code and pass their value here.
- Distraction-only (MHub) trips are no longer deleted by the ghost-trip rule at trip end. They skip every trip-quality check except a missing end location, as the other checks already did.
- The activity-recognition transition receiver is keyed per app, so two Scope apps on one phone no longer receive each other's transition broadcasts. Trips left with unfinished mode-of-transport checks are re-checked when recording arms.
- Additive: everything through `SCPSmartDriveManager` keeps working. Pairs with `shared-classes` 1.1.6 and `portal-api-base` 1.2.9.

## **v1.5.2** - 22 July, 2026
- Improved trip start detection — trips start sooner when movement is detected, reducing delayed or missed trip starts.
- Improved ghost-trip detection — better filtering of false trips caused by GPS drift while parked, reducing the likelihood of phantom trips.
- Simplified SDK integration — the SDK now bundles the ProGuard/R8 keep rules it needs, so apps using code minification integrate without adding manual configuration


## **v1.4.13** - 3 Jun, 2026
- Migrated Protobuf library from full version to lite
- Should be used together with SharedClasses v1.1.5

## **v1.4.12** - 16 Dec, 2025
- All Locations gets validated for impossible acceleration
- Fix for too long exception duration when GPS signal is weak

## **v1.4.11** - 27 Oct, 2025
- Simplified Real-time event sending configuration
> * Removed redundant(unit provisioning related) config items.
> * Added extra logging to help developers to diagnose issues related to incorrect MProfiler configuration
> * Combine MProfiler config and Real-time event sending feature enablement into single config item.

## **v1.4.5** - 27 Jun, 2025
- Optimised trip end detection logic if Real-time event sending is used. 

## **v1.4.4** - 25 Apr, 2025
- Off-Road MOT detection implemented
- Railway MOT detection logic improvements
- Event re-sending fixes
- Gradle upgrade to v8.9


## **v1.4.2** - 8 Oct, 2024
- MOT detection fixes
- Distraction detection fixes
- Bug fixes for Android 14 

## **v1.4.1** - 14 Jun, 2024

This version has refactored SmartDrive codebase for easier maintenance and improved performance.

## **v1.3.7** - 15 Mar, 2024

This version focuses on trip sending algorithm improvements.

- Improving trip sending flow when using "Portal" approach.
- Unfinished trips marked with correct state in case of no network.
- Clearing resources correctly and avoiding incorrect states in manager that is responsible for trip sending.
- Predictable approach using coroutines for async work

## **v1.3.6** - 25 Feb, 2024

Introducing new feature [Realtime trip events sending](https://github.com/scopetech/Mobile-Public/wiki/Android-SmartDrive-framework#218-real-time-trip-sending).

## **v1.3.2** - 30 Jan, 2024

Bugfix version for v1.2.1 for distracted driving. 

- Previous version had a bug where even defined "minimumSpeed" was not taken into account in reality. This version makes sure speed validation is done correctly. Developers need to update version number and that is it - no other changes in code are needed.

## **v1.2.1** - 10 Jan, 2024

Introducing new configuration for [Distracted Driving](https://github.com/scopetech/Mobile-Public/wiki/Android-SmartDrive-framework#220-distracted-driving).

- "minimumSpeed" value is now taken into account when event validation happens. If you set minimum speed as `5.0f` value, which means that minimum speed is `5km/h`, any event that is detected with lower speed will be ignored.

## **v1.2.0** - 07 Dec, 2023

- Major code refactoring