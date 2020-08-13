Here's a list of the [Scripts](https://github.com/AH-REM/discord-noob/wiki/Scripts) included with `discord-noob`, they don't need to be added to the Scripts folder but can be overriden by a custom Script placed on that folder:
*Remember that [Checks](https://github.com/AH-REM/discord-noob/wiki/Checks) can set the conditions when these would work so don't forget to check those out as well.*
##  ban
### Description
As a command it'll ban the member provided as an argument, with a default reason or one provided.
For any other event, it'll ban the user who emmited it (the user who sent a message, added a reaction, joined a voice channel, etc). It's compatible with `moderationInfo` with the key "bans".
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
 * **parse** : If slugs should be used, false by default.
 * **react** : Reaction (or list of reactions) that will be added to the message after it's sent, names/unicodes or ids are accepted.
### Compatible events
**IF THE CHANNEL IS PROVIDED, ANY EVENT WILL WORK. OTHERWISE:**
 * command
 * messages
 * voice
 * invites
 * reactions
 * channels
##  moderationInfo
### Description
It'll send a message listing the moderation history (bans, warnings, tempbans, etc) of the user triggering the event or if it's a command a member can be provided as an argument.
### Options
 * **color** : The color of the bar next to the message, 0 by default (black).
 * **enabled** : List of the "keys" of the moderation scripts that are enabled, those compatible should have it in their description, with their "key".
 * **separator** : The text that will be used to separate different cases, "\n**----------**\n" by default.
### For module developers
This script will parse the data stored under the "moderation" [data](https://github.com/AH-REM/discord-noob/wiki/Creation-custom-Modules#clientdata) category. The data in that category has to be stored in this form:
```js
{guild_id:
  {user_id:
    {"moderationKey":
      [ {DATA}
      ]
    }
  }
}
```
The data from `DATA` will be parsed and some of the values will be replaced with human readable info based on the property name:
 * `date | expire` : will convert an epoch time into a human readable datetime.
### Compatible events
 * command
 * messages
 * guildMembers
 * voice
 * invites
 * bans
 * reactions
##  reactionRole
### Description
For the provided message, if the provided reaction is added/removed the provided role will be added/removed.
### Options
 * **role** : The role that will be given/removed, names or IDs are accepted.
### Compatible events
 * reactions (`messageReactionAdd` to give roles, `messageReactionRemove` to remove them)
##  console
### Description
It'll send a message on the console.
### Options
 * **content** : The message content.
 * **parse** : If slugs should be used, false by default.
### Compatible events
**ANY EVENT**
##  tempban
### Description
As a command it'll tempban the member provided as an argument, with a default reason/time or the ones provided.
For any other event, it'll tempban the user who emmited it (the user who sent a message, added a reaction, joined a voice channel, etc). After the time provided the user will be unbanned. It's compatible with `moderationInfo` with the key "tempbans".
### Options
 * **reason** : The default reason for the ban.
 * **days** : The amount of days of messages that will be deleted from the banned user.
 * **time** : The time after which the user will be unbanned, they can have the form "X (seconds|minutes|hours|days)" or "Xs|m|h|d".
### Compatible events
 * command
 * messages
 * guildMembers
 * voice
 * invites
 * bans
 * reactions
##  warn
### Description
As a command it'll warn the member provided as an argument, with a default reason or the one provided.
For any other event, it'll warn the user who emmited it (the user who sent a message, added a reaction, joined a voice channel, etc). It's compatible with `moderationInfo` with the key "warns".
### Options
 * **reason** : The default reason for the ban.
 * **days** : The amount of days of messages that will be deleted from the banned user.
 * **time** : The time after which the user will be unbanned, they can have the form "X (seconds|minutes|hours|days)" or "X(s|m|h|d)".
### Compatible events
 * command
 * messages
 * guildMembers
 * voice
 * invites
 * bans
 * reactions