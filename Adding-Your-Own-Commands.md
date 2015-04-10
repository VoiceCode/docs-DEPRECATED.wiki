## Where To Put Them

To start off with, you can add your own commands to the following file:

    ~/voicecode/commando/user/commands.coffee

Once you add a lot of commands, you may want to separate them into multiple files. To do that, just create new files under that same directory, and name them whatever you like. They can be CoffeeScript (.coffee), or JavaScript (.js) files.

Eventually, creation / editing of your own commands will be performed in some sort of interface, rather than in the source code.

## The components of a command

Let us take a look at is simple example command, namely the "junk" command.

```
"junk":
    kind: "action"
    grammarType: "individual"
    description: "press the delete key"
    aliases: ["junks", "junked"]
    tags: ["deleting"]
    action: (input) ->
      @key "Delete"
```
## Command API
## Choosing A Command Name
## Choosing A Grammar Type
## Choosing An Activation Scope