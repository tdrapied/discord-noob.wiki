Checks are conditions that need to be validated before any script gets executed after an event has been emitted.
## Usage
To be used, a directory where all the checks are stored needs to be given to the Client as an option: 
```js
(...)
new Noob.Client({
        (...)
        checks: 'path/to/directory/',
        (...)
    });

```
In any of the YAML files that set up the events, each entry can accept a list of checks that are supposed to set the conditions when the script will be actually executed.

Checks can accept options and those have to be placed in the **options** object of the entry, inside an object with the same name as the check, here's an example with the Commands:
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
All the checks have an **onError** option, that points to the script to be executed if the check isn't validated, by default no script will be executed.