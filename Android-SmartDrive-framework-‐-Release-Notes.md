# Android SmartDrive SDK Release Notes

Release notes for each SmartDrive framework - what was changed, fixed, improved or added.

## Versions

**1.2.1** _(10 Jan, 2024)_
> [!IMPORTANT]
> **LATEST VERSION**

Introducing new configuration for [Distracted Driving](https://github.com/scopetech/Mobile-Public/wiki/Android-SmartDrive-framework#220-distracted-driving).

- "minimumSpeed" value is now taken into account when event validation happens. If you set minimum speed as `5.0f` value, which means that minimum speed is `5km/h`, any event that is detected with lower speed will be ignored.