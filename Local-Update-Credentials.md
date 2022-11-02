__Even with root privileges `super` can not enforce software updates on Mac computers with Apple Silicon without additional update credentials.__

For Mac Computers with Apple Silicon `super` supports a local software update workflow via the `softwareupdate` command. However, this method requires access to local update credentials for Mac computers with Apple Silicon. (Mac computers with Intel do not require additional local software update credentials.) To facilitate this update credential requirement `super` supports two methods; an existing local account or a local `super` service account.

Alternately, for computers (Intel or Apple Silicon) with macOS 11.5 or later, `super` also supports a MDM push software update workflow via [Jamf Pro API credentials](https://github.com/Macjutsu/super/wiki/Jamf-Pro-API-Credentials).

__If multiple valid update credential methods are provided then the priority order is as follows; an existing local account, then the local 'super' service account, and finally the MDM push via Jamf Pro API credentials.__

## Update via existing local account

__Command Options Example:__  
`--local-account='labadmin' --local-password='ThisIs@Test'`

An existing local (standard or admin) user account name and password with [volume ownership privileges](https://support.apple.com/guide/deployment/use-secure-and-bootstrap-tokens-dep24dbdcf9e) that can be used to authenticate the local `softwareupdate` command.

These credentials are only validated and saved on Mac computers with Apple Silicon. Also, these credentials can not be set via a MDM Configuration Profile as doing so would make them visible to any macOS user. However, these credentials are stored in the System keychain which can be viewed by any local admin user.

When deploying `super` using the command line, if either the account name or password use any special characters or spaces then you should surround the text with single `'` quotes. __However, when deploying `super` using a [Jamf Pro Policy with Script Parameters](https://github.com/Macjutsu/super/wiki/Jamf-Pro-Deployment#jamf-pro-policy) do not use single quotes.__

__Jamf Pro Policy Script Parameters Example:__  
`--local-account=labadmin --local-password=ThisIs@Test`

## Update via local `super` service account

__Command Options Example:__  
`--admin-account='macadmin' --admin-password='ThisIs@Test'`

An existing local admin user account name and password with [volume ownership privileges](https://support.apple.com/guide/deployment/use-secure-and-bootstrap-tokens-dep24dbdcf9e) that can be used to automatically generate a `super` service account to authenticate the local `softwareupdate` command.

These credentials are only used temporarily for the creation of a local `super` service account on Mac computers with Apple Silicon. In other words, these credentials are not saved to the computer.

These credentials can not be set via a MDM Configuration Profile as doing so would make them visible to any macOS user. However, the credentials for the resulting local `super` service account are stored in the System keychain which can be viewed by any local admin user.

When deploying `super` using the command line, if either the account name or password use any special characters or spaces then you should surround the text with single `'` quotes. __However, when deploying `super` using a [Jamf Pro Policy with Script Parameters](https://github.com/Macjutsu/super/wiki/Jamf-Pro-Deployment#jamf-pro-policy) do not use single quotes.__

__Jamf Pro Policy Script Parameters Example:__  
`--admin-account=macadmin --admin-password=ThisIs@Test`

### Local `super` service account details

As a default behavior, the automatically generated local `super` service account has the following characteristics:

* Account name: super
* Full name: Super Update Service
* Password generated automatically via the `uuidgen` command
* No admin privileges
* No login privileges (no home folder or shell)
* Hidden in login window or Users & Groups preferences
* If FileVault is enabled, this account is visible at startup and can unlock the drive

You can customize the local `super` service account name, full name, and password via the `--super-account` and  
`--super-password` options as documented later on this page.

The [volume ownership privileges](https://support.apple.com/guide/deployment/use-secure-and-bootstrap-tokens-dep24dbdcf9e) required for the local `super` service account also makes the account visible at the FileVault startup screen. That being said, even though this account can unlock the FileVault drive it can not log into the computer either locally or remotely.

### PPPC requirements to create the `super` service account

The attempt to create a local `super` service account triggers a [privacy authorization](https://support.apple.com/guide/security/controlling-app-access-to-files-secddd1d86a6) dialog that must be accepted for the account creation process to complete. 

You can avoid this dialog by deploying a [Privacy Preferences Policy Control (PPPC) MDM Configuration Profile](https://support.apple.com/guide/deployment/privacy-preferences-policy-control-payload-dep38df53c2a). Specifically, you must allow the process that starts `super` the "SystemPolicySysAdminFiles" privilege.

Detailed documentation regarding the deployment of a MDM Configuration Profile that allows Jamf Pro to automatically create the `super` service account can be [found here](https://github.com/Macjutsu/super/wiki/Jamf-Pro-Deployment).


## Custom local `super` service account

__Command Options Example:__  
`--super-account='updateuser' --super-password='ThisIs@Test'`

Specify a custom account name and/or password for the local `super` service account.

To create or modify the local `super` service account you must also provide appropriate admin credentials per the  
`--admin-account` and `--admin-password` options as documented previously on this page.

Using the `--super-account` option overrides both the default service account name and full name for the local `super` service account. The `--super-password` option only overrides the default generated (via `uuidgen`) local `super` service account password.

These credentials can not be set via a MDM Configuration Profile as doing so would make them visible to any macOS user. However, the credentials for the resulting local `super` service account are stored in the System keychain which can be viewed by any local admin user.

When deploying `super` using the command line, if either the account name or password use any special characters or spaces then you should surround the text with single `'` quotes. __However, when deploying `super` using a [Jamf Pro Policy with Script Parameters](https://github.com/Macjutsu/super/wiki/Jamf-Pro-Deployment#jamf-pro-policy) do not use single quotes.__

__Jamf Pro Policy Script Parameters Example:__  
`--super-account=updateuser --super-password=ThisIs@Test`

## Delete all update credentials

__Command Option Examples:__  
`--delete-accounts` or `-D`

Delete all previously saved update credentials.

This includes deleting any saved account credentials and any automatically generated local `super` service account. This option can not be set via a MDM Configuration Profile.
