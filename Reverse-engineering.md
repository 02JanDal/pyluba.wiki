These pages contain some documentation about the reverse engineering progress.

Reverse engineering is a lot of work, so any help is appreciated. Feel free to add to this wiki.

# Tips on Android

## Logs

The Mammotion app is, luckily, quite "chatty" in the logs. Using logcat (for example in Android Studio) and the filter `process:com.agilexrobotics` you can follow the output of the app while using it.

## Decompiling

1. Download the `.apk` (Google `download apk`) for the app ("Mammotion", `com.agilexrobotics`)
2. Go to `javadecompilers.com`, upload the APK, let it do its thing, download the result

# Communication pathways

So far, these communication pathways have been identified:

```mermaid
C4Context
    title Overview of Luba communication
    System(App, "App")
    System(Luba, "Luba")
    System(Mammotion, "Mammotion")
    System(AlibabaIoT, "Alibaba Cloud IoT")
    Rel(App, Luba, "Local control", "BLE/MQTT")
    Rel(App, Mammotion, "Login", "HTTP")
    Rel(App, Mammotion, "Manage tasks, jobs, etc.", "HTTP")
    Rel(Luba, AlibabaIoT, "Remote control", "MQTT")
    Rel(App, AlibabaIoT, "Remote control", "MQTT")
    UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="2")
```

That is:

* The App can communicate directly with the Luba using BLE (Bluetooth Low Energy)
* When out of Bluetooth-range, it may also be possible to communicate locally using MQTT (not confirmed)
* Mammotion provides two REST APIs:
  * `user-service` for managing users accounts and logging in
  * `device-service` for managing tasks, jobs, etc.
* Finally, it is possible to control the Luba remotely using MQTT via the Alibaba Cloud