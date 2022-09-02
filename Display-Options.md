The interactive update restart dialogs shown by `super` may be ignored by the user, thus preventing the update workflow from continuing. To help cope with users who ignore `super` messaging you can set a display dialog timeout and/or a display dialog timer.

There are also two display mechanisms supported by `super`; [IBM Notifier](https://github.com/IBM/mac-ibm-notifications) and `jamfHelper` via computers managed by [Jamf Pro](https://www.jamf.com/products/jamf-pro/). Detailed documentation regarding customizing the display language can be [found here](https://github.com/Macjutsu/super/wiki/Display-Language).

## Display dialog timeout

__Command Option Example:__  
`--display-timeout=600`

__Configuration Profile Example:__  
`<key>DisplayTimeout</key>
<string>600</string>`

Sets an automatic timeout for interactive update restart dialogs in seconds. The countdown of the timeout is displayed in the update restart dialog.

__Update dialog with a display timeout__

![Update dialog with a display timeout](https://github.com/Macjutsu/super/blob/main/Images/DisplayTimeout.png)

If the dialog timeout expires on a standard interactive update then the "Defer" button is automatically selected. This will also increment the counter of any `--soft-count` or `--hard-count` [deferment count deadlines](https://github.com/Macjutsu/super/wiki/Deferment-Count-Deadlines).

If the dialog timeout expires on any soft deadline dialog then the "Restart" button is automatically selected. In other words, if you set the `--display timeout` option along with any of the `--soft-count`, `--soft-days`, or `--soft-date` options then you are effectively setting the behavior to act as a hard deferral deadline after the display timeout expires.

To disable the display dialog timeout option use a value of "X": `--display-timeout=X`

## Display dialog redraw

__Command Option Example:__  
`--display-redraw=60`

__Configuration Profile Example:__  
`<key>DisplayRedraw</key>
<string>60</string>`

If a user choses to ignore an interactive update restart dialog (for example, they moved it offscreen) this specifies the number of seconds to wait before closing and then reopening the dialog, thus redrawing it back to it's original open position.

Avoid low numbers as re-centering results in a "flash" of the dialog. Also when the `--display-redraw`option is used along with `--display-timeout`, display timeout seconds that are too low are automatically corrected to equal three times the display redraw seconds. This results in the dialog redrawing twice before the timeout expires.

To disable the display redraw option use a value of "X": `--display-redraw=X`

## Prefer `jamfHelper` dialogs and notifications

__Command Option Examples:__  
`--prefer-jamf` or `-J`

__Command Option Disable Examples:__  
`--no-prefer-jamf` or `-j`

__Configuration Profile Example:__  
`<key>PreferJamf</key>
<true/>`

For computers managed by [Jamf Pro](https://www.jamf.com/products/jamf-pro/), prefer using `jamfHelper` over [IBM Notifier](https://github.com/IBM/mac-ibm-notifications) for update dialogs and notifications.

This can be helpful when using [test mode](https://github.com/Macjutsu/super/wiki/Test-Mode) to simulate how update dialogs and notifications will appear on systems that don't have [IBM Notifier](https://github.com/IBM/mac-ibm-notifications). Older systems (macOS 10.14 and earlier) are not compatible with [IBM Notifier](https://github.com/IBM/mac-ibm-notifications). Network issues can also prevent `super` from being able to automatically install a valid copy of [IBM Notifier](https://github.com/IBM/mac-ibm-notifications).

To return to the default behavior of using [IBM Notifier](https://github.com/IBM/mac-ibm-notifications) for update dialogs and notifications use  `--no-prefer-jamf` or `-j`.
