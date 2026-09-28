# Android PortalApiClient SDK Release Notes

Release notes for each PortalApiClient framework - what was changed, fixed, improved or added.

## Versions

## **v1.2.0** - 28 Sep, 2026
> [!IMPORTANT]
> **LATEST VERSION**

First release of the open source distribution. This version removes code written for individual customers, so it is a
breaking change for anyone upgrading from 1.1.x.

- Consent models moved out of customer named packages into `com.scope.portalapiclient.models.consent`.
- `SetConsentBody` and `ConsentSetBody` were the same body with a different name, so they are now one class,
  `ConsentSetBody`, whose `policyId` is optional and omitted from the request when unset. The duplicate pair of
  set and revoke endpoint definitions that went with it is gone too.
- Removed the customer specific registration, trial status and loyalty calls, together with the model class the
  loyalty call returned.
- Removed roughly 600 lines of commented out endpoint definitions belonging to individual customers.
- Builds against `shared-classes` 1.1.6 and `portal-api-base` 1.2.9.
- The instrumentation test suite no longer carries a host or an account. Pass them as instrumentation arguments:
  `-Pandroid.testInstrumentationRunnerArguments.serverUrl=`, `.username=`, `.password=`. Without them the suite skips.

### Upgrading from 1.1.x

One import changes. Nothing else in a normal integration is affected, because the calls that were removed were only
reachable by the customer they were written for.

```diff
-import com.scope.portalapiclient.models.leaseplan.ConsentSetBody
+import com.scope.portalapiclient.models.consent.ConsentSetBody
```

Existing `ConsentSetBody(name, policyId)` call sites keep working unchanged, and the request body on the wire is
identical. If you used `SetConsentBody`, replace it with `ConsentSetBody(name)` and leave the policy unset.

## **v1.1.33** - 11 Sep, 2026
- Added `getBeaconBatteryStatus(macAddress)` and the `GetBeaconBatteryStatusResponseDTO` model.

## **v1.1.32** - 8 Sep, 2026
- Added `currentRoundStartOn` and `currentRoundEndOn` to `GZoneLeaderboard`.
- `getTrips` is deprecated in favour of the MZone trips API, and its `pageIndex` parameter changed.
- Added the unqualified rank APIs: `getGZoneLeaderboardUnqualifiedRank` and
  `getGZoneLeaderboardPlayerUnqualifiedRank`, including the `value` field.
- Fixed latitude and longitude being swapped on the notifications screen payload.

## **v1.1.31** - 2026
- Added `Analytics/TenantProperties`.
- Added `Analytics/TripDetails` with pagination, a `minDistance` filter for MZone trips, and
  `getPortalSettingsTripDistanceThreshold`.
- Added GamificationZone rounds by policy number, all leaderboards for a player, and rank lookups for any leaderboard.
- GZone rank APIs take `startOn` as a `String` so the round date is passed through unchanged.
- Added `completedOn` to `GZoneRound`, and `startOn` and `endOn` to `GZoneGame`.
- Portal list APIs use `skip` instead of `$skip`.
