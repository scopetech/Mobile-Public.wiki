# iOS SmartDrive SDK Release Notes

Release notes for each SmartDrive framework - what was changed, fixed, improved or added.

## Versions

## **v1.1.0** - 09 Feb, 2024

> [!IMPORTANT]
> **LATEST VERSION**

Introducing realtime trip events sending [Distracted Driving](https://github.com/scopetech/Mobile-Public/wiki/iOS-SmartDrive-framework#33-realtime-trip-events-sending).

## **v1.0.22** - 16 Jan, 2024

- Bug fix related to missing Distracted Driving events

## **v1.0.21** - 11 Jan, 2024

Introducing new configuration for [Distracted Driving](https://github.com/scopetech/Mobile-Public/wiki/iOS-SmartDrive-framework#216-distracted-driving).

- "minimumSpeed" value is now taken into account when event validation happens. If you set minimum speed as `5` value, which means that minimum speed is `5km/h`, any event that is detected with lower speed will be ignored.
