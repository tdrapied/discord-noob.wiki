Checks are conditions that need to be validated before any script gets executed after an event has been emitted.
## Usage
To use custom checks (ones that aren't included by default), a directory where all those checks are stored needs to be given to the Client as an option in `index.js`: 
```js
(...)
new Noob.Client({
        (...)
        checks: 'path/to/directory/',
        (...)
    });

```
In any of the [YAML](https://github.com/AH-REM/discord-noob/wiki/YAML) files that set up the [actions](https://github.com/AH-REM/discord-noob/wiki/Actions) or [commands](https://github.com/AH-REM/discord-noob/wiki/Commands), each entry can accept a list of checks that are supposed to set the conditions when the [script](https://github.com/AH-REM/discord-noob/wiki/Scripts) will be actually executed.

Checks can accept options and those have to be placed in the **options** map of the entry, bound to a key with the same name as the check, here's an example with the Commands:
```YML
command:
    script: 'echo'
    options:
        hasRole:
            role: 'Test'         # Check specific options
            onError: 'message'   # The script that will be executed if the check isn't validated
            message:             # The regular options for that script
                content:
                    - 'Nope'
                react:
                    - '❌'
    checks:
        - 'hasRole'
```
All the checks have an **onError** option, that points to the [script](https://github.com/AH-REM/discord-noob/wiki/Scripts) to be executed if the check isn't validated, by default no script will be executed.