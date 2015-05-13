## Catch-All Command + Growl

A very exciting new command "vc-catch-all" has been introduced, and when combined with a hack using the program "Growl" we can now have a "catch-all" command in Dragon Dictate so that any text spoken can be sent to VoiceCode. Previously only phrases that started with a "command word" could be sent to VoiceCode. This means you no longer have to prefix individual words with a command such as "shin". Coincidentally, this hack also makes VoiceCode finally work correctly with IntelliJ programs such as WebStorm.

#### How to enable

- First make sure the command "vc-catch-all" has been created (it is under the "recommended", and "required" tags on the commands page)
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

Once you do that, and the vc-catch-all command has been installed, any text you speak will get transferred over to VoiceCode - even if it doesn't start with a specific command word! 

Additionally, don't forget that VoiceCode commands can still be nested inside a phrase that starts with a regular "non-command" word, so you could say "hello there skoopark" to insert the text "hello there", followed by a space, then followed by pasting the clipboard content.