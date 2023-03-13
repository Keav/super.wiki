The built-in macOS software update mechanism has it's own features and settings that may interfere with the `super` workflow. While not required to deploy `super`, you should consider deploying the Apple software update settings documented here.

## Manage automatic Apple software updates

To avoid built-in automatic software updates from interfering with the `super` workflow, you may want to disable the automatic downloading and "installing" of system updates. (As a reminder, Apple's idea of "installing" system updates via this mechanism is to prompt the user via macOS notification to allow for the restart.) That being said, it's advisable to leave other automatic Apple software update features enabled, especially those that deal with security updates.

To manage automatic Apple software update settings via MDM you deploy a Configuration Profile with a payload for the `com.apple.SoftwareUpdate` preference domain containing the payload keys [documented here](https://developer.apple.com/documentation/devicemanagement/softwareupdate).

The `super` repository contains a complete [example MDM Configuration Profile](https://github.com/Macjutsu/super/blob/main/Example-MDM/Recommended-Apple-Software-Update-Settings.mobileconfig) with the suggested automatic Apple software update settings.

__Software Update Configuration Profile in Jamf Pro__

![Software Update Configuration Profile in Jamf Pro](https://github.com/Macjutsu/super/blob/main/Images/SoftwareUpdateConfigProfileJamf.png)

## Disable software update notifications

Users may be confused when presented with software update messaging from both `super` and the built-in automatic software updates. You might want to disable the automatic Apple software update notifications and banners.

To disable automatic Apple software update notifications and banners via MDM you deploy a Configuration Profile with a payload for the `com.apple.notificationsettings` preference domain and a custom managed client payload for the`com.apple.systempreferences` preference domain.

The `super` repository contains a complete [example MDM Configuration Profile](https://github.com/Macjutsu/super/blob/main/Example-MDM/Apple-Software-Update-Disable-Notifications.mobileconfig) to disable automatic Apple software update notifications and banners.

__Software Update Notifications Configuration Profile in Jamf Pro__

![Software Update Configuration Profile in Jamf Pro 1](https://github.com/Macjutsu/super/blob/main/Images/SoftwareUpdateNotifcationsConfigProfileJamf1.png)

![Software Update Configuration Profile in Jamf Pro 2](https://github.com/Macjutsu/super/blob/main/Images/SoftwareUpdateNotifcationsConfigProfileJamf2.png)
