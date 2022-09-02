The display icon used in dialogs and notifications can be customized to your liking from either a local image or downloaded via a valid URL image. You can also adjust the size of the display icon within the bounds of the specific display mechanism ([IBM Notifier](https://github.com/IBM/mac-ibm-notifications) or `jamfHelper`).

## Custom display icon

__Command Option Example:__  
`--display-icon=/System/Library/CoreServices/Finder.app/Contents/Resources/Finder.icns`

__Configuration Profile Example:__  
`<key>DisplayIcon</key>
<string>/System/Library/CoreServices/Finder.app/Contents/Resources/Finder.icns</string>`

Local path or http(s) URL to an image file that will replace the default System Settings (or System Preferences) icon in `super` dialogs and notifications.

__Update dialog with a custom icon__

![Update dialog with a custom icon](https://github.com/Macjutsu/super/blob/main/Images/DisplayIcon.png)

If there is a space in a local path, you must use quotes or the escape ( \ ) character. The custom icon is copied to the path set via the `$cachedICON` script parameter. If the local path or URL can not be found, or the custom display icon option is not set, then the image file set via the `$defaultICON` script parameter is used.

To return the display icon to the default System Settings (or System Preferences) icon use a value of "X":  
`--display-icon=X`

## Custom display icon size for [IBM Notifier](https://github.com/IBM/mac-ibm-notifications)

__Command Option Example:__  
`--icon-size-ibm=128`

__Configuration Profile Example:__  
`<key>IconSizeIbm</key>
<string>128</string>`

Size in number of pixels for the alert icon in [IBM Notifier](https://github.com/IBM/mac-ibm-notifications) generated dialogs and notifications.

This overrides the default [IBM Notifier](https://github.com/IBM/mac-ibm-notifications) display icon size which is set to 96 pixels via the `$ibmNotifierIconSIZE` script parameter. Any size less than 32 pixels or more than 150 pixels is rounded accordingly.

To return the display icon size to the default use a value of "X":  
`--icon-size-ibm=X`

## Custom display icon size for `jamfHelper`

__Command Option Example:__  
`--icon-size-jamf=128`

__Configuration Profile Example:__  
`<key>IconSizeJamf</key>
<string>128</string>`

Size in number of pixels for the alert icon in `jamfHelper` generated dialogs and notifications.

This overrides the default `jamfHelper` display icon size which is set to 96 pixels via the `$jamfHelperIconSIZE` script parameter. Any size less than 32 pixels or more than 256 pixels is rounded accordingly.

To return the display icon size to the default use a value of "X": `--icon-size-jamf=X`
