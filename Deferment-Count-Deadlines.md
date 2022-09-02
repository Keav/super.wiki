Deferment count deadlines allow you to specify the maximum number of deferrals allowed. There are three types of deferment count deadlines; focus, soft, and hard. You can set a focus count deadline along with a soft count deadline or a hard count deadline. In other words, you can not have both a soft count deadline and a hard count deadline at the same time.

__Count deadline dialog__

![Count deadline dialog](https://github.com/Macjutsu/super/blob/main/Images/CountDialog.png)

## Focus count deadline

__Command Option Example:__  
`--focus-count=5`

__Configuration Profile Example:__  
`<key>FocusCount</key>
<string>5</string>`

The maximum number of automatic deferrals allowed if the system is in user-enabled Focus/Do Not Disturb or when a process has requested that the display not go to sleep (for example, during an active meeting). Once the focus count deadline has been met, the update restart dialogs always appear even if the user is in Focus/Do Not Disturb.

The `--focus-count` deadline count must be met before the `--soft-count` or `--hard-count` deadline counters are started. Also, other maximum [days deadlines](https://github.com/Macjutsu/super/wiki/Deferment-Days-Deadlines) or [date deadlines](https://github.com/Macjutsu/super/wiki/Deferment-Date-Deadlines) that have passed can override the focus count deadline.

You should also consider setting the `--focus-defer` option, otherwise the focus deferment timer is based on the  
`--default-defer` timer. Detailed documentation regarding deferment timer options can be [found here](https://github.com/Macjutsu/super/wiki/Deferment-Options).

When using [test mode](https://github.com/Macjutsu/super/wiki/Test-Mode), you can simulate being past the maximum focus count deadline by specifying a value of "0":  
`--focus-count=0`

To disable the focus count deadline option use a value of "X": `--focus-count=X`

## Soft count deadline

__Command Option Example:__  
`--soft-count=5`

__Configuration Profile Example:__  
`<key>SoftCount</key>
<string>5</string>`

The maximum number of user selected deferrals allowed before showing the soft deadline dialog. The soft deadline is an interactive update restart dialog indicating that no more deferrals are allowed.

__Soft count deadline dialog__

![Soft count deadline dialog](https://github.com/Macjutsu/super/blob/main/Images/SoftCountDialog.png)

If you also use the `--focus-count` option then it's deadline count must be met before the `--soft-count` deadline counter is started. Also, the `--soft-count` option can not be used along with the `--hard-count` option as logically there can only be one behavior after the maximum number of user deferrals has been met. Finally, other maximum [days deadlines](https://github.com/Macjutsu/super/wiki/Deferment-Days-Deadlines) or [date deadlines](https://github.com/Macjutsu/super/wiki/Deferment-Date-Deadlines) that have passed can override the soft count deadline.

When using [test mode](https://github.com/Macjutsu/super/wiki/Test-Mode), you can simulate being past the maximum soft count deadline by specifying a value of "0":  
`--soft-count=0`

To disable the soft count deadline option use a value of "X": `--soft-count=X`

## Hard count deadline

__Command Option Example:__  
`--hard-count=5`

__Configuration Profile Example:__  
`<key>HardCount</key>
<string>5</string>`

The maximum number of user selected deferrals allowed before the computer automatically restarts for updates without asking the user for approval. However, the user is notified that a restart is pending.

__Hard count deadline notification__

![Hard count deadline notification](https://github.com/Macjutsu/super/blob/main/Images/HardCountNotification.png)

If you also use the `--focus-count` option then it's deadline count must be met before the `--hard-count` deadline counter is started. Also, the `--hard-count` option can not be used along with the `--soft-count` option as logically there can only be one behavior after the maximum number of user deferrals has been met. Finally, other maximum [days deadlines](https://github.com/Macjutsu/super/wiki/Deferment-Days-Deadlines) or [date deadlines](https://github.com/Macjutsu/super/wiki/Deferment-Date-Deadlines) that have passed can override the hard count deadline.

When using [test mode](https://github.com/Macjutsu/super/wiki/Test-Mode), you can simulate being past the maximum hard count deadline by specifying a value of "0":  
`--hard-count=0`

To disable the hard count deadline option use a value of "X": `--hard-count=X`

## Restart all deferral counters

__Command Option Example:__  
`--restart-counts`

Use this option to restart all active defer counters, thus allowing for the maximum number of deferrals again. This option can not be set via a MDM Configuration Profile.

## Delete all count deadlines

__Command Option Example:__  
`--delete-counts`

Delete all locally set deferment count deadlines, thus returning to the default behavior of an unlimited number of deferrals.

This option can not be set via a MDM Configuration Profile. However, any other deferment count deadline options that are specified via a MDM configuration profile will remain in effect. Detailed documentation regarding the deployment of `super` settings via a MDM Configuration Profile can be [found here](https://github.com/Macjutsu/super/wiki/Configure-Settings).
