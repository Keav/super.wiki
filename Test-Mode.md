The quickest and easiest way to become familiar with `super` is to try different options while in test mode. In this mode `super` will not perform any Apple software updates, Jamf Pro Policy Triggers, or system restarts. Thus allowing you to test the other features and options of `super`.

## Use `super` in test mode

__Command Option Examples:__  
`--test-mode` or `-T`

__Command Option Disable Examples:__  
`--no-test-mode` or `-t`

__Configuration Profile Example:__  
`<key>TestMode</key>
<true/>`

Mode to validate `super` workflow options including; credentials, deferrals, deadlines, dialogs, and notifications.

__Test Mode via Terminal__

![Test Mode via Terminal](https://github.com/Macjutsu/super/blob/main/Images/TestModeTerminal.png)

Notifications in test mode will only remain open for 10 seconds before `super` moves on with the workflow. However, you can change this duration via the `--test-mode-timeout` option as documented later on this page.

To disable test mode use `--no-test-mode` or just `-t`.

## Custom test mode timeout

__Command Option Example:__  
`--test-mode-timeout=30`

__Configuration Profile Example:__  
`<key>TestModeTimeout</key>
<string>30</string>`

The amount of time in seconds to leave notifications open while in test mode.

Using this option overrides the default test mode timeout of 10 seconds. To return the test mode timeout time to the default of 10 seconds use a value of "X": `--test-mode-timeout=X`

## Reset local `super` settings

__Command Option Examples:__  
`--reset-super` or `-x` or `-X`

Delete all locally saved non-credential options, thus returning `super` to its defaults.

Resetting `super` can be especially useful after exploring features and options in test mode. You can also use this option along with `--delete-accounts` to delete any saved update credentials. Lastly, you can use the `--reset-super` option along with the `--skip-updates` option to fully disable any active or deferred `super` update workflows. With this combination of options, the `super` workflow will delete any local `super` settings, kill any existing `super` processes, and delete the `super` LaunchDaemon.

This option can not be set via a MDM Configuration Profile. However, any other options that are specified via a MDM configuration profile will remain in effect. Detailed documentation regarding the deployment of `super` settings via a MDM Configuration Profile can be [found here](https://github.com/Macjutsu/super/wiki/Configure-Settings).
