Sometimes, Dragon gets into an inconsistent state and will not start up correctly. Deleting the command files almost always solves this issue.

### Steps to follow

- Stop VoiceCode from running - go to the terminal and type `ctrl-c` in the tab running VoiceCode
- Quit Dragon Dictate
- Manually delete all the files located in the directory `~/Library/Application\ Support/Dragon/Commands/`
- Launch Dragon Dictate
- Quit Dragon Dictate
- Start up VoiceCode. `cd ~/voicecode; ./run.sh`
- Launch Dragon Dictate