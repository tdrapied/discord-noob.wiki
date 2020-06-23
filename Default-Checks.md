Here's a list of the Checks included with the module, they don't need to be added to the Checks folder and can be overriden by a custom Check placed on that folder:
##  guildOwner
### Description
Only the owner of the guild can trigger this event.
### Options
 * **onError** : The script that will be called if this check isn't validated.
### Compatible events
 * message
##  inChannel
### Description
This event can only be triggered in a specific channel.
### Options
 * **onError** : The script that will be called if this check isn't validated.
 * **channel** : The channel where this event will work, names or ids are accepted.
### Compatible events
 * message
##  inGuild
### Description
Only someone with the given role can trigger this event.
### Options
 * **onError** : The script that will be called if this check isn't validated.
 * **guild** : The guild where this event will work, names or ids are accepted.
### Compatible events
 * message
##  hasRole
### Description
Only someone with the given role can trigger this event.
### Options
 * **onError** : The script that will be called if this check isn't validated.
 * **role** : The role that's needed, names or ids are accepted.
### Compatible events
 * message