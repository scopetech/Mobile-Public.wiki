# iOS SmartDrive SDK Release Notes

Release notes for each SmartDrive framework - what was changed, fixed, improved or added.

## Versions

## **v1.1.4** - 28 Oct, 2025

> [!IMPORTANT]
> **LATEST VERSION**

- Improved configuration for [Realtime trip events sending](https://github.com/scopetech/Mobile-Public/wiki/iOS-SmartDrive-framework#33-realtime-trip-events-sending).

## **v1.1.3** - 28 Apr, 2025

- Off-Road MOT detection implemented
- Railway MOT detection logic improvements
- Added support of modern iOS simulators (ARM)

## **v1.1.2** - 16 Dec, 2024

- Delaying realtime event sending until trip is validated (min distance, gps drift, automotive activity) (redmine: 26483)
- GPS drift detection fix(github: 8562)
- MOT fix when realime event sending is enabled (redmine: 26415)

## **v1.1.1** - 27 Feb, 2024

Introducing new feature [Realtime trip events sending](https://github.com/scopetech/Mobile-Public/wiki/iOS-SmartDrive-framework#33-realtime-trip-events-sending).

## **v1.0.22** - 16 Jan, 2024

- Bug fix related to missing Distracted Driving events

## **v1.0.21** - 11 Jan, 2024

Introducing new configuration for [Distracted Driving](https://github.com/scopetech/Mobile-Public/wiki/iOS-SmartDrive-framework#216-distracted-driving).

- "minimumSpeed" value is now taken into account when event validation happens. If you set minimum speed as `5` value, which means that minimum speed is `5km/h`, any event that is detected with lower speed will be ignored.
