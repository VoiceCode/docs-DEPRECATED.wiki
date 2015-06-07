VoiceCode takes a unique and powerful approach to handling vocabulary - helping to increase recognition accuracy, and fine-tune recognition results to your liking. Over time you will build up vocabulary and settings so that VoiceCode operates in a predictable and customizable way that matches your workflows and use-cases.

All the vocabulary and settings are stored in your VoiceCode source files, making it easy to quickly set up a new profile in Dragon Dictate or on a new computer at any time - without losing anything you have customized.

### Importing

For VoiceCode to work at its best, many vocabulary words need to be added into the speech recognition engine (Dragon Dictate). All the vocabulary files are auto-generated based on your settings and customizations, and as you change settings or command names, these files will automatically regenerate to stay in sync. For example, if you change the name of a phonetic alphabet letter, it will regenerate the phonetic alphabet vocabulary file.
To import all of the vocabulary:

- Open Dragon Dictate
- Open the menu item: `Tools > Vocabulary Editor`
- Click the gear icon in the bottom left corner, and choose “import”

![import vocab](https://github.com/VoiceCode/docs/blob/master/images/import_vocab.png)

All of the vocabulary files are located in `~/voicecode/commando/user/*.xml

Choose all the files ending in `.xml`

The import will take a bit of time, do not interrupt Dragon while it imports. It may take up to a minute or so to import all the vocab words.

### Background

When it comes to controlling your computer by voice, a very important part of the equation is "vocabulary" and making sure that you are able to type all the words you need from day to day, simply by speaking. However, this is much easier said than done. For example, take a common programming word "null" - as it turns out, this word is very hard for speech recognizers to distinguish from the word "no". Even with "training" or adding commands, a word like this often would present recognition problems, especially when nested in a quickly spoken phrase such as: "my variable equals null". There are other problem-words that crop up, such as "trello", or computer words like "src" and "attr". Another class of issues is words that need to be spelled differently from the way the speech recognizer expects to hear them spoken - for example the word "iTerm". This word would be recognized much better if the speech recognizer knows it should be pronounced as "I term" - but we still want it to output "iTerm", but then at other times we may also want to output "iterm". Another class of problems is when there are a combination of words that in your context need to appear next to each other, but since the speech recognizer is applying its statistical weights based on a standard english repertoire, it doesn't get the phrase right - an example might be if you said "right new", but it thought you said "right now" because that phrase is more common.

#### Good news! VoiceCode has a proven solution to every one of these problems!

VoiceCode has baked in support for handling all these types of scenarios in an elegant way that is always customizable and easy. The most important part is to classify any misrecognitions so you know **how** they should be fixed - and sometimes there are multiple ways of fixing them. This page should help you learn how to classify vocabulary issues, and how best to fix them.

...to be continued