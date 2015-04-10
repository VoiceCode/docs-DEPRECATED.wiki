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

You can see the different aspects of this command by just looking at it. The following section goes into detail.

## Command API

### Name

The command name is the most important aspect of a command. By default, the command name is what must be spoken to trigger the command's action.

In the above example, the command name is "junk".

### Kind

The "kind" tells VoiceCode how to execute the command. There are currently 4 kinds of commands:

- action
  - the command will define an "action" function that will be called
- text
  - the command will define a "transform" function that will transform the textual input
- historic
  - the command will look back at previous commands and do something fancy
- combo
  - the command will reference a series of one or more other commands and perform those commands in sequence

### Grammar Type

The "grammarType" parameter tells the parser how this command should fit in a phrase, and what types of arguments it should receive.

The available grammar types are:

- numberCapture
## Choosing A Command Name
## Choosing A Grammar Type
## Choosing An Activation Scope