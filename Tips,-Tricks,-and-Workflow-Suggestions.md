### Add Shortcuts To Your Most Commonly Used Applications

You can use the `fox` command to switch to any application easily, however for your top 5 or 10 most used applications, it is a good idea to add dedicated commands to switch to them.

Here is an example which would go in your `~/voicecode/commando/user/commands.coffee` file

```coffeescript
myApplications =
  chromie: "Google Chrome"
  subbit: "Sublime Text"
  skippy: "Skype"
  turmit: "iTerm"
  maylap: "Mail"
  faindor: "Path Finder"

_.each myApplications, (value, key) ->
  Commands.create key,
    kind: "action"
    description: "open #{value}"
    tags: ["user"]
    grammarType: "individual"
    action: ->
      @openApplication value

```

Notice that you can name these whatever you like. Just try to make them short, not conflict with other words you need to use, and easy for you to remember.

### Adding a command to show the web inspector in Chrome

```coffeescript
Commands.create "browser-inspector",
  kind: "action"
  description: "show web inspector"
  tags: ["user"]
  grammarType: "individual"
  triggerPhrase: "inspector"
  triggerScope: "Google Chrome"
  action: ->
    @rightClick()
    @string "inspect"
    @key "Return"
```

### Trigger a VoiceCode action with a keyboard shortcut

All that needs to happen to trigger a VoiceCode action is the following shell script needs to be invoked:

`echo -e "some command or phrase" | nc -U /tmp/voicecode.sock`

#### Ways to trigger this

- Create an 'Automator' action and assign it to a keyboard shortcut.
- Use BetterTouchTool, choose a keyboard shortcut or other trigger, and make the action a 'run shell script' action.
- Use Karabiner

#### Example

As an example, you may want to create a keyboard shortcut to "repeat" the last VoiceCode command phrase:

`echo -e "creek" | nc -U /tmp/voicecode.sock`