# Android SmartDrive SDK Release Notes

Release notes for each SmartDrive framework - what was changed, fixed, improved or added.

## Versions


## **v1.3.6** - 25 Feb, 2024
> [!IMPORTANT]
> **LATEST VERSION**

Introducing new feature [Realtime trip events sending](https://github.com/scopetech/Mobile-Public/wiki/Android-SmartDrive-framework#218-real-time-trip-sending).

## **v1.3.2** - 30 Jan, 2024

Bugfix version for v1.2.1 for distracted driving. 

- Previous version had a bug where even defined "minimumSpeed" was not taken into account in reality. This version makes sure speed validation is done correctly. Developers need to update version number and that is it - no other changes in code are needed.

## **v1.2.1** - 10 Jan, 2024

Introducing new configuration for [Distracted Driving](https://github.com/scopetech/Mobile-Public/wiki/Android-SmartDrive-framework#220-distracted-driving).

- "minimumSpeed" value is now taken into account when event validation happens. If you set minimum speed as `5.0f` value, which means that minimum speed is `5km/h`, any event that is detected with lower speed will be ignored.

## **v1.2.0** - 07 Dec, 2023

- Major code refactoring