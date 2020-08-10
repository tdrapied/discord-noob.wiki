The Client represents your bot account and everything it can do, some configurations can be modified from there in the main `index.js` file.
## Configurations
* **token** (string) : Token to connect to the bot user that you should have created.
* **prefix** (string) : What will be used to differentiate a normal message from a bot command, can't contain any whitespaces.
* **activity** (Activity) : The status that your bot will have, has two fields, the type of the status (WATCHING, PLAYING, STREAMING) and the text that will come after that, an example can be found [here](https://github.com/AH-REM/discord-noob/blob/master/test/index.js).
* **scripts** (path) : Path to the folder where you will place your custom [Scripts](https://github.com/AH-REM/discord-noob/wiki/Scripts), 'scripts/' by default.
* **checks** (path) : Path to the folder where you will place your custom [Checks](https://github.com/AH-REM/discord-noob/wiki/Checks), 'checks/' by default.
* **slugs** (path) : Path to the folder where you will place your custom [Slugs](https://github.com/AH-REM/discord-noob/wiki/Slugs), 'slugs/' by default.
* **data** (path) : Path to the folder where the different modules will save their data (example: for the warn script, the list of people warned), 'data/' by default.

## For module developers
The Client can be obtained with different methods, the easiest one should be via the [eventEmitter](https://github.com/AH-REM/discord-noob/wiki/Creating-custom-Modules#event-emitters) and it contains a handful of useful properties:
* **noobOptions** : the options used when instantiating the client, as explained above.
* **data** : a simple way to store persistent data, explained more in detail [here](https://github.com/AH-REM/discord-noob/wiki/Creating-custom-Modules#Data-Storage).
* **tempData** : a simple object where you can store temporary stuff, an example of usage is listing the modules that only need to be verified once via the `unique` array.
* **validateActions()** : will rerun all the verifications and disable/re-enable the modules that are now available.