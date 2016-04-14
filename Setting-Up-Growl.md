## Catch-All Command + Growl

By default, Dragon Dictate does not have a way to send spoken text to an external program (it always tries to press keystrokes to type what you speak onto the screen). However, using an intricate hack using the program "Growl" we can now have a "catch-all" command in Dragon Dictate so that any text spoken can be sent to VoiceCode. Previously only phrases that started with a "command word" could be sent to VoiceCode. This means you no longer have to prefix individual "plaintext" words with a command. Coincidentally, this hack also makes VoiceCode finally work correctly with IntelliJ programs such as WebStorm.

#### Why?

Dragon has some great built-in formatting and capitalization features for when you are dictating free-text. However when you get good at VoiceCode, Dragon's formatting often becomes annoying because you wish you could explicitly control it (and mix in commands with dictation). It becomes particularly annoying when you are dictating into multiple different applications and switching contexts frequently. Dragon keeps a "global" context of what the last thing you said was, and tries to apply formatting based on that. But if you are in a new application or location those assumptions will be incorrect. This feature makes it so that all text you speak goes straight through VoiceCode - allowing explicit control.

#### Should I use this?

Some people will like this while others will not. By enabling this command it means everything you speak will be executed through VoiceCode - even if you are in "Dictation Mode" (the command can always be disabled though). So once this command is set up there will be essentially no difference between "command mode" and "dictation mode" - in both modes everything will be executed through VoiceCode. The advantage you get by using this command is that when programming or just in general usage - the capitalization and spacing will always be predictable and explicitly defined - as opposed to relying on Dictation Mode to try to guess where spaces and capitalization should happen. Every time you speak a phrase, it will by default have no capitalization applied, and no leading space. You would then use the VoiceCode commands to apply the formatting your desire. (I am also working on some settings to allow configuration of auto-capitalization rules and in essence "re-creating" Dragon's formatting settings but with the precise control that programmers need)

#### How to enable

- First make sure the command "vc-catch-all" has been enabled. (Find it in the [Commands page](http://localhost:5000/commands) under the "voicecode", and "recommended" tags)
- Install Growl [http://growl.info](http://growl.info)
- Check if this directory exists, and if not - create it: `~/Library/Application\ Scripts/com.Growl.GrowlHelperApp`
- Copy the file located at `~/voicecode/integrations/growl/voicecode.scpt` to the directory you just created: `~/Library/Application\ Scripts/com.Growl.GrowlHelperApp`

##### Open Growl preferences
##### Go to the "displays" section and add a new configuration as shown below:

In the drop-down list choose the item "ScriptAction"

![](https://github.com/VoiceCode/docs/blob/master/images/growl1.png)

##### Next click on the new configuration you added, then choose the "voicecode.scpt" script as its action (shown below)

![](https://github.com/VoiceCode/docs/blob/master/images/growl2.png)

It will end up looking like this:

![](https://github.com/VoiceCode/docs/blob/master/images/growl3.png)

*Note*: on some people's computers, for some reason, it doesn't change the name on the left, so it stays named "ScriptAction", if that is the case first try double-clicking the name and editing it. If that still does not work don't worry it should still work correctly, just choose "ScriptAction" instead of "voicecode.scpt" in the next step.

##### Next, go to the "applications" section, and configure that action to execute whenever Dragon Dictate sends a notification to growl. (shown below)

If there are no applications listed in this section, simply restart Dragon Dictate - then it will show up.

![](https://github.com/VoiceCode/docs/blob/master/images/growl4.png)

Once you do that, and the vc-catch-all command has been installed, any text you speak will get transferred over to VoiceCode - even if it doesn't start with a specific command word! 

Additionally, don't forget that VoiceCode commands can still be nested inside a phrase that starts with a regular "non-command" word, so you could say "hello there skoopark" to insert the text "hello there", followed by a space, then followed by pasting the clipboard content.

### Disabling

If you installed this command, and want to "disable" it - so you can use regular "Dictation Mode", simply find the command called "Text" in Dragon Dictate's commands window - and uncheck its checkbox. Alternatively, you can find the command "vc-catch-all" on the VoiceCode commands page, then uncheck it's checkbox.