- [Getting Started](#getting-started)
- [Text Commands](#text-commands)
- [Symbols](#symbols)
- [Launching / Opening Things](#user-content-launching--opening-things)
- [Repetition Commands](#repetition-commands)
- [Mouse Commands](#mouse-commands)

## Getting Started

## Text Commands

Text commands are for typing text. There are many of them under the 'text' tag on the commands page. Essentially, for each text command you speak the keyword followed by one or more arbitrary words. The words after the keyword are transformed by whichever transform applies to that text command and then typed onto the screen.

For example: to type the text 'hello_there_you', you would say `snake hello there you`

## Symbols

## Launching / Opening Things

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

So to press the `Return` key twice you would say `shock chew`, or three times would be `shock trace`. Or to insert four spaces would be `skoosh quarr`, or to write `#bbbccc` would be `pounder brov trace char trace`

Additionally, each of these commands can operate on their own. For example if you said "shock" it will press the `Return` key. After a pause, if you say `trace` it will press `Return` three more times. Whatever command was used most recently will be repeated by any of the repetition commands. 

### Phrase Level Repetition

Phrase level repetition means that the previous phrase spoken will be executed again. A phrase may be made up of 1 or more commands.

The command to repeat the previous spoken phrase is:

    creek

See [the video here for an example](https://youtu.be/HwlQkupjd48)

The creek command takes a positive integer as an argument, so to repeat the previous command 3 times, you could say either `creek three` OR `creek trace`, which will achieve the same result.

## Mouse Commands