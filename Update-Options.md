The default `super` workflow attempts to install all available Apple software updates. However, there are alternate update workflows that allow you to take advantage of the dialogs, notifications, deferrals, and deadlines provided by `super`.

## Run Jamf Pro Policies

__Command Option Example:__  
`--policy-triggers=Trigger1,Trigger2,Trigger3`

__Configuration Profile Example:__  
`<key>PolicyTriggers</key>
<string>Trigger1,Trigger2,Trigger3</string>`

The `super` workflow can run one or more Jamf Pro Policy Triggers that are comma separated with no spaces. If there is a space in any of the Policy Trigger names, you must use quotes or the escape ( \ ) character.

With this option enabled the `super` restart update workflow runs the Jamf Pro Policy Triggers first, immediately followed by all restart required system updates. As a default behavior, Jamf Pro Policies only run if the system also needs to restart for Apple software updates.

Alternately, this option can be used along with the `--skip-updates` option so even when there are no updates available you can still take advantage of dialogs, notifications, deferrals, and deadlines provided by `super`. However, the `super` workflow does not automatically restart the computer when the `--skip-updates` option is enabled. This is by design as it's assumed that one of the specified Jamf Pro Policies is going to restart the computer.

Therefore, if you want `super` to only run your Jamf Pro Policies and to also force a restart then you must specify both the `--skip updates` and `--force-restart` options along with your Jamf Pro Policies.

To disable the Jamf Pro Policies option use a value of "X": `--policy-triggers=X`

## Skip Apple software updates

__Command Option Examples:__  
`--skip-updates` or `-S`

__Command Option Disable Examples:__  
`--no-skip-updates` or `-s`

__Configuration Profile Example:__  
`<key>SkipUpdates</key>
<true/>`

Skip checking for, downloading, or installing any Apple software updates, even if they are available.

This option can also be used along with the `--policy-triggers` and/or `--force-restart` options to take advantage of dialogs, notifications, deferrals, and deadline workflows provided by `super`. However, the '--skip-updates' option option can not be used along with the `--recheck-defer` option.

Lastly, you can use the `--skip-updates` option along with the `--reset-super`option to fully disable any active or deferred `super` update workflows. With this combination of options, the `super` workflow will delete any local `super` settings, kill any existing `super` processes, and delete the `super` LaunchDaemon.

To resume checking Apple software updates in `super` workflows use `--no-skip-updates` or `-s`.

## Force system restart

__Command Option Examples:__  
`--force-restart` or `-F`

__Command Option Disable Examples:__  
`--no-force-restart` or `-f`

__Configuration Profile Example:__  
`<key>ForceRestart</key>
<true/>`

The `super` workflow performs a system restart even if there are no restart-required Apple software updates available.

**DO NOT USE this option if you want to perform macOS updates/upgrades. This option is literally designed for the case when you do not want to perform a macOS update/upgrade but you still want to restart the system.**

This option is especially useful when used along with `--test-mode` or if no restart required system updates are available but you still want to force a system restart. Detailed documentation regarding `--test-mode` can be [found here](https://github.com/Macjutsu/super/wiki/Test-Mode).

To disable a forced restart by `super` use `--no-force-restart` or `-f`.
