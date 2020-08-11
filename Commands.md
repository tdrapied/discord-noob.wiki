Commands are user messages that expect a specific response from the bot, their set up has been simplified by this project to be easily understood and configured but still allow more complex and specific commands to be made.

## Usage
Commands are set up in a [YAML](https://github.com/AH-REM/discord-noob/wiki/YAML) file, to tell the bot to load that file you simply have to add this line before the start line. If a path to a folder is given, all the files in that folder will be loaded, so you can separate the commands in files to keep it in order and only have to write one loading line: 
```js
const noob = new Noob.Client({(...)});
(...)
await noob.load('command', 'path/to/file');
(...)
noob.start();
```
A basic command is defined by its name and the [script](https://github.com/AH-REM/discord-noob/wiki/Scripts) it'll execute once its called, that would be translated to this in the YAML file:
```YML
command_name:
    script: 'message'
```
## Command settings
* **script** (string) : Name of the [script](https://github.com/AH-REM/discord-noob/wiki/Scripts) that will be called by the command.
* **prefix** (boolean) : If a prefix is needed before the command's name, true by default unless we are in a [Group](https://github.com/AH-REM/discord-noob/wiki/Groups).
* **aliases** (string[]) : List of names, the command will be triggered by those as well as the main one.
* **delete** (integer) : Time in ms after which the message calling the command will be deleted, -1 by default.
* **checks** (string[]) : List of the [checks](https://github.com/AH-REM/discord-noob/wiki/Checks) that need to be validated before the [script](https://github.com/AH-REM/discord-noob/wiki/Scripts) is executed.
* **options** (Map) : Map storing the options for the modules.
Some advanced modules may ask for other options, for example the [default help script](https://github.com/AH-REM/discord-noob/wiki/Default-Scripts#help), more info can be found in their description.
## Argument parsing
A message sent by a user will be automatically parsed, and if the first word (or words for [Groups](https://github.com/AH-REM/discord-noob/wiki/Groups)) fits one of the names or aliases set up by the YAML file, the [checks](https://github.com/AH-REM/discord-noob/wiki/Checks) will be performed, the [script](https://github.com/AH-REM/discord-noob/wiki/Scripts) will be executed and the rest of the arguments will be sent to the [script](https://github.com/AH-REM/discord-noob/wiki/Scripts) properly separated.
By default each whitespace marks the beginning of a new argument, unless it's between quotations *("word word")* or it's escaped with a backslash (\\). Since those are treated as special characters, you'll need to escape them to be able to use them normally (`\\\\O/` will become `\\O/`).
## Argument count restriction
Some commands may require the amount of arguments provided to be in a certain range, this restriction is natively supported (disabled by default) using certain options in the **options** setting:
* **definedArgCount** (boolean) : If this restriction is enabled, false by default.
* **minArgs** and **maxArgs** (integer) : The minimum/maximum amount of arguments needed (included), by default they will be parsed from the command script.
* **argCountError** (string) : The message to send if the count isn't in the range, no message is sent by default.