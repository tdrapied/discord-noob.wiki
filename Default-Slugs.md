Here's a list of the [Slugs](https://github.com/AH-REM/discord-noob/wiki/Slugs) included with `discord-noob`, they don't need to be added to the Slugs folder but can be overriden by a custom Slug placed on that folder:
*If an argument has* `DEFAULT` *next to it, that means it will be the one provided of no argument is given.*
##  author
### Description
Shows some information about user that triggered the event bound to this slug.
### Arguments
 * **mention** : Mention to the user. `DEFAULT`
 * **name** : Either the nickname or the username of the user.
 * **tag** : The tag of the user, aka. "username#discriminator".
 * **id** : The id of the user.
### Compatible events
 * command
 * messages
 * guildMembers
 * voice
 * invites
 * bans
 * reactions
##  guilds
### Description
Shows some information about the guilds this bot is in.
### Arguments
 * **name** : List with the names of all those guilds. `DEFAULT`
 * **id** : List with the ids of all those guilds.
 * **size** : The amount of guilds the bot is in.
### Compatible events
**ANY EVENT**