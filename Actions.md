Actions represent an "action" that the bot will perform after a certain event is triggered, their set up has been simplified by this project to be easily understood and configured but still allow more complex and specific actions to be made.

## Usage
Actions are set up in a [YAML](https://github.com/AH-REM/discord-noob/wiki/YAML) file, to tell the bot to load that file you simply have to add this line before the start line in the `index.js`, if a path to a folder is given, all the files in that folder will be loaded, so you can separate the actions in files to keep it in order and only have to write one loading line:
```js
const noob = new Noob.Client({(...)});
(...)
await noob.load('action', 'path/to/file');
(...)
noob.start();
```
A basic action is defined by the [event](https://github.com/AH-REM/discord-noob/wiki/Events) it reacts to and the [script](https://github.com/AH-REM/discord-noob/wiki/Scripts) it'll execute once its called, that would be translated to this in the YAML file:
```YML
action_name:
    script: 'ready'
    event: 'ready'
```
## Action settings
* **script** (string) : Name of the [script](https://github.com/AH-REM/discord-noob/wiki/Scripts) that will be called by the action.
* **event** (string | string[]) : Name of the [event](https://github.com/AH-REM/discord-noob/wiki/Events) or list of events that will trigger the action.
* **checks** (string[]) : List of the [checks](https://github.com/AH-REM/discord-noob/wiki/Checks) that need to be validated before the [script](https://github.com/AH-REM/discord-noob/wiki/Scripts) is executed.
* **options** (Map) : Map storing the options for the modules.
Some advanced modules may ask for other settings, more info can be found in their description.