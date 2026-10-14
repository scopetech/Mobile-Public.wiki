# Android SmartDrive SDK Release Notes

Release notes for each SmartDrive framework - what was changed, fixed, improved or added.

## Versions
## **v1.6.9** - 12 October, 2026
> [!IMPORTANT]
> **LATEST VERSION** — bundled by Consolidated SDK `com.scopetechnology:sdk:1.1.9`. This entry covers the whole 1.6 line: 1.6.5 to 1.6.8 were interim builds and are superseded by 1.6.9.
- **TripWrapper facade** (`com.scope.mhub.TripWrapper`), the recommended way to integrate: one host class that answers whether a user is logged in, one typed and validated configuration (`TripWrapperConfiguration`, with `SmartDriveConfiguration` for every engine setting), and five calls: `initialize`, `start`, `authenticated`, `permissionsChanged`, `logout`. It replaces hand-written preference writes, service control and broadcast handling; everything through `SCPSmartDriveManager` keeps working. Through the Consolidated SDK the same API is `ScopeSDK`. See [Android Simplified SDK Integration](https://github.com/scopetech/Mobile-Public/wiki/Android-Simplified-SDK-Integration) and [Android TripWrapper SDK](https://github.com/scopetech/Mobile-Public/wiki/Android-TripWrapper-SDK).
- **Recording arms on its own** once a session exists, a vehicle is known and every permission in `requiredPermissions(configuration)` is granted, in whatever order the app reaches them. The vehicle is the one PortalAPI announces, or the one an app without PortalAPI passes to `vehicleSelected(unitSerialNumber, unitType)`. `initialize`, called from `Application.onCreate`, restores the last accepted configuration, so recording resumes after a reboot or a service restart before the app has fetched its settings; configurations compare by value, and a changed one reaches the running service without a restart.
- **Trip events and counts:** four main-thread callbacks (`onTripStarted`, `onTripUpdated`, `onTripEnded`, `onTripSent`), a Java `TripListener`, and the `tripState` / `tripCounts` flows; the counts follow every change the SDK makes on its own and clear on logout. A trip already recording when the app restarts is reported as started.
- **Sending through the facade:** `retryFailedTrips()` is a manual send that also sends failed trips while `resendFailedTrips` is off and trips quarantined after repeated backend rejects; `confirmProcessingTrips { fetchTrips() }` confirms uploaded trips against the Portal before the app shows a fetched list, and the SDK runs the same check whenever the app returns to the foreground; `tripRetentionDays` (default 30) schedules the SDK's own retention sweep.
- **Diagnostics:** `getDiagnostics()`, `isHealthy()`, `getMissingProtocols()`, and a `TRIPWRAPPER HEALTH SNAPSHOT` block in the log at start, trip start and trip end, or on demand with `logHealthSnapshot()`. See [Android Diagnostics and Health Snapshot](https://github.com/scopetech/Mobile-Public/wiki/Android-Diagnostics-and-Health-Snapshot).
- **Trip end and trip start:** the end countdown is cancelled only on corroborated movement, the end is stamped at the remembered stop, and a departure is back-filled from the positions held during the countdown, so a parked phone's drifting position no longer prolongs or splits trips; a trip start from an idle phone needs speed and a real departure from the resting position.
- **MHub distraction-only trips** record distraction events only, start from activity recognition without Bluetooth contact with the unit, and skip the trip-quality checks except a missing end location. Distraction event durations are computed consistently in seconds.
- Two Scope apps on one phone no longer receive each other's activity-recognition broadcasts; trips with unfinished mode-of-transport checks are re-checked when recording arms; the recording notification carries the app's name from the first start, also after a boot.
- **Build and pairing:** built with Android Gradle Plugin 9, so the consuming app must use `compileSdk 36` or later (a lower value fails at `checkAarMetadata`). Pairs with `shared-classes` 1.1.7, `portal-api-base` 1.2.9 and `ble` 1.5.6.
- **Updating:** from 1.5.x, raise `compileSdk` to 36 and bump the version; a direct integration needs no other change, and a move to the facade follows the [Android TripWrapper Migration Guide](https://github.com/scopetech/Mobile-Public/wiki/Android-TripWrapper-Migration-Guide). From 1.6.5 to 1.6.8: bump the version, call `initialize` before `start` if you do not yet, and move any `vehicleUnitType()` host override to `vehicleSelected`.

## **v1.5.5** - 7 September, 2026
- **Trip sending reworked.** A scheduled, network-aware worker sends unsent trips with backoff: at trip end, after a failure, at process start, opportunistically while the phone is idle, and every 8 hours as a safety net. Uploaded trips stay on the phone until the backend confirms it has processed them. Failures are classified; a trip the backend rejects five times is quarantined for manual sending instead of being retried forever, and the retention sweep never deletes an unsent trip silently.
- **Automatic resending of failed trips** is one switch, `resendFailedTrips(true)` on `SCPSmartDriveManager` (default off). It gates every automatic retry, and a retry no longer waits for the next successful trip send. See [2.1.5](https://github.com/scopetech/Mobile-Public/wiki/Android-SmartDrive-framework#215-auto-resend-failed-trips).
- **Pending trips upload on their own.** Trips held for manual review by the manual-sending window (`setTripsManualSendingHoursDelay`) are sent in the background when the window expires, without the user opening the app.
- **Data-loss fixes at trip end:** batch outcomes are aggregated per transfer with a delivery safety net, events can no longer be paired with another trip's batch, a failed batch no longer leaves events stuck in a sending state, and fully delivered trips are finalised instead of being re-queued.
- **Recording while the phone is in Doze:** the SDK holds short, budgeted wakelock leases around trip start, keeps the GPS provider alive when the fused provider is throttled, turns coarse movement hints into bounded high-accuracy windows (movement probes), and tolerates GPS starvation during a trip. The diagnostics behind it, including the Doze state, are in the log. The battery-optimisation guidance in [1.2.4](https://github.com/scopetech/Mobile-Public/wiki/Android-SmartDrive-framework#124-battery-optimisation) still applies.
- **No recording without a login:** the recording service does not run until the app has an active session.
- Mode-of-transport analysis no longer creates phantom requests, and water / railway results are recorded correctly. Real-time sending retries a failed flush and no longer waits when there is nothing to send. Trip-confirmation calls bypass the HTTP cache.
- Pairs with `shared-classes` 1.1.6 and `portal-api-base` 1.2.9. Updating from 1.5.2: bump the version, and call `resendFailedTrips(true)` if failed uploads should be retried automatically.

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