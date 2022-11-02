__Even with root privileges `super` can not enforce software updates on Mac computers with Apple Silicon without additional update credentials.__

For computers (Intel or Apple Silicon) with macOS 11.5 or later, `super` supports a MDM push software update workflow via [Jamf Pro API](https://developer.jamf.com/jamf-pro/docs/jamf-pro-api-overview) credentials. On older systems the Jamf Pro API credentials will still be validated and saved but the MDM push software update workflow will not be attempted until the system is at least macOS 11.5.

Alternately, for Mac computers with Apple Silicon, `super` also supports workflows that update via [local update credentials](https://github.com/Macjutsu/super/wiki/Local-Update-Credentials). (Mac computers with Intel do not require additional local software update credentials.) 

__If multiple valid update credential methods are provided then the priority order is as follows; an existing local account, then the local 'super' service account, and finally the MDM push via Jamf Pro API credentials.__

__If you are aware of another MDM service that can push macOS software update commands via a public API, then please [submit an Issue](https://github.com/Macjutsu/super/issues) for consideration in a future version of `super`.__

## Update via Jamf Pro API credentials

__Command Options Example:__  
`--jamf-account='superapi' --jamf-password='ThisIs@Test'`

A Jamf Pro user account name and password with appropriate privileges to create macOS software update MDM push commands.

These credentials can not be set via a MDM Configuration Profile as doing so would make them visible to any macOS user. However, these credentials are stored in the System keychain which can be viewed by any local admin user.

When deploying `super` using the command line, if either the account name or password use any special characters or spaces then you should surround the text with single `'` quotes. __However, when deploying `super` using a [Jamf Pro Policy with Script Parameters](https://github.com/Macjutsu/super/wiki/Jamf-Pro-Deployment#jamf-pro-policy) do not use single quotes.__

__Jamf Pro Policy Script Parameters Example:__  
`--jamf-account=superapi --jamf-password=ThisIs@Test`

### Jamf Pro API account privileges

The default Jamf Pro privileges required for the Jamf Pro API account are as follows:

* Jamf Pro Server Objects > Computers Create
* Jamf Pro Server Objects > Computers Read (can be avoided via MDM Configuration Profile)
* Jamf Pro Server Actions > Send Computer Remote Command to Download and Install macOS Update

__Jamf Pro API privileges__

![Jamf Pro API privileges](https://github.com/Macjutsu/super/blob/main/Images/JamfProUserPrivileges.png)

You can significantly reduce the security risk of the Jamf Pro API account by avoiding the Computers Read requirement via the deployment of a MDM Configuration Profile that contains the computer's Jamf Pro ID.

### Jamf Pro ID via MDM Configuration Profile

The "Computers Read" Jamf Pro privilege is only required by `super` to collect the computer's Jamf Pro ID. However, this requirement can also be fulfilled with a MDM Configuration Profile. In other words, you don't have to grant the "Computers Read" privileges to the Jamf Pro API account used by `super` if you also deploy a `super` MDM Configuration Profile that contains the following XML keys:

__Configuration Profile Example:__  
`<key>JamfProID</key>
<string>$JSSID</string>`

Detailed documentation regarding the deployment of `super` settings via Jamf Pro can be [found here](https://github.com/Macjutsu/super/wiki/Jamf-Pro-Deployment).

## Delete all update credentials

__Command Option Examples:__  
`--delete-accounts` or `-D`

Delete all previously saved update credentials.

This includes deleting any saved account credentials and any automatically generated local `super` service account. This option can not be set via a MDM Configuration Profile.