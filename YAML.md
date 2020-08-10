YAML can be seen as a way of writing data that the computer (discord-noob in this case) can analyse and read properly, and here's a small tutorial on how to write in that format.

Example files can be found [here](https://github.com/AH-REM/discord-noob/tree/master/test), those ending with a .yml, 

*This tutorial is based on [this one](https://learnxinyminutes.com/docs/yaml/), this tutorial is quite simplified so if you are curious check the original one.*

* *Comments* : Messages meant for humans to read but that the computer should ignore (for example to explain what that command is supposed to do) 
```
# Comments in YAML look like this.
```
* *Maps* : Links a key to a value, in the regular discord-noob configurations, the key is something that we want to set (options, aliases, events) and the value is what do you want to set it to, different types of values can be sent.
```
# Equivalent to a dictionary, hash or object in other languages.
key: value
another_key: Another value goes here.
a_number_value: 100
scientific_notation: 1e+12
boolean: true
key with spaces: value
# UTF-8/16/32 characters need to be encoded
Superscript two: \u00B2
```
* *Collections* : There are two main types of collections (keys that have values that store more complex data): sequences, instead of having one value you have a list of values, and nested maps, basically a key that has inside a list of keys each one linked to a different value, those are used a lot since they give a sense of hierarchy (you have one command (key) that has a certain amount of options (value) those options have a name (key) that have each an asigned value) 
```
# Nesting uses indentation. 2 space indent is preferred (but not required).
a_nested_map:
  key: value
  another_key: Another Value
  another_nested_map:
    hello: hello

# An example with a command
# The hierachy can be seen clearly and it looks clean
hello:
  prefix: false
  script: 'message'
  options:
    message: 
      content: 'world'
    definedArgCount: true

# Sequences (equivalent to lists or arrays) look like this
# (note that the '-' counts as indentation):
a_sequence:
  - Item 1
  - Item 2
  - 0.5  # sequences can contain disparate types.
  - Item 4
  - key: value
    another_key: another_value
  -
    - This is a sequence
    - inside another sequence
```