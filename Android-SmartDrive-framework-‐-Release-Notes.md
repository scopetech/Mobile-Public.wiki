# Android SmartDrive SDK Release Notes

Release notes for each SmartDrive framework - what was changed, fixed, improved or added.

## Versions
## **v1.6.9** - 12 October, 2026
> [!IMPORTANT]
> **LATEST VERSION** — bundled by Consolidated SDK `com.scopetechnology:sdk:1.1.9`
- **`retryFailedTrips()` is a manual send.** It also sends a trip quarantined after repeated backend rejects and, with `resendFailedTrips` off, the failed trips the SDK leaves for the user. Until now the call ran the same eligibility check as the SDK's own worker, so with `resendFailedTrips` off a "Resend failed trips" button did nothing, and a quarantined trip could not be sent from the facade at all. Trips whose mode-of-transport check is unfinished are still held back.
- Additive, no API change. Pairs with `shared-classes` 1.1.7 and `portal-api-base` 1.2.9. Updating from 1.6.8: bump the version, nothing to change.

## **v1.6.8** - 12 October, 2026
> bundled by Consolidated SDK `com.scopetechnology:sdk:1.1.8`
- **`confirmProcessingTrips(onDone)`.** An uploaded trip stays on the phone, counted as delivered in `tripCounts`, until the SDK sees it among the Portal's trips, and that check ran only ten minutes after each upload and every eight hours, so an app that fetched the Portal's trips in between showed the same trip in its list and in its processing count for minutes. The new call runs the check now and calls `onDone` on the main thread when it is over, `tripCounts` refreshed first; call it before showing fetched trips, `confirmProcessingTrips { fetchTrips() }`. A check within two minutes of the previous one is skipped.
- The SDK also runs that check on its own whenever the app returns to the foreground while uploaded trips await confirmation.
- Additive. Pairs with `shared-classes` 1.1.7 and `portal-api-base` 1.2.9. Updating from 1.6.7: bump the version, and call `confirmProcessingTrips` before showing a fetched trip list if the app shows one next to the processing count.

## **v1.6.7** - 9 October, 2026
> bundled by Consolidated SDK `com.scopetechnology:sdk:1.1.7`
- **`tripCounts` stays current.** The flow refreshed only at trip end and after an upload result, so a trip the SDK deleted on its own, once the backend confirmed it had processed the trip, when the retention sweep aged it out, or on a mode-of-transport reject, and a stuck upload the processing sweep flipped back to failed, left the counts stale until the next trip. The SDK now refreshes the flow on those changes too, one update per burst, and sets it to `TripCounts.NONE` on logout. An app that re-read `getDiagnostics().tripCounts` on a timer to work around this can drop the timer.
- The counts cover finished trips only; the trip being recorded is in none of them. The documentation said otherwise.
- Additive, no API change. Pairs with `shared-classes` 1.1.7 and `portal-api-base` 1.2.9. Updating from 1.6.6: bump the version, nothing to change.

## **v1.6.6** - 8 October, 2026
> bundled by Consolidated SDK `com.scopetechnology:sdk:1.1.6`
- **`TripWrapper.initialize(context, host)`**, the fifth facade call. Call it from `Application.onCreate` in every process: it restores the configuration the last `start` accepted and arms recording at once, so after a reboot or a sticky service restart the SDK records before the app has fetched its settings again. `start` remembers every configuration it accepts; `logout` forgets it. `start` without `initialize` keeps working, without the restore.
- Configurations compare by value: a `start` with settings equal to the ones in effect changes nothing and leaves the running recording service alone, so calling it on every launch and on every settings change is the intended use.
- **`vehicleSelected(unitSerialNumber, unitType)`** and `selectedVehicleUnitType()` for apps without PortalAPI: the app passes the vehicle it selects, with its unit type, and the SDK remembers both across restarts. **Breaking for hosts that overrode it:** `TripWrapperHost.vehicleUnitType()` is gone; the unit type travels with the vehicle instead of being asked again. PortalAPI's announcement is unchanged and leaves the recording decision to `mode`.
- A configuration change reaches the running recording service without a restart: switching between a beacon-gated vehicle and a sensor-only one re-runs trip-start detection in place and a trip in progress goes on. The SDK asks the BLE framework to scan when gating turns on, and releases that service only when it asked for it, so an app that runs it for an MHub link keeps it.
- The app's name, abbreviation and notification activity are applied at `start`, before any session, so a recording service started on boot or brought back by the system never posts its notifications under the engine's default name.
- MHub distraction-only trips start from activity recognition, not from the unit's beacon, and need no Bluetooth contact with the unit; the permission list and the diagnostics follow.
- Distraction event durations are computed consistently in seconds; a milliseconds-to-seconds mismatch inflated them.
- **Build requirement:** built with Android Gradle Plugin 9, so the artifact's AAR metadata requires the consuming app to use `compileSdk 36` or later; a lower `compileSdk` fails at `checkAarMetadata`. Pairs with `shared-classes` 1.1.7 (corrected `DistractedDrivingStart` / `DistractedDrivingEnd` template ids), `portal-api-base` 1.2.9 and `ble` 1.5.6 (the BLE manager keeps its event bus subscription alive across logout).
- Updating from 1.6.5: add `initialize` to `Application.onCreate` before `start`, raise `compileSdk` to 36, and move any `vehicleUnitType()` override to `vehicleSelected`.

## **v1.6.5** - 1 October, 2026
> bundled by Consolidated SDK `com.scopetechnology:sdk:1.1.5`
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