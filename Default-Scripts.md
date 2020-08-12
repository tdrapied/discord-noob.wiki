Here's a list of the [Scripts](https://github.com/AH-REM/discord-noob/wiki/Scripts) included with the module, they don't need to be added to the Scripts folder bur can be overriden by a custom Script placed on that folder:
*Remember that [Checks](https://github.com/AH-REM/discord-noob/wiki/Checks) can set the conditions when these would work so don't forget to check those out as well*
##  ban
### Description
As a command it'll ban the member provided as an argument, with a default reason or one provided.
For any other event, it'll ban the user who emmited it (the user who sent a message, added a reaction, joined a voice channel, etc).
### Options
 * **reason** : The default reason for the ban.
 * **days** : The amount of days of messages that will be deleted from the banned user.
### Compatible events
 * command
 * messages
 * guildMembers
 * voice
 * invites
 * bans
 * reactions
##  giveRole
### Description
It'll give a role to the user who triggered this event (executed the command, sent the message, added the reaction, joined the voice channel, etc).
### Options
 * **role** : The default reason for the ban.
### Compatible events
 * command
 * messages
 * guildMembers
 * voice
 * invites
 * bans
 * reactions
##  help
### Description
It'll send a fancy message listing the available commands, those with the prefix disabled will be hidden. If a command name is provided as an argument more info about it will be displayed, if it's a Group it'll list the commands it contains, for nested groups they can be included as different arguments. The commands are grouped by pages, if the last argument is a number it'll show that page.
### Options
 * **Title** : The default reason for the ban.
 * **Title** : The default reason for the ban.
 * **Title** : The default reason for the ban.
 * **Title** : The default reason for the ban.
### Compatible events
 * command