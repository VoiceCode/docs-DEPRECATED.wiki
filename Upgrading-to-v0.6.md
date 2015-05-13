This version brings some fairly major changes.

## Continuous versus non-continuous

The grammar now has a concept of "continuous" and "non-continuous" commands. Continuous means that the command can be chained in a phrase. "Non-Continuous" means that the command can only trigger if it is the first element in a phrase - but other continuous commands can still follow a non-continuous command.

By default, all commands are "continuous".

To designate a command as "non-continuous", simply set `continuous: false` in the command definition. As an example: 

```coffeescript
Commands.create
  "new file":
    triggerScopes: ["Atom"]
    continuous: false
    action: (input) ->
      @runAtomCommand "trigger", "tree-view:add-file"
```

#### Rationale

You want to make a command "non-continuous" when its name is something that you would like to be able to still speak in other places without accidentally triggering the command. In other words, when the command name is not a "nonsense-word" and it is an english phrase or word that you would still like to use in other places, make the command `continuous: false`

#### What to change

In your user-commands file if you had any commands which defined a "triggerPhrase", you should change them so that the actual command name is the previous triggerPhrase, then delete the triggerPhrase, and set continuous to false.

## Catch-All Command + Growl

A very exciting new command "vc-catch-all" has been introduced, and when combined with a hack using the program "Growl" we can now have a "catch-all" command in Dragon Dictate so that any text spoken can be sent to VoiceCode. Previously only phrases that started with a "command word" could be sent to VoiceCode. This means you no longer have to prefix individual words with a command such as "shin". Coincidentally, this hack also makes VoiceCode finally work correctly with IntelliJ programs such as WebStorm.

#### How to enable

- First create the new command by going to the synchronization page and checking for updates
- Install Growl [http://growl.info](http://growl.info)
- Copy the file located at `~/voicecode/integrations/growl/voicecode.scpt` to `~/Library/Application\ Scripts/com.Growl.GrowlHelperApp`

##### Open Growl preferences
##### Go to the "displays" section and add a new configuration as shown below:

In the drop-down list choose the item "ScriptAction"

![](https://github.com/VoiceCode/docs/blob/master/images/growl1.png)

##### Next click on the new configuration you added, then choose the "voicecode.scpt" script as its action (shown below)

![](https://github.com/VoiceCode/docs/blob/master/images/growl2.png)

It will end up looking like this:

![](https://github.com/VoiceCode/docs/blob/master/images/growl3.png)

##### Next, go to the "applications" section, and configure that action to execute whenever Dragon Dictate sends a notification to growl. (shown below)

![](https://github.com/VoiceCode/docs/blob/master/images/growl4.png)

Once you do that, and the vc-catch-all command has been installed, any text you speak will get transferred over to VoiceCode - even if it doesn't start with a command word!

## Number Parsing Changes

As a side effect of the growl integration, numbers need to be handled differently by the VoiceCode grammar. MAKE SURE TO **Change your formatting settings** [as found here](https://github.com/VoiceCode/docs/wiki/Configuring-Dragon-Dictate)

## New Commands

There are lots of new commands - you can look through the commands page to find commands that may be useful in your workflows.

## Issues?

As always, if you have any issues with this update, just send an email to ben@voicecode.io

p.s. There's lots of cool new features to come!