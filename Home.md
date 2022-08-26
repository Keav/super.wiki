# S.U.P.E.R.M.A.N.

### Software Update Policy Enforcement (with) Recursive Messaging And Notification

S.U.P.E.R.M.A.N. optimizes the macOS software update experience.

by Kevin M. White

## Introduction

S.U.P.E.R.M.A.N. (or just `super`) is an open source script that provides administrators with a comprehensive workflow to encourage and enforce macOS software updates for both Intel and Apple Silicon computers. Deployed via a single script, `super` creates a background agent (aka LaunchDaemon) that ensures macOS software updates are applied with the least user interference possible. Further, `super` can also enforce macOS software updates with options for customizable deferrals and deadlines. In other words, `super` makes the macOS update experience better for both users and administrators alike.

__Version 2.x Compatibility__

There are so many new features in `super` 2.x that any existing scripts, Configuration Profiles, or other workflows designed for `super` 1.x are not compatible with `super` 2.x. Plese review the [change log](https://github.com/Macjutsu/super/blob/main/CHANGELOG.md) and `sudo super --help`!

## Features and Options

- Fully automated (no user authentication required) macOS software update workflow for both Intel and Apple Silicon computers.
- Customizable software update dialogs and notifications via [IBM Notifier](https://github.com/IBM/mac-ibm-notifications).
- Minimizes user downtime by automatically installing non-restart Apple software updates (Safari, Xcode, etc.) without prompting the user.
- Minimizes user downtime by automatically downloading and preparing system updates before interrupting the user to restart.
- Automatic deferral option for user Focus, Do Not Disturb, and screen sleep assertions (presentations, meetings, etc).
- A variety of enforcement options including maximum deferral counts, maximum deferral days, and date deadlines.
- Background agent (LaunchDaemon) works independently of management (MDM) service.
- Automatic installation of all required items and dependencies.
- Configurable via interactive command line `super` or MDM [managed preference](All_Managed_Options_com.macjutsu.super.plist).
- Substantial validation and logging including both testing and verbose modes.
- For computers managed via Jamf Pro, automatic inventory and policy check-in as soon as possible after computer restarts.
- For computers managed via Jamf Pro, option to run policies prior to system update restart.
- For computers managed via Jamf Pro, option to run policies without Apple software updates and still take advantage of dialogs, notifications, deferrals, and deadline workflows.

## Screenshots

__Update dialog with multiple deadlines and pop-up deferral choice__

![Example update dialog](https://github.com/Macjutsu/super/blob/main/Screenshots/Ask.png)

__Restart notification__

![Example restart notification](https://github.com/Macjutsu/super/blob/main/Screenshots/Restart.png)
