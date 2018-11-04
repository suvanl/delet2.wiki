delet doesn't require too much additional setup once it's been added to your server, but you can change a number of things to fit your server's needs. A more user-friendly UI will be available to view and edit settings on the dashboard once it has been released.

>**Please note that all command examples on this page use `%` as the prefix.** The prefix may differ for you if you have changed it.

## Viewing settings
To see what delet's current settings are for the current server, run the `set` command. delet's default prefix is `%`, so this command can be run by doing **`%set`**.

Once you have run this command, you'll be presented with something like this:

![settings page](https://vgy.me/TvrbKs.png)

**What does each setting mean?**
- `prefix` - the prefix used on this server to invoke commands
- `modLogChannel` - the **name** of the channel where moderation action logging should take place
- `modRole` - the **name** of the moderator role on this server
- `adminRole` - the **name** of the admin role on this server
- `systemNotice` - if **`true`**, when someone runs a command with insufficient perms, they'll be shown a message saying they have insufficient perms to do so.
- `welcomeChannel` - the **name** of the channel where the welcomeMessage should be sent to when new people join
- `welcomeMessage` - the message that should be sent to the `welcomeChannel` when a new member joins
- `welcomeEnabled` - whether the welcomeMessage should be sent to the welcomeChannel or not
- `currency` - the currency used for the **`flip`** command
- `language` - delet's language (this currently cannot be changed)

The `%set get <key>` command can also be used to view the value of a single setting, e.g. `%set get modRole` will tell you what the current value of the modRole setting is.

## Editing settings
To edit each setting, do `%set edit <key> <newValue>`. For example, doing `%set edit prefix !!` will change delet's prefix to **!!**.

Each setting has a check on it when being changed, meaning, for example, you can only change "Role" settings and "Channel" settings to the names of roles/channels that exist on the server.

## Resetting settings
You can also reset each of the settings to their default values, by doing `%set reset <key>`, e.g. `%set reset welcomeEnabled` will set it back to `false`.

If the setting is already using the default value, delet will send a message saying "this key does not have an override and is already using defaults".
