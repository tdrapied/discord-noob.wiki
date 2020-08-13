Slugs are used to include dynamic information into the messages set in the actions' configuration. So that the action can give a more accurate message instead of always sending the same one.

The modules that support slugs will say it in their description and will often have an option to enable/disable slugs.

## Usage
To use custom slugs (ones that aren't included by default), a directory where all those slugs are stored needs to be given to the Client as an option in `index.js`: 
```js
(...)
new Noob.Client({
        (...)
        slugs: 'path/to/directory/',
        (...)
    });

```
Once the specific option to enable slugs has been set those just need to be placed in the messages of the scripts, the slugs have two parts: their main name and an argument, the main name is the slug's name and the argument is a key to get a specific info out of it, here's an example with the Commands:
```YML
command:
  script: 'message'
  options:
    message:
      content: "This bot has already joined {guilds:size} guilds !!"  // This message now contains a slug, the slug is called guilds and argument is size
      parse: true                                                     // The option to enable slugs, it'll depend on the script so check its description
```
The slugs arguments and what they show should be explained in their description.