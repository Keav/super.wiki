Deferment date deadlines allow you to specify the final date and time when deferrals are allowed. You can set multiple deferment date deadlines with one of each type; focus, soft, and hard.

__Date deadline dialog__

![Date deadline dialog](https://github.com/Macjutsu/super/blob/main/Images/DaysDateDialog.png)

## Focus date deadline

__Command Option Example:__  
`--focus-date=2022-09-03:12:00`

__Configuration Profile Example:__  
`<key>FocusDate</key>
<string>2022-09-03:12:00</string>`

The last date and time when automatic deferrals are allowed if the system is in user-enabled Focus/Do Not Disturb or when a process has requested that the display not go to sleep (for example, during an active meeting). After the focus date deadline has passed, the update restart dialogs always appear even if the user is in Focus/Do Not Disturb.

At a minimum, you must always specify "year-month-day". Hours are represented by a 24-hour clock, and any non-specified hours or minutes are rounded to "00". When used along with the `--soft-date` or `--hard-date` options, logically the `--focus-date` value must always be the earliest in time. Also, other maximum [count deadlines](https://github.com/Macjutsu/super/wiki/Deferment-Count-Deadlines) or [days deadlines](https://github.com/Macjutsu/super/wiki/Deferment-Days-Deadlines) that have passed can override the focus date deadline.

You should also consider setting the `--focus-defer` option, otherwise the focus deferment timer is based on the  
`--default-defer` timer. Detailed documentation regarding deferment timer options can be [found here](https://github.com/Macjutsu/super/wiki/Deferment-Options).

When using [test mode](https://github.com/Macjutsu/super/wiki/Test-Mode), you can simulate being past the focus date deadline by using a date and time value in the past:  
`--focus-date=2020-01-01`

To disable the focus date deadline option use a value of "X": `--focus-date=X`

## Soft date deadline

__Command Option Example:__  
`--soft-date=2022-09-05:12:00`

__Configuration Profile Example:__  
`<key>SoftDate</key>
<string>2022-09-05:12:00</string>`

The last date and time before showing the soft deadline dialog. The soft deadline is an interactive update restart dialog indicating that no more deferrals are allowed.

__Soft date deadline dialog__

![Soft date deadline dialog](https://github.com/Macjutsu/super/blob/main/Images/SoftDateDialog.png)

At a minimum, you must always specify "year-month-day". Hours are represented by a 24-hour clock, and any non-specified hours or minutes are rounded to "00". When used along with the `--focus-date` or `--hard-date` options, logically the `--soft-date` value must always be after the `--focus-date` in time but before the `--hard-date` in time. Also, other maximum [count deadlines](https://github.com/Macjutsu/super/wiki/Deferment-Count-Deadlines) or [days deadlines](https://github.com/Macjutsu/super/wiki/Deferment-Days-Deadlines) that have passed can override the soft date deadline.

The date and time display can also be customized via script parameters. Detailed documentation regarding customizing the display language can be [found here](https://github.com/Macjutsu/super/wiki/Display-Language).

When using [test mode](https://github.com/Macjutsu/super/wiki/Test-Mode), you can simulate being past the soft date deadline by using a date and time value in the past:  
`--soft-date=2020-01-03`

To disable the soft date deadline option use a value of "X": `--soft-date=X`

## Hard date deadline

__Command Option Example:__  
`--hard-date=2022-09-07:12:00`

__Configuration Profile Example:__  
`<key>HardDate</key>
<string>2022-09-07:12:00</string>`

If this date and time have passed the computer automatically restarts for updates without asking the user for approval. However, the user is notified that a restart is pending.

__Hard date deadline notification__

![Hard date deadline notification](https://github.com/Macjutsu/super/blob/main/Images/HardDateNotification.png)

At a minimum, you must always specify "year-month-day". Hours are represented by a 24-hour clock, and any non-specified hours or minutes are rounded to "00". When used along with the `--focus-date` or `--soft-date` options, the  
`--hard-date` value must always be the latest in time. Also, other maximum [count deadlines](https://github.com/Macjutsu/super/wiki/Deferment-Count-Deadlines) or [days deadlines](https://github.com/Macjutsu/super/wiki/Deferment-Days-Deadlines) that have passed can override the hard date deadline.

The date and time display can also be customized via script parameters. Detailed documentation regarding customizing the display language can be [found here](https://github.com/Macjutsu/super/wiki/Display-Language).

When using [test mode](https://github.com/Macjutsu/super/wiki/Test-Mode), you can simulate being past the hard date deadline by using a date and time value in the past:  
`--hard-date=2020-01-07`

To disable the hard date deadline option use a value of "X": `--hard-date=X`

## Delete all date deadlines

__Command Option Example:__  
`--delete-dates`

Delete all locally set date deadlines, thus returning to the default of no date deadline for deferrals.

This option can not be set via a MDM Configuration Profile. However, any other deferment date deadline options that are specified via a MDM configuration profile will remain in effect. Detailed documentation regarding the deployment of `super` settings via a MDM Configuration Profile can be [found here](https://github.com/Macjutsu/super/wiki/Configure-Settings).
