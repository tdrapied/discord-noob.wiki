Scripts are a set of instructions that will be executed after an event occurs, as long as all the checks are validated.

They can go from something simple (sending a [message](https://github.com/AH-REM/discord-noob/wiki/Default-Scripts#message)) to something very complex (sending a [*Help*](https://github.com/AH-REM/discord-noob/wiki/Default-Scripts#help) message with all the commands loaded) so they are the heart of this project.

## Usage
To use custom scripts (ones that aren't included by default), a directory where all those scripts are stored needs to be given to the Client as an option in `index.js`: 
```js
(...)
new Noob.Client({
        (...)
        scripts: 'path/to/directory/',
        (...)
    });

```
In any of the [YAML](https://github.com/AH-REM/discord-noob/wiki/YAML) files that set up the [actions](https://github.com/AH-REM/discord-noob/wiki/Actions) or [commands](https://github.com/AH-REM/discord-noob/wiki/Commands), each entry needs to be supplied a script that will be executed.

Scripts can accept options and those have to be placed in the **options** map of the entry, bound to a key with the same name as the script, here's an example with the Commands:
```YML
command:
  script: 'message'
  options:
    message:                   // Key with the name of the script
      content: 'Test message'  // Options for that specific script
      react: '🍆'
```