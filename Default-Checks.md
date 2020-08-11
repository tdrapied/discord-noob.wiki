Here's a list of the [Checks](https://github.com/AH-REM/discord-noob/wiki/Checks) included with the module, they don't need to be added to the Checks folder bur can be overriden by a custom Check placed on that folder:
##  guildOwner
### Description
Only the owner of the guild will validate this check.
### Options
 * **onError** : The script that will be called if this check isn't validated.
### Compatible events
 * command
 * messages
 * guildMembers
 * voice
 * invites
 * bans (since the owner can't be banned this one will never be valid)
 * reactions
##  inChannel
### Description
This check will only be validated in a specific channel.
### Options
 * **onError** : The script that will be called if this check isn't validated.
 * **channel** : The channel or list of channels where this check will work, names or ids are accepted.
### Compatible events
 * command
 * messages
 * voice
 * channels
 * invites
 * reactions
##  inGuild
### Description
This check will only be validated in a specific guild.
### Options
 * **onError** : The script that will be called if this check isn't validated.
 * **guild** : The guild where this check will work, names or ids are accepted.
### Compatible events
 * command
 * messages
 * emoji
 * guildMembers
 * roles
 * voice
 * reactions
 * guilds
 * bans
##  hasRole
### Description
Only someone with the given role can validate this check.
### Options
 * **onError** : The script that will be called if this check isn't validated.
 * **role** : The role (or list of roles) that's needed, names or ids are accepted.
### Compatible events
 * command
 * messages
 * voice
 * guildMembers
 * invites
 * bans
 * reactions
##  contains
### Description
Verifies if the message contains word, phrase, unicode emote or [RegExp](https://en.wikipedia.org/wiki/Regular_expression), in the case of reactions it will check their name for guild ones and their unicode emote for the default ones.
### Options
 * **onError** : The script that will be called if this check isn't validated.
 * **content** : The word, phrase, etc that needs to be present, a list can also be given if multiple things are accepted.
### Compatible events
 * command
 * messages
 * reactions