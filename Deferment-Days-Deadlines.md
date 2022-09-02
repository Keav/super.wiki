Deferment days deadlines allow you to specify the maximum number of days after that the user is allowed to defer after the "zero day". As a default, the zero day is automatically set to the date and time when `super` identifies (via local `softwarupdate`) that a restart-required software update is available. You can set multiple deferment days deadlines with one of each type; focus, soft, and hard.

__Days deadline dialog__

![Days deadline dialog](https://github.com/Macjutsu/super/blob/main/Images/DaysDateDialog.png)

## Focus days deadline

__Command Option Example:__  
`--focus-days=3`

__Configuration Profile Example:__  
`<key>FocusDays</key>
<string>3</string>`

The maximum number of days that automatic deferrals are allowed if the system is in user-enabled Focus/Do Not Disturb or when a process has requested that the display not go to sleep (for example, during an active meeting). After the focus days deadline has passed, the update restart dialogs always appear even if the user is in Focus/Do Not Disturb.

When used along with the `--soft-days` or `--hard-days` options, logically the `--focus-days` value must always be the least number of days. Also, other maximum [count deadlines](https://github.com/Macjutsu/super/wiki/Deferment-Count-Deadlines) or [date deadlines](https://github.com/Macjutsu/super/wiki/Deferment-Date-Deadlines) that have passed can override the focus days deadline.

You should also consider setting the `--focus-defer` option, otherwise the focus deferment timer is based on the  
`--default-defer` timer. Detailed documentation regarding deferment timer options can be [found here](https://github.com/Macjutsu/super/wiki/Deferment-Options).

When using [test mode](https://github.com/Macjutsu/super/wiki/Test-Mode), you can simulate being past the maximum focus days deadline by specifying a value of "0":  
`--focus-days=0`

To disable the focus days deadline option use a value of "X": `--focus-days=X`

## Soft days deadline

__Command Option Example:__  
`--soft-days=5`

__Configuration Profile Example:__  
`<key>SoftDays</key>
<string>5</string>`

The maximum number of deferral days allowed before showing the soft deadline dialog. The soft deadline is an interactive update restart dialog indicating that no more deferrals are allowed.

__Soft days deadline dialog__

![Soft days deadline dialog](https://github.com/Macjutsu/super/blob/main/Images/SoftDaysDialog.png)

When used along with the `--focus-days` or `--hard-days` options, logically the `--soft-days` value must always be more than the `--focus-days` value and less than the `--hard-days` value. Also, other maximum [count deadlines](https://github.com/Macjutsu/super/wiki/Deferment-Count-Deadlines) or [date deadlines](https://github.com/Macjutsu/super/wiki/Deferment-Date-Deadlines) that have passed can override the soft days deadline.

When using [test mode](https://github.com/Macjutsu/super/wiki/Test-Mode), you can simulate being past the maximum soft days deadline by specifying a value of "0":  
`--soft-days=0`

To disable the soft days deadline option use a value of "X": `--soft-days=X`

## Hard days deadline

__Command Option Example:__  
`--hard-days=7`

__Configuration Profile Example:__  
`<key>HardDays</key>
<string>7</string>`

The maximum number of days allowed before before the computer automatically restarts for updates without asking the user for approval. However, the user is notified that a restart is pending.

__Hard days deadline notification__

![Hard days deadline notification](https://github.com/Macjutsu/super/blob/main/Images/HardDaysNotification.png)

When used along with the `--focus-days` or `--soft-days` options, logically the `--hard-days` value must always be the most number of days. Also, other maximum [count deadlines](https://github.com/Macjutsu/super/wiki/Deferment-Count-Deadlines) or [date deadlines](https://github.com/Macjutsu/super/wiki/Deferment-Date-Deadlines) that have passed can override the soft days deadline.

When using [test mode](https://github.com/Macjutsu/super/wiki/Test-Mode), you can simulate being past the maximum hard days deadline by specifying a value of "0":  
`--hard-days=0`

To disable the hard days deadline option use a value of "X": `--hard-days=X`

## Manual zero day override

__Command Option Example:__  
`--zero-day=2022-09-01:12:00`

__Configuration Profile Example:__  
`<key>ZeroDay</key>
<string>2022-09-01:12:00</string>`

Instead of having the days deadline counter automatically select the day zero date, this option sets a specific date and time as day zero. Note that you need to manually update this value every time you want to set a new day zero.

To return the default of an automatically selected zero day use a value of "X": `--zero-day=X`

## Restart all deferral days counters

__Command Option Example:__  
`--restart-days`

Use this option to restart the automatically selected zero day date and time, thus allowing for the maximum number of days allowed for deferral again. This option can not be set via a MDM Configuration Profile.

If you also use the manual `--zero-day` option to override the automatically selected zero day, this will also override the restart days option.

## Delete all days deadlines

__Command Option Example:__  
`--delete-days`

Delete all locally set maximum days deadlines and manual day zero date, thus returning to the default of an unlimited number of days allowed for deferrals.

This option can not be set via a MDM Configuration Profile. However, any other deferment days deadline options that are specified via a MDM configuration profile will remain in effect. Detailed documentation regarding the deployment of `super` settings via a MDM Configuration Profile can be [found here](https://github.com/Macjutsu/super/wiki/Configure-Settings).
