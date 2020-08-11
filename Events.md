Events are what discord uses to inform the bot something has happened, like when a message has been sent, deleted or modified, someone has been banned/unbanned, a reaction has been added/removed to a message, etc.

You can find a list of events and what they represent [here](https://discord.js.org/#/docs/main/stable/class/Client?scrollTo=e-channelCreate), don't be scared, you should only care about their name and their description.

The modules should specify what events they are compatible with, to avoid having to write 40+ events per module description the events have been bundled in groups, when they have a common theme. You can also use that group name when an event is asked in a configuration, and it'll represent all the events of that kind, here's a list of the events grouped :
```YML
channels:
  - channelCreate
  - channelDelete
  - channelUpdate
emojis:
  - emojiCreate
  - emojiDelete
  - emojiUpdate
bans:
  - guildBanAdd
  - guildBanRemove
guilds:
  - guildCreate
  - guildRemove
  - guildUnavailable
  - guildUpdate
guildMembers:
  - guildMemberAdd
  - guildMemberRemove
  - guildMemberUpdate
  - presenceUpdate
  - userUpdate
invites:
  - inviteCreate
  - inviteDelete
messages:
  - message
  - messageDelete
  - messageUpdate
reactions:
  - messageReactionAdd
  - messageReactionRemove
  - messageReactionRemoveAll
roles:
  - roleCreate
  - roleDelete
  - roleUpdate
voice:
  - voiceStateUpdate
  - guildMemberSpeaking
```