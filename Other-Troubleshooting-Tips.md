## Check Your Auto-formatting Settings

If you have not disabled auto-formatting for the Dragon profile you are using, you're likely to get some unexpected behavior. For example, you might find that some things are being printed out twice.
To disable auto-formatting, please follow the instructions at: https://github.com/VoiceCode/docs/wiki/Configuring-Dragon-Dictate.

## Look for Errors in Your Own Code

Comment out everything in your ~/voicecode/commando/config/user_settings.coffee and ~/voicecode/commando/user/commands.coffee files, then save those files and see if your problem is fixed once VoiceCode reloads. If it is, then systematically un-comment-out sections of your code, saving and testing again each time until you find the section of your code that is causing the problem. The problem may well be a syntax error. Also, you can refer to relevant sections of the wiki, e.g. https://github.com/VoiceCode/docs/wiki/VoiceCode-Settings, https://github.com/VoiceCode/docs/wiki/Adding-Your-Own-Commands, and https://github.com/VoiceCode/docs/wiki/Overriding-Default-Commands.

## Check for Relevant Posts on Slack

If you haven't joined the Slack group for VoiceCode yet, there are some great tips, examples, and discussions happening there that you don't want to miss. Invitations have been sent to all users, but please feel free to e-mail ben@voicecode.io to have your invitation sent again.

If you are having an issue with VoiceCode, you can scan our Slack "issues" channel for relevant posts. You can also do a keyword search of all posts by typing into the search bar in the upper right-hand corner of the Slack app. You may well find that others have had the same problem as you and that a solution to the problem has been posted.