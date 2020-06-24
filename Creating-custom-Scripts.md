*This page has been made for developpers willing to create their own modules, a basic knowledge of javascript, node.js and discord.js is needed.*

Scripts are handled as node modules and are meant to export certain functions that represent what they are doing.

## Properties

* **main script** (`module.exports` or `exports.run`) : it's a Function of the form `(options, eventEmitter, [...args]) => boolean`, the args are only present if this script is called by a Command and with those the script will do whatever it's supposed to do.
* `exports.isAvailable` : Function of the form `(client, options) => boolean`, contains verification and setup instructions to verify that the script will work properly, it will be run by default when starting the bot if the script is needed by anay Action or Command.
* `exports.calcMin` and `exports.calcMax` : Those are used to calculate the amount of arguments this script is supposed to recieve, if those properties don't exist the definition of the **main script** will be used to calculate them *Ex: (options, eventEmitter, arg1, arg2 = 'default') => minArgs = 1 && maxArgs = 2*