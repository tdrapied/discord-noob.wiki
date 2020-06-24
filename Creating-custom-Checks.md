*This page has been made for developpers willing to create their own modules, a basic knowledge of javascript, node.js and discord.js is needed.*

Checks are handled as node modules and are meant to export certain functions that represent what they are doing.

## Properties

* **main condition** (`module.exports` or `exports.run`) : it's a Function of the form `(options, eventEmitter) => boolean`, it's supposed to verify whatever it has to verify from the eventEmitter and return a boolean with the result. For specific checks depending on the type of the eventEmitter, import `discord.js` and verify their type.
* `exports.isAvailable` : Function of the form `(client, options) => boolean`, contains verification and setup instructions to verify that the check will work properly, it will be run by default when starting the bot if the check is needed by anay Action or Command.