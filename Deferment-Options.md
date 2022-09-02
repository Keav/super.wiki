There are a variety of reasons why `super` may defer the update workflow until a later time. Some deferrals are automatic, for example, if `super` detects that there is no active network connection, then it automatically defers until later. More commonly though, the user may defer an update restart until later.

## Default deferment timer

__Command Option Example:__  
`--default-defer=7200`

__Configuration Profile Example:__  
`<key>DefaultDefer</key>
<string>7200</string>`

The number of seconds to defer until the next update workflow attempt if a user choses not to update restart.

__Update dialog with defer button__

![Update dialog with defer button](https://github.com/Macjutsu/super/blob/main/Images/DefaultDeferDialog.png)

This deferral time is also used in cases when a required service is temporarily unavailable (for example, network or MDM connectivity issues). Using this option overrides the default deferral time which is set to 3600 seconds (1 hour) via the `$defaultDeferSECONDS` script parameter. Also see the `--menu-defer` option to display a pop-up menu allowing the user to select an alternate deferral time. Times less than 120 seconds or more than 86400 seconds (1 day) are rounded accordingly.

To return the default deferment timer to its original setting of 3600 seconds (1 hour) use a value of "X":  
`--default-defer=X`

## Focus deferment timer

__Command Option Example:__  
`--focus-defer=7200`

__Configuration Profile Example:__  
`<key>FocusDefer</key>
<string>7200</string>`

The number of seconds to defer automatically if the system is in user-enabled Focus/Do Not Disturb or when a process has requested that the display not go to sleep (for example, during an active meeting).

With this option you should also consider using --focus-count, --focus-days, or --focus-date to ensure users are offered a chance to defer before an update restart is automatically enforced via soft or hard deadlines. Times less than 120 seconds or more than 86400 seconds (1 day) are rounded accordingly.

To disable the focus deferment timer option use a value of "X": `--focus-defer=X`

## Menu deferment timer

__Command Option Example:__  
`--menu-defer=300,1800,3600,7200`

__Configuration Profile Example:__  
`<key>MenuDefer</key>
<string>300,1800,3600,7200</string>`

Display a deferral time pop-up menu in the non-deadline update restart dialog that allows the user to override the  
`--default-defer` time.

__Update dialog with pop-up deferral menu__

![Update dialog with pop-up deferral menu](https://github.com/Macjutsu/super/blob/main/Images/MenuDeferDialog.png)

The time selections are specified with one or more number of seconds that are comma separated with no spaces. The first number in the list is the default selection for the menu, thus it is automatically selected if you also set `--display-timeout`. Times less than 120 seconds or more than 86400 seconds (1 day) are rounded accordingly.

To disable menu deferment timer option use a value of "X": `--menu-defer=X`

## Recheck deferment timer

__Command Option Example:__  
`--recheck-defer=86400`

__Configuration Profile Example:__  
`<key>RecheckDefer</key>
<string>86400</string>`

The number of seconds to defer if no software updates are found. Enabling this option results in `super` acting as a permanent agent that checks for software updates on a regular basis.

Logically, this option can not be used along with the `--skip-updates` option. Times less than 120 seconds or more than 2628288 seconds (30 days) are rounded accordingly.

To disable recheck deferment timer option use a value of "X": `--recheck-defer=X`

## Delete all deferral timers

__Command Option Example:__  
`--delete-deferrals`

Delete all locally set deferral options, resulting in only the default defer, which is set the via the `$defaultDeferSECONDS` script parameter.

This option can not be set via a MDM Configuration Profile. However, any other deferment options that are specified via a MDM configuration profile will remain in effect. Detailed documentation regarding the deployment of `super` settings via a MDM Configuration Profile can be [found here](https://github.com/Macjutsu/super/wiki/Configure-Settings).
