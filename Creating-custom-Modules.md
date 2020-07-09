*This page has been made for developers willing to create their own modules, a basic knowledge of javascript, node.js and discord.js is needed.*

# Event Emitters

The different events that the regular Discord Client emits and handles with Client.on *(cf. https://discord.js.org/#/docs/main/stable/class/Client)* are fully supported by this framework through a single interface, the `eventEmitter`, that is defined as follows:
```javascript
    {event : string,        // Name of the event, used to handle it differently depending on the event that calls it.
     eventArgs : Any[],     // An Array with the arguments that the event would usually give, ex. (messageReaction, user) for "messageReactionAdd"
     client : Noob.Client,  // The Client that emitted this event
     arguments : string[]}  // In a command, the arguments that the user provided. 
```
*Note: An additional event "command" has been added to differentiate a regular message event and a command that sometimes expects other arguments*

This allows the developers to support with a single module a range of events, and ultimately allow the framework user to choose how they will use them.

The developers creating modules should try to support as many events as possible, to avoid having the same name several times but for different events, as long as that specific Check/Script/Slug makes any sense with it and to send a `console.error` if an unexpected event was received. Some utilities have been left at your disposal to make handling different event easier:

## Converters
Mostly used in commands and options, they take an `eventEmitter` and an identifier of a Discord object (name, id, tag, mention, ...) and returns the object, here's an example of usage:
```js
const { Converters } = require('discord-noob');

let role = Converters.role(eventEmitter, options.role);

if (role) console.log(role.id);
```
The current supported objects are roles, channels, guilds and user/members.

## Extractors
Recommended to be used as often as possible, returns a Discord object from an eventEmitter, no matter the event it is (as long as you can get that object from that event somehow). This makes making modules compatible with as many events as possible easier , here's an example of usage:
```js
const { Extracors } = require('discord-noob');

let author = Extractors.member(eventEmitter);

if (author) console.log(`The user ${author} caused the event ${eventEmitter.event}.`);
```
The current supported objects are members, users, guilds and channels.

# Checks

Checks are handled as node modules and are meant to export certain functions that represent what they are doing.

## Properties

* **main condition** (`module.exports` or `exports.run`) : it's a Function of the form `(options, eventEmitter) => boolean`, it's supposed to verify whatever it has to verify from the eventEmitter and return a boolean with the result.
* `exports.isAvailable` : Function of the form `(client, options) => boolean`, contains verification and setup instructions to verify that the check will work properly, it will be run by default with the ready event, if the check is needed by any Action or Command.

# Scripts

Scripts are handled as node modules and are meant to export certain functions that represent what they are doing.

## Properties

* **main script** (`module.exports` or `exports.run`) : it's a Function of the form `(options, eventEmitter, [...args]) => boolean`, the args are only present if this script is called by a Command and with those the script will do whatever it's supposed to do.
* `exports.isAvailable` : Function of the form `(client, options) => boolean`, contains verification and setup instructions to verify that the script will work properly, it will be run by default with the ready event, if the script is needed by any Action or Command.
* `exports.calcMin` and `exports.calcMax` : Those are used to calculate the amount of arguments this script is supposed to recieve, if those properties don't exist the definition of the **main script** will be used to calculate them *Ex: (options, eventEmitter, arg1, arg2 = 'default') => minArgs = 1 && maxArgs = 2*