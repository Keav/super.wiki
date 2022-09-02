S.U.P.E.R.M.A.N. (or just `super`) enforces Apple software updates via one of two workflows; via local `softwareupdate` or via MDM push. At this time `super` does not support Mac App Store updates, or [major macOS upgrades](https://support.apple.com/guide/deployment/manage-software-updates-depc4c80847a), or [Studio Display Firmware Updates](https://support.apple.com/en-us/HT213110).

## Mac computers with Intel

- Update via `softwareupdate` workflow validated on macOS 10.14 and later. Earlier versions of macOS may work, but have not been validated.
- Update via MDM workflow requires macOS 11.5 or later, [Jamf Pro](https://www.jamf.com/products/jamf-pro/) 10.35 or later, and providing `super` with with [Jamf Pro API credentials](https://github.com/Macjutsu/super/wiki/Jamf-Pro-API-Credentials).

## Mac computers with Apple Silicon

- Update via `softwareupdate` workflow __requires__ providing `super` with [local update credentials](https://github.com/Macjutsu/super/wiki/Local-Update-Credentials).
- Update via MDM workflow __requires__ macOS 11.5 or later, [Jamf Pro](https://www.jamf.com/products/jamf-pro/) 10.35 or later, and providing `super` with [Jamf Pro API credentials](https://github.com/Macjutsu/super/wiki/Jamf-Pro-API-Credentials).
- __If no update credentials are provided to`super` then system updates can not be enforced on Apple Silicon computers. In this case `super` will prompt the user to update locally.__

__Self update notification__

![Self update example](https://github.com/Macjutsu/super/blob/main/Images/SelfUpdateExample.png)
