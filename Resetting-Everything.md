Sometimes, since VoiceCode is in beta and still changing a lot, it is necessary to completely wipe out your current Dragon profile, and start from scratch with a clean profile - this only takes a few minutes.

### Steps to follow

- Stop VoiceCode from running - go to the terminal and type `ctrl-c` in the tab running VoiceCode
- Quit Dragon Dictate
- Manually delete all the files located in the directory `~/Library/Application\ Support/Dragon/Commands/`
- Launch Dragon Dictate
- Create a new profile in Dragon Dictate: `Tools > Profiles`
- Perform the initial speech training (I'm trying to figure out a way to reuse training from a previous profile)
- Open the "Tools > Vocabulary Editor", and delete all previous 'user' vocab words if there are any.
- Quit Dragon Dictate
- Start up VoiceCode. `cd ~/voicecode; ./run.sh`
- Launch Dragon Dictate
- Load the phonetic alphabet into Dragon's vocabulary editor from the file `~/voicecode/commando/user/alphabet.xml`
- Also load the other vocabulary files in `~/voicecode/commando/user/*.xml`
- [Reconfigure Dragon settings](https://github.com/VoiceCode/docs/wiki/Configuring-Dragon-Dictate)