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
 * **role** : The role that will be given, names or IDs are accepted.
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
 * **title** : What appears at the top of the help message, "Commands" by default.
 * **description** : What appears under the title, "Prefix: ${prefix}" by default.
 * **color** : The color of the bar next to the help message, 0 by default (black). 
 * **thumbnailUrl** : The url to the image that appears next to the help message, the bot's avatar by default.
 * **maxLength** : The max amount of characters a description can have before being trimmed down, to read it completely the command needs to be added as an argument, 60 by default.
 * **maxCommands** : The max amount of commands a page can hold, be careful as the message could go over the message size limit, 10 by default.
### Options that can be added to other commands
 * **hidden** (boolean) : If the command should be hidden from the help message.
 * **usage** (string) : Description of the arguments a command takes, by default it will be parsed from the script.
 * **description** (string) : Description of the command, "No description" will be displayed by default.
### Compatible events
 * command
##  logMessage
### Description
Sends a message with the content of the event in the provided channel, useful to keep track of deleted/edited messages, or simply messages sent that pass the provided Checks. 
### Options
 * **title** : What's at the top of the log message, by default it will tell who did it and where.
 * **color** : The color of the bar next to the log message, 0 by default (black).
 * **channel** : The channel where the logs will be sent, names or IDs are accepted.
### Compatible events
 * messages
##  message
### Description
It'll send a message with the given content, if no channel is provided it'll be sent where the event was triggered.
### Options
 * **channel** : The channel where the message will be sent, names or IDs are accepted.
 * **content** : The message that will be sent, can contain slugs. If a list is given instead one of the contents will be chosen randomly.
 * **raw** : If slugs shouldn't be used, true by default.
 * **react** : Reaction (or list of reactions) that will be added to the message after it's sent, names/unicodes or ids are accepted.
### Compatible events
** IF THE CHANNEL IS PROVIDED, ANY EVENT WILL WORK. OTHERWISE: **
 * command
 * messages
 * voice
 * invites
 * reactions
 * channels