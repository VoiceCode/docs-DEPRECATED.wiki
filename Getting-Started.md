
- [Disclaimer](#disclaimer)
- [System Requirements](#system-requirements)
- [Account Setup](#account-setup)
- [First Steps](#first-steps)
  -  Dragon Dictate Setup
  -  Install Meteor JS
  -  Add an entry to to /etc/hosts
  -  Set up the files
-  [Starting VoiceCode](#starting-voicecode)
  - Adding your license code
  - Starting it up
  - Optionally configuring the port
  - Check if things are working
- [Configuring Dragon Dictate](#configuring-dragon-dictate)
  - Autoformatting Settings
  - Import Phonetic Alphabet
- [Installing The Default Commands](#installing-the-default-commands)
  - The Commands Page
  - Modifier Commands
- [Synchronizing Dragon Dictate](#synchronizing-dragon-dictate)
- [Repetition Commands](#repetition-commands)
- [Text Commands](#text-commands)
- [Training Vocabulary](#training-vocabulary)
- [The interpreter page](#the-interpreter-page)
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
  - Command Grammar Types
- [Recommended Software](#recommended-software)

## Disclaimer

**This is the beta release. Lots of things may change before the final release. I am releasing it in its current state because many people have eagerly urged me to release it as soon as possible even if all the features are not finalized because they are having trouble with hand pain and want to get started as soon as possible with voice coding.

I have huge plans for the future and awesome new features that will truly make your voice the most powerful way to interact with a computer. I believe that after reading this manual and trying out VoiceCode for several weeks you will start to understand this vision as well. This beta release is the first step toward that vision of a 100% voice-based computer interaction model based on a domain-specific-grammar delimited by non-English (ie non-semantic) keywords.

## System Requirements

VoiceCode is currently only tested on Mac OSX 10.9+ and 10.10+. If you are running an earlier version of OSX there may be a few edge-case incompatibilities, but most everything should work.

## Account Setup

Please send your github username to: ben@voicecode.io so I can give you access to pull updates from the git repo.

I will send you your license code within 24 hours of purchase. You can continue with much of this guide even before you receive your licence code.

## First Steps

### Dragon Dictate Setup

Currently Dragon Dictate is the best way to get speech into the VoiceCode system. Install and set up Dragon Dictate, and make sure regular dictation is working correctly.

### Install Meteor JS

https://www.meteor.com/install

### Add an entry to to /etc/hosts

    127.0.0.1 commando

### Set up the files

Unzip the file you received and place it in your home directory. Make sure it is located at:

    ~/voicecode

## Starting VoiceCode

Now that you have the background stuff out of the way, let’s start up VoiceCode!

Open a terminal and navigate to the VoiceCode directory, then run the start up command:

```
cd ~/voicecode
./run.sh
```

**You should see a system alert that says: `please check your VoiceCode license key`**

To fix this, open the following file or create it if it does not exist:

    ~/voicecode/commando/config/settings.json

And paste in your VoiceCode license number where it currently says “xxx”.
Paste in your registered email address where it says “youremail@example.com”
If you have not received your VoiceCode license number, you will receive it within 24 hours of your purchase. (right now license key generation is not automated, so I have to manually send it to you. This will be automated in the future)

![license](https://github.com/VoiceCode/docs/blob/master/images/license.png)

If you are creating this file, make sure to also add all the settings as follows:

```
{
  "license": "XXXXXXXXXXXXXX",
  "email": "youremail@example.com",
  "public": {
  	"port": 5000
  }
}
```

Then, save the file and voicecode should automatically start correctly this time.

Currently, voicecode requires you to be connected to the Internet when it starts up so that it can check the license key. Off-line support will be added soon.

If you are offline when you start up VoiceCode, you will get the same error as if you had an invalid license key. Once you connect to the Internet, navigate to the terminal where you ran the VoiceCode start up command from, and press “ctrl c”, then run the startup command again and it should work. you should get a system notification saying “voicecode is running!”

## Configuring Dragon Dictate

### Autoformatting Settings

Open the auto formatting Settings in dragon

    Tools > Auto Formatting

![Autoformatting Menu](https://github.com/VoiceCode/docs/blob/master/images/autoformatting.png)

Set all the settings as follows:

![Autoformatting Settings](https://github.com/VoiceCode/docs/blob/master/images/formatting_rules.png)

### Import Phonetic Alphabet

The phonetic alphabet enables you to spell things easily without entering into dragon’s `spelling mode`. It includes every individual letter and 2-letter combination of the letters [a-z]. It will take a while to learn the phonetic alphabet but is well worth it. For example if you are trying to dictate a file name like: `file.rb` you don’t want to say `file dot are bee` or Dragon will think you said: `file.Arby` or `file.our bee`, etc. With the phonetic alphabet you would say: `file dot rosh brov` instead.

- Open the menu item: `Tools > Vocabulary Editor`
- Click the gear icon in the bottom left corner, and choose “import”

![import vocab](https://github.com/VoiceCode/docs/blob/master/images/import_vocab.png)

Choose the following two files from the vocab directory:

```
phonemes_doubles.xml
phonemes_singles.xml
```

![phoneme import](https://github.com/VoiceCode/docs/blob/master/images/phoneme_import.png)

The import will take a bit of time, do not interrupt Dragon while it imports. It may take up to a minute or so to import all the vocab words.

## Installing The Default Commands

### The Commands Page

VoiceCode comes as a blank slate. It has a ton of built-in commands, however they are all disabled by default. Every user has different workflows, needs, and preferences for which commands they want. Also, by starting from a blank slate you will be aware of every command that you 'enable', and you will not accidentally trigger commands that you are unaware of or otherwise do not need.

Navigate in your browser to: http://commando:5000/commands

You should see a page that looks similar to:

![commands page](https://github.com/VoiceCode/docs/blob/master/images/commands_page.png)

Notice the commands are sorted on two levels: `enabled / disabled / all` and by tag or category.

You can click on any of the 'enabled', 'disabled', 'all', or individual tags to filter the commands that are shown in the interface.

Next, notice the checkbox to the right of each command name. To enable a command, simply click its checkbox. Alternatively, click the header 'toggle all' to toggle all the shown checkboxes at once.

At any time, you can come here to find new commands and enable them. Or if there is a command you no longer use, you can disable it.

### Modifier Commands

From the commands page, if you click on the tag "modifiers", you will see the page is different from most of the other command pages.

This section shows a grid of optional modifier commands you can enable. By "modifier", we are referring to the keys: 'command', 'option', 'control', and 'shift', and the most common combinations of these along with all the other keys on the keyboard.

![modifiers](https://github.com/VoiceCode/docs/blob/master/images/modifiers.png)

You definitely will not need to enable all of these, however when you come across a keyboard shortcut in an application and you do not want to create a command specifically to perform that action, that would be a perfect time to enable the corresponding modifier combo from this page (and then keep it enabled for future use).

A good example would be in Sublime Text, the key combo to perform the action 'Save All', is 'command option S'. Now, it would be easy using VoiceCode's features, to create a specific command to perform that action - you could even just name the command 'save all'. However, you want to be careful not to just start adding commands for every possible action you need to perform, otherwise you will wind up with thousands of commands, and the list will continue to grow. These modifier commands bridge the gap for the cases where you do not want to create a specific or 'semantic' command name for an action, but you still want to perform the action by voice.

## Synchronizing Dragon Dictate

Once you enable or disable commands in the VoiceCode interface, those changes need to be synchronized over to Dragon Dictate.

Without performing the synchronization, VoiceCode will react properly to the changes, however Dragon will not know about them, and may not send the commands over to VoiceCode for processing.

To perform the synchronization go to the synchronization page 

    http://commando:5000/updates

This page is mostly self-explanatory. First make sure Dragon is already running, then click the blue button: "Run Command Check".

VoiceCode will then do some fancy behind the scenes AppleScript magic to see what changes need to be made to keep Dragon in sync with VoiceCode.

After it shows the results of the initial check, click on the buttons presented to perform the synchronization.

It may take quite a while to perform the initial synchronization (especially if you are upgrading from an earlier version of VoiceCode). Make sure you set aside time where your computer will not be needed or bothered while it is working. It is using UI automation so it cannot be done in the background.

TIP: After adding or removing a large number of commands, sometimes the Dragon profile starts behaving strangely or recognition accuracy plummets. If this happens, make a new Dragon profile after the command synchronization, and reperform Dragon's voice training. This will fix the issue.

## Repetition Commands

### Individual Repetition

VoiceCode takes a unique and powerful approach to 'repetition'. In fact ANY VoiceCode command can be spoken in such a way that it is executed repeatedly instead of just once.

In previous versions of VoiceCode certain commands were designated as 'repeatable', and you could follow the command name with a spoken number. For example the command 'shock ten' would press the `return` key 10 times.

While this approach was easy to learn, it created many ambiguities and issues in the language. For example what if you actually want to press the `return` key once then insert the number '10'? You would have to pause in the phrase to achieve this. Additionally, you had to mentally keep track of which commands were repeatable and which were not - for example, the letter "b", pronounced "brov", was not designated as 'repeatable', but what if you wanted to type: '#bbbbaa' in a CSS file?

The solution to these issues is to introduce dedicated 'repetition' words into the language. Repetition is mostly used for small numbers of repeats, therefore only the numbers 1-5 have their own dedicated repetition words.

These are:

```
1: wink
2: chew
3: trace
4: quarr
5: fypes
```

To repeat something more than five times you use the special word: `repple [X]` where [X] is any positive integer. So, `shock repple fifty` would press `Return` fifty times.

So to press the `Return` key twice you would say `shock chew`, or three times would be `shock trace`. Or to insert four spaces would be `skoosh quarr`, or to write `#bbbbcc` would be `pounder brov quarr char chew`

Additionally, each of these commands can operate on their own. For example if you said "shock" it will press the `Return` key. After a pause, if you say `trace` it will press `Return` three more times. Whatever command was used most recently will be repeated by any of the repetition commands. 

### Phrase Level Repetition

Phrase level repetition means that the previous phrase spoken will be executed again. A phrase may be made up of 1 or more commands.

The command to repeat the previous spoken phrase is:

    creek

See [the video here for an example](https://youtu.be/HwlQkupjd48)

The creek command takes a positive integer as an argument, so to repeat the previous command 3 times, you could say either `creek three` OR `creek trace`, which will achieve the same result.

## Text Commands

Text commands are for typing text. There are many of them under the 'text' tag on the commands page. Essentially, for each text command you speak the keyword followed by one or more arbitrary words. The words after the keyword are transformed by whichever transform applies to that text command and then typed onto the screen.

For example: to type the text 'hello_there_you', you would say `snake hello there you`

## Training Vocabulary

A very important aspect of making VoiceCode work well, is making sure that Dragon Dictate recognizes all the keywords correctly.

After adding or removing commands, you should usually go to the vocab page and follow the directions to keep Dragon in prime shape.

## The interpreter page

http://commando:5000/interpreter

On this page, you can type in a phrase and see what VoiceCode would have done if you had spoken that phrase.

Try pasting or typing the following into the text area:

    snake hey there clamor prex yellsnik new friend

Then press “interpret”. You will then see the command interpretation and generated actions. If you are ever having trouble with a command and want to see what it is supposed to do, come here and type it in to double check.

If you examine the generated output, you can see the interpretation of the previous command would be typed as:

	hey_there!(NEW_FRIEND)

As you can see, the command keywords are chained and nested together to get a complex nested result from a simple linear sentence.

To achieve this same output using Dragon Dictate only, you would have to say:

````
no space no cap hey underscore there exclamation point no space
open paren all caps new underscore all caps friend close paren
````

Ouch!!! This is precisely why VoiceCode was created!

## Phonetic Alphabet Reference

### ROOTS:

```
a: arch
b: brov
c: char
d: dell
e: etch
f: fomp
g: goof
h: hark
i: ice
j: jinks
k: koop
l: lug
m: mowsh
n: nerb
o: ork
p: pooch
q: quash
r: rosh
s: souk
t: teek
u: unks
v: verge
w: womp
x: trex
y: yang
z: zooch
```
To insert a single letter you just speak the root, so to get the letter “m” you would just say “mowsh”, or “t” would be “teek”

However, when mixed in with lots of other words it helps to increase transcription accuracy to add a suffix to each single letter to help it be more easily recognized.

To make a single letter within the context of other words you add the suffix: “ling” to the root. So to get the letter “m” you would say “mowshling”, or “t” would be “teekling”. 

To get two letters in a row you do not need the “ling”. So to get “tx”, you would say “teektrex”. Each of these root prefixes was painstakingly chosen to get reliable and conflict free results that are never ambiguous or mistaken for English words. For these root prefixes, reliability was emphasized over speed and ease of speaking.

To get 3 letters in a row you use a single letter followed by a 2 letter combo so to spell: “gif”, you would say “goof icefomp”. Don’t worry, after a little use these become very easy to memorize and spell with.

Check out a video demo of spelling with the phonetic alphabet here: https://youtu.be/Uv4fCSV9H7g

## Tips

### Dictation Mode vs Command Mode

Dragon Dictate has two different modes that you can use. “Dictation Mode” means that dragon will try to type whatever you say onto the screen, and if your phrase starts with a keyword that dragon recognizes as a “command”, dragon will try to execute the command.  “Command Mode” means that Dragon will only execute commands and not dictation. When using VoiceCode, I recommend keeping Dragon in command mode, because it decreases command-recognition latency by as much as 40%. However, if you are going to be dictating a lot of regular text you may want to use Dragon Dictate directly in dictation mode. I personally only use command mode because I have gotten very good at using the VoiceCode commands for regular prose like writing an email (or this guide).

### Two vs. To, For vs. Four

The English words “two” and “to”, and “four”, and “for” are very ambiguous.

A Command with a grammar type of “numberCapture” will interpret the words “to” and “for” as the numbers “2” and “4”. however, a textCapture command will interpret the words “to” and “for” as the words “to” and “for”. If you want a textCapture command to receive the numbers “2” or “4”, use the words “twah” and “quads” instead.

For example:

	spoken: “snake my variable to”
	result: “my_variable_to”

	spoken: “snake my variable twah”
	result: “my_variable_2”

	spoken: “snake my variable for”
	result: “my_variable_for”

	spoken: “snake my variable quads”
	result: “my_variable_4”

### Conflicting Vocab Words

Sometimes Dragon will spell one of the keywords wrong, which will make VoiceCode operate incorrectly. For example the keyword “Ricky”, Dragon may occasionally spell as “Rickie”. When you encounter these scenarios, there are two options:

- Just open Dragon’s vocabulary editor and delete the conflicting word from the vocabulary.
- Add an “alias” to the command so that it will be triggered by multiple spellings of the command name. For example, in your settings file just add something like:

    Commands.Utility.addAliases "ricky", ["rickie", "rikeeeeee"]

### Dragon Dictate commands vs. VoiceCode commands

Dragon Dictate supports static commands, but it cannot chain or nest commands to achieve the complex results needed for programmers to gain efficiency. Dragon Dictate needs to know when spoken text should be handled normally and when it should be passed over to the VoiceCode server. Therefore, for every keyword that VoiceCode needs to recognize, a base-command needs to be added to Dragon Dictate. These base-commands essentially capture whatever text follows them and send the whole phrase over to the VoiceCode server for processing

### Command Grammar Types

Notice that some types of commands have different grammar characteristics. The main grammar types of the commands are:

- numberCapture
  - will capture any number spoken immediately after the command name and provide it to the command as an argument.
- textCapture
  - will capture any free-text spoken after the command up until another command keyword is spoken or the phrase ends, and provide it to the command as an argument (a JavaScript array of strings)
- individual
  - does not capture any arguments, it just operates on its own.
- oneArgument
  - Will capture the next word, number, or symbol and provide it as an argument to the command as a string or number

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