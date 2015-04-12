VoiceCode gives you a lot of power when it comes to 'context-sensitive' commands.

Every VoiceCode command is a JavaScript function that runs in real-time, calling out to the command API to perform actions. This means any arbitrary logic can be performed to check for things like the current application, the current 'mode' or any other state or global variable. You can even configure your IDE to send relevant or contextual information to VoiceCode in the background, so when a command is executed, it has the relevant context needed to make decisions about what actions to perform.


## Application Context

Whenever you switch applications, whether or not you do it using VoiceCode commands, the `Application` component of context will always stay in sync with your current foreground application.

You can configure any command to operate differently in different application contexts. For example, the following command definition declares a command called `shackle`, which is intended to 'select' the entire line of text that the cursor is currently in. Sublime Text it will press `command-L`, while in every other application it will default to pressing `command-LeftArrow` then `command-shift-RightArrow`

```
  "shackle":
    kind: "action"
    grammarType: "individual"
    description: "selects the entire line"
    tags: ["selection"]
    aliases: ["sheqel", "shikel"]
    action: ->
      if @currentApplication() is "Sublime Text"
        @key "L", ['command']
      else
        @key "Left", ['command']
        @key "Right", ['command', 'shift']
```

## Modal Context

The second part of context is the `Mode` you are in. You can add as many modes as you want. A mode might be something like: `emacs` or `latex`, etc.

Unlike `Application` context, modal context does not change automatically. It is explicitly set using the voice command: `set mode <spoken argument>`, where `<spoken argument>` is one of your predefined modes.

Here is an example of defining some modes. The left-hand side is what you say to activate the mode, and the right and side is the actual name of the mode.

```
_.extend CommandoSettings.modes,
  emacs: "emacs"
  latex: "latex"
  'mark down': "markdown"
```

And here is an example of a command that changes its actions based on modal context. 

```
  "steffi":
    kind: "action"
    grammarType: "individual"
    description: "delete a partial word at a time"
    tags: ["deleting"]
    action: ->
      if @mode is "emacs"
        @key "Delete", ["control"]
      else
        @key "Delete", ["option"]

```

The different kinds of context can also be combined to give you very flexible control over which actions should be performed when. An example would be if I use the mac standalone Emacs application as well as emacs in the terminal. I don't want to have to repeat my command definitions for each of these scenarios. Instead I can combine the scenarios as follows:

```
  "steffi":
    kind: "action"
    grammarType: "individual"
    description: "delete a partial word at a time"
    tags: ["deleting"]
    action: ->
      current = @currentApplication()
      if current is "Sublime Text"
        @key "Delete", ["control"]
      else if current is "iTerm" and @mode is "vim"
        @key "Delete", ["option"]
      else if current is "Emacs" or (current is "iTerm" and @mode is "emacs")
        @key "Delete", ["option"]
      else
        @key "Delete", ["option"]

```

## Create Your Own

There are no limits on how you can use context. For example, you could set your IDE to always inform VoiceCode of the type of file you are editing, then make certain commands operate differently for different types of files. Or you could tell your IDE to to send the current buffer and cursor position to VoiceCode so that commands can be "content-aware". I will be exploring lots more applications of this in the future.

## Current Status

Not very many of the core commands have been converted to use the context features yet, but I will be working to start incorporating support for standard IDE's such as Sublime Text, Vim, Emacs, XCode, etc. It is a big job, so if you want to help work on supporting commands for your favorite IDE, let me know :)

### Imagine the possibilities

Once the core commands are all set up to work the same in each popular IDE, when you switch IDE's you don't have to relearn all the commands. The same voice commands can trigger the correct key-combos for that IDE, without you having to switch mental context.