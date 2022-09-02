Once you have figured out which `super` options you prefer, you can deploy the settings via command line, your own custom script, or a MDM Configuration Profile.

## Configure via command line or script

When `super` is running it maintains a settings file similar to a regular application. This means that many `super` options passed in via command line or script are automatically saved the first time you use them. For example, you only need to use the `--test-mode` option once. After that, every time you run `super` it remains in test mode until you disable it. To disable test mode you use the `--no-test-mode` option.

The `super` settings file is /Library/Management/super/com.macjutsu.super.plist. While you can technically edit this settings file directly, you should avoid this and simply use the built-in `super` options.

## Reset local `super` settings

__Command Option Examples:__  
`--reset-super` or `-x` or `-X`

Delete all locally saved non-credential options, thus returning `super` to its defaults.

Resetting `super` can be especially useful after exploring features and options in test mode. You can also use this option along with `--delete-accounts` to delete any saved update credentials. Lastly, you can use the `--reset-super` option along with the `--skip-updates` option to fully disable any active or deferred `super` update workflows. With this combination of options, the `super` workflow will delete any local `super` settings, kill any existing `super` processes, and delete the `super` LaunchDaemon.

This option can not be set via a MDM Configuration Profile. However, any other options that are specified via a MDM configuration profile will remain in effect, as documented later on this page.

## MDM Configuration Profile

If there are specific `super` options you plan to set permanently then you should consider deploying these settings via a MDM configuration profile. In addition to over-the-air deployment, using a MDM Configuration profile also allows you to enforce your options. In other words, if a specific `super` option is deployed via a MDM Configuration Profile then it cannot be changed locally.

The MDM Configuration Profile specification allows for custom settings deployed via application specific preference domains. In the case of `super`, the preference domain is `com.macjutsu.super`. Throughout this Wiki you'll find "Configuration Profile Examples" detailing the option-specific keys to be used in the `super` MDM Configuration Profile.

The `super` repository contains a variety of MDM example files:

* [Jamf Pro ID only example as a .plist](https://github.com/Macjutsu/super/blob/main/Example-MDM/Jamf-Pro-ID-Only-Example-com.macjutsu.super.plist)
* [Jamf Pro ID only example as a .mobileconfig](https://github.com/Macjutsu/super/blob/main/Example-MDM/Jamf-Pro-ID-Only-Example-com.macjutsu.super.mobileconfig)
* [All `super` options example as a .plist](https://github.com/Macjutsu/super/blob/main/Example-MDM/All-Options-Example-DO-NOT-DEPLOY-com.macjutsu.super.plist)
* [All `super` options example as a .mobileconfig](https://github.com/Macjutsu/super/blob/main/Example-MDM/All-Options-Example-DO-NOT-DEPLOY-com.macjutsu.super.mobileconfig)

__DO NOT DEPLOY the "all options" examples as is. These examples only templates and you should remove all preference keys that are not required by your deployment.__

### DO NOT DEPLOY the "all options" examples as is. These examples only templates and you should remove all preference keys that are not required by your deployment.

The ".plist" examples will need to be inserted into a Config Profile, whereas the ".mobileconfig" examples are already complete. Consult your vendor-specific MDM documentation for importing custom Configuration Profile settings.
