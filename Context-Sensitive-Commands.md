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

## Current Mode

## Create Your Own