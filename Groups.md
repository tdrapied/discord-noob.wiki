Groups are basically commands that hold other commands.

A basic group has a list of commands and a script that it will default to in case none of it's sub-commands fits the call, here's an example of a group:
```YML
group:
    commands:
        echo:
            script: 'echo'
    # A script can be executed if no command fits the 2nd word
    script: 'message'
    options:
        message:
            content:
                - 'Usage: group echo <word>'
```
Checks can be added to groups and they apply for all its sub-commands, so they should help organizing the commands.

They can also be nested together, sky's the limit.