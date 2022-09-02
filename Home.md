# S.U.P.E.R.M.A.N.

### Software Update Policy Enforcement (with) Recursive Messaging And Notification

S.U.P.E.R.M.A.N. optimizes the macOS software update experience.

by Kevin M. White

## Introduction

S.U.P.E.R.M.A.N. (or just `super`) is an open source script that provides administrators with a comprehensive workflow to encourage and enforce macOS software updates for both Intel and Apple silicon Mac computers. Deployed using a single script, `super` creates a background agent (aka LaunchDaemon) that ensures software updates are applied with the least user interference possible. Further, `super` can also enforce software updates with options for customizable deferrals and deadlines. In other words, `super` makes the macOS update experience better for both users and administrators.

## Features and Options

* Fully automated (no local user authentication required) macOS software update workflow for both Intel and Apple silicon Mac computers.
* Customizable software update dialogs and notifications using [IBM Notifier](https://github.com/IBM/mac-ibm-notifications).
* Minimizes user downtime by automatically installing Apple software updates that don't require a restart (Safari, Xcode, etc.) without prompting the user.
* Minimizes user downtime by automatically downloading and preparing macOS system updates before interrupting the user to restart.
* Automatic deferral option for user Focus, Do Not Disturb, and screen sleep assertions (presentations, meetings, etc).
* A variety of enforcement options including maximum deferral counts, maximum deferral days, and date deadlines.
* Background agent (LaunchDaemon) can work independently of a mobile device management (MDM) service.
* Automatic installation of all required items and dependencies.
* Configurable using interactive command line `super` or a configuration profile.
* Substantial validation and logging including both testing and verbose modes.
* For computers managed by [Jamf Pro](https://www.jamf.com/products/jamf-pro/):
     * Automatic inventory and policy check-in as soon as possible after computer restarts.
     * Option to run policies prior to system update restart.
     * Option to run policies without Apple software updates and still take advantage of dialogs, notifications, deferrals, and deadline workflows.

## Screenshots

__Update dialog with multiple deadlines and pop-up deferral choice__

![Update dialog example](https://github.com/Macjutsu/super/blob/main/Images/UpdateExample.png)

__Restart notification__

![Restart notification example](https://github.com/Macjutsu/super/blob/main/Images/RestartExample.png)
