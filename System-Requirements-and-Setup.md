## System Requirements

VoiceCode is currently only tested on Mac OSX 10.9+ and 10.10+. If you are running an earlier version of OSX there may be a few edge-case incompatibilities, but most everything should work.

### Dragon Dictate Setup

Currently Dragon Dictate is the best way to get speech into the VoiceCode system. Install and set up Dragon Dictate, and make sure regular dictation is working correctly.

The latest Dragon for Mac release `5.0.3` is **not** compatible with VoiceCode. The last supported version is Dragon `5.0.2`. If you need version `5.0.2`, drop a note in Slack and we can provide the app file. This incompatibility is only temporary, until the next release of VoiceCode comes out, which eliminates a dependency that resulted in the incompatibility.

**NOTE** VoiceCode works best when Dragon is set to "dictation mode" and the ["catch-all"](https://github.com/VoiceCode/docs/wiki/Setting-Up-Growl) command is enabled, so that all spoken text is sent through VoiceCode. However, for existing users of Dragon dictation, this means you will not have access to regular dictation mode anymore and you may have to re-learn many things that have already become "habit" - but the re-learning is definitely worth it!

### Install Meteor JS

https://www.meteor.com/install

### Add an entry to to /etc/hosts

    127.0.0.1 commando

### Set up the files

Unzip the file you received and place it in your home directory. Make sure it is located at:

    ~/voicecode

### Enable Assistive Access

VoiceCode needs to run scripts on your behalf and must be given permission. Since VoiceCode is started from the command line, the application that needs privileges is whichever terminal application you use to start VoiceCode - most likely "Terminal", or "iTerm".

- Open System Preferences
- Click on `Security & Privacy`
- Click on the `Privacy` tab
- Click on the `Accessibility` item
- Click the `plus` button
- Choose your chosen terminal application (iTerm, or Terminal)

### Make sure developer tools are installed

See here for an explanation
http://railsapps.github.io/xcode-command-line-tools.html

The easiest way to see if they are already installed is to run the command `gcc` in a terminal window and see if it prompts you to install developer tools. Alternatively, the command `xcode-select --install` will install it directly.