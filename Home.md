
- [Disclaimer](#disclaimer)
- [System Setup](https://github.com/VoiceCode/docs/wiki/System-Requirements-and-Setup)
- [Account Setup](https://github.com/VoiceCode/docs/wiki/Account-Setup)
- [Starting VoiceCode](https://github.com/VoiceCode/docs/wiki/Starting-VoiceCode)
  - Adding your license code
  - Starting it up
  - Optionally configuring the port
  - Check if things are working
- [Configuring Dragon Dictate](https://github.com/VoiceCode/docs/wiki/Configuring-Dragon-Dictate)
  - Autoformatting Settings
  - Import Phonetic Alphabet
- [Installing, Enabling, Disabling Commands](https://github.com/VoiceCode/docs/wiki/Installing,-Enabling,-Disabling-Commands)
  - The Commands Page
  - Modifier Commands
  - Synchronizing Dragon Dictate
- [Commands Overview](https://github.com/VoiceCode/docs/wiki/Commands-Overview)
- [Training Vocabulary](#training-vocabulary)
- [The interpreter page](https://github.com/VoiceCode/docs/wiki/The-interpreter-page)
- [Phonetic Alphabet Reference](#phonetic-alphabet-reference)
- Troubleshooting
- [Adding Your Own Commands](https://github.com/VoiceCode/docs/wiki/Adding-Your-Own-Commands)
  - Where To Put Them
  - Command API
  - Choosing A Command Name
  - Choosing A Grammar Type
  - Choosing An Activation Scope
- VoiceCode Settings
  - Overview
  - Default Browser Application
  - Websites
  - Applications
  - Abbreviations
  - Code Snippets
  - Directories
  - Passwords
  - Emails
  - Usernames
  - Substitutions / Translations
  - Contexts
  - Dragon Contexts (Activation Scopes)
  - Workflows
  - Shell Commands
  - Menu Item Aliases
  - Preset Window Positions
  - System Preferences
- Integrations
  - Alfred Workflows
- [Tips](#tips)
  - Dictation Mode vs Command Mode
  - Two vs. To, For vs. Four
  - Conflicting Vocab Words
  - Dragon Dictate commands vs. VoiceCode commands
- [Recommended Software](#recommended-software)

## Disclaimer

**This is the beta release. Lots of things may change before the final release. I am releasing it in its current state because many people have eagerly urged me to release it as soon as possible even if all the features are not finalized because they are having trouble with hand pain and want to get started as soon as possible with voice coding.

I have huge plans for the future and awesome new features that will truly make your voice the most powerful way to interact with a computer. I believe that after reading this manual and trying out VoiceCode for several weeks you will start to understand this vision as well. This beta release is the first step toward that vision of a 100% voice-based computer interaction model based on a domain-specific-grammar delimited by non-English (ie non-semantic) keywords.

## Recommended Software

- Path Finder (instead of Finder)
- Sublime Text
  - There are many additional sublime-specific commands that I use - I will be adding these to the 'Sublime Text' command module soon.
- Alfred
  - Application launcher and other utilities like a calculator
  - The command “launcher”, expects either alfred or spotlight to launch from a key combo: “option + space”
- Vimium browser extension
  - Allows you to navigate your browser all by keyboard command, which is a perfect match for VoiceCode. especially, the 2 letter phonetic alphabet of VoiceCode works perfectly for clicking links in vimium.
- iTerm2
  - There's some set up for iTerm2 that makes it work great with VoiceCode. This is just to get the standard cursor movement and deletion keys working the same in iTerm as they do everywhere else on the computer.
  - See the [iTerm2 setup instructions here](https://github.com/VoiceCode/docs/wiki/iTerm2-Setup-instructions)