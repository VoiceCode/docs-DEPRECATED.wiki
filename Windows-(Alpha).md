*NOTE* this is not yet ready for actual use

### System Setup

Install meteor
- go to https://www.meteor.com/install
- click install for windows
- run the downloaded file
- optionally create a meteor developer account (not required)

Install git
- https://git-scm.com/download/win
- download should start immediately
- click on downloaded file
- continue through setup wizard (leave all settings at their defaults, unless you know that you want something different)

Install Autoit
https://www.autoitscript.com/site/autoit/downloads/

Make sure your system is set up for general development
- Follow the instructions here: https://github.com/TooTallNate/node-gyp#installation
- Install python https://www.python.org/downloads/ (choose 2.7.*)
- If on Windows XP, also follow instructions here: https://github.com/TooTallNate/node-gyp/wiki/Visual-Studio-2010-Setup

Download VoiceCode
- choose a location on your computer and navigate there from the command prompt
- Run `git clone https://github.com/stratogee/voicecode.git`
- If prompted, enter your github username and password
- Once the code is downloaded `cd voicecode`
- run `meteor run --settings config/settings.json`
- If you get a security pop-up, you can click "keep blocking", unless you plan on controlling VoiceCode from an external computer or device