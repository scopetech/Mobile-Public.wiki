# SDApiManager SDK Documentation - v1.1.0 (28 May, 2024)

This document describes how ScopeTechnology framework "SDApiManager" works and how to integrate into your application. 
While the target audience is coders/developers, it brings better understanding for those who are not too tech-savvy as well.

**SDApiManager** framework main functionality is to provide an interface to backend wrapping up all necessary APIs.

## 1. Driving behaviour events filtering
It's possible to filter the following events: acceleration, breaking and cornering. It means that all the events whose have gforce value lower than defined in Tenant Settings (see Connected Cars Portal -> Tenant Settings > Group 16: Driver Behaviour) are filtered out.

### 1.1. Trips API
Using 
```swift
SDApiManager.getTripsFor(<#T##timeInterval: CCTimeInterval##CCTimeInterval#>, ignoreCache: <#T##Bool#>, complete: <#T##SDCompleteBlock##SDCompleteBlock##(CCAPIResponse) -> Void#>)
```
events already filtered out.