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

Unlike `Application` context, modal context does not change automatically. It is explicitly set using the voice command: `context <spoken argument>`, where `<spoken argument>` is one of your predefined contexts.

Here is an example of defining some contexts. The left-hand side is what you say to activate the context, and the right and side is the actual name of the context.

```
_.extend CommandoSettings.contexts,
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
      current = @currentApplication()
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
      else if current is "iTerm" and @context is "vim"
        @key "Delete", ["option"]
      else if current is "Emacs" or (current is "iTerm" and @context is "emacs")
        @key "Delete", ["option"]
      else
        @key "Delete", ["option"]

```

## Create Your Own