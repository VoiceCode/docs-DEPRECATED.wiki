## When To Add Commands

When you find something that is difficult to perform using VoiceCode it is time to add a command. If you feel that it is a general purpose command that everyone may need, please email me: ben@voicecode.io and I will try to incorporate it into the core ASAP.

Also, remember that in many cases you can perform the command as a keyboard shortcut. Most applications allow you to assign keyboard shortcuts to most of their actions. VoiceCode already has support for every keyboard shortcut so you can just use one of these to perform the action. This has the advantage that you don’t need to add, configure, and memorize a new command. For example: to perform the keyboard shortcut: `command+option+shift+A`, you would say: 'flockarch'. see the [modifiers section](https://github.com/VoiceCode/docs/wiki/Installing,-Enabling,-Disabling-Commands#modifier-commands) for more details.


## Where To Put Them

To start off with, you can add your own commands to the following file:

    ~/voicecode/commando/user/commands.coffee

Once you add a lot of commands, you may want to separate them into multiple files. To do that, just create new files under that same directory, and name them whatever you like. They can be CoffeeScript (.coffee), or JavaScript (.js) files.

Eventually, creation / editing of your own commands will be performed in some sort of interface, rather than in the source code.

## Adding Commands

Commands are added using the method:

```coffeescript
# name: String
# options: Object
Commands.create(name, options)
```

Or if you have many commands to add at once they can be added like:

```coffeescript
# object is an object/dictionary/hash with command names as keys and command options as values
Commands.create(object)
```

Or if you want to factor out common attributes from a whole group of commands to eliminate redundancy you can do:

```coffeescript
Commands.createWithDefaults(defaultOptionObject, commands)
```

## The components of a command

Let us take a look at a simple example command, namely the "junk" command.

CoffeeScript
```coffeescript
Commands.create "junk",
  grammarType: "individual"
  description: "press the delete key"
  aliases: ["junks", "junked"]
  tags: ["deleting"]
  action: (input) ->
    @key "Delete"
```

JavaScript
```javascript
Commands.create("junk", {
  grammarType: "individual",
  description: "press the delete key",
  aliases: ["junks", "junked"],
  tags: ["deleting"],
  action: function(input) {
    this.key("Delete");
  }
});
```

You can see the different aspects of this command by just looking at it. The following section goes into detail.

## Command API

### Name

The command name is the most important aspect of a command. By default, the command name is what must be spoken to trigger the command's action.

In the above example, the command name is "junk".

### Grammar Type

The "grammarType" parameter tells the parser how this command should fit in a phrase, and what types of arguments it should receive.

The available grammar types are:

- numberCapture
  - will capture any number spoken immediately after the command name and provide it to the command as an argument.
- numberRange
  - captures two numbers separated by the word "dot" or "point". So to get the range 10-12 you would say "ten dot twelve"
- textCapture
  - will capture any free-text spoken after the command up until another command keyword is spoken or the phrase ends, and provide it to the command as an argument (a JavaScript array of strings)
- individual
  - does not capture any arguments, it just operates on its own.
- oneArgument
  - Will capture the next word, number, or symbol and provide it as an argument to the command as a string or number
- singleSearch
  - Will capture the next word, number, symbol, or symbol combination (like `shrocket`, which means `=>`)
- custom
  - define a custom grammar pattern for this command to accept as arguments. Especially useful for capturing items from lists or when there are multiple optional segments.

#### Default Value: "individual"

Since "individual" is the most common grammar type, it does not need to be defined and the whole grammarType parameter can be omitted.

### Continuous

The parameter `continuous` determines whether the command can be chained in a phrase. All commands are continuous by default. To make a command non-continuous, set `continuous: false` in the command definition. You usually want to do this if the command name is regular "prose", such as a command named: "send message". You would not want to accidentally trigger this command when you are trying to type the text "press this button to send message" - so you set `continuous` to `false`

### Description

The description is just for reference, it shows up on the commands page to make it easier to see what each command does

### Aliases

The "aliases" parameter is an array of strings that represent alternate spellings or spoken forms of the command. This is useful for cases when Dragon is interpreting a word multiple different ways such as: "ricky" and "rickie"

### Tags

The 'tags' parameter is an array of strings that categorize the command so it can be grouped with similar commands in the interface.

### Action

The 'action' parameter defines the function that will be executed when the command is triggered.

This action is simply a regular javascript function and can therefore do pretty much anything you want.

The available API is made available on the "this" object from within the function (in CoffeeScript @ represents 'this')

```coffeescript
@key('KeyName', 'modifiers')

@string('text to type')

@keyDown('KeyName', 'modifiers')

@keyUp('KeyName', 'modifiers')

@click()

@doubleClick()

@tripleClick()

@rightClick()

@shiftClick()

@commandClick()

@optionClick()

@mouseDown()

@mouseUp()

@positionMouse(x, y, screenIndex) # move the mouse to x y coordinates. If using multiple monitors, add screenIndex

@scrollUp(distance)

@scrollDown(distance)

@scrollLeft(distance)

@scrollRight(distance)

@do("commandName", simulatedInput) # runs another command as if it was spoken

@applescript('some applescript to execute')

@openMenuBarItem('item name')

@openMenuBarPath(['file', 'share', 'messages']) # for clicking items nested in menus / submenus

@openApplication('App Name')

@openBrowser()

@openURL('http://example.com')

@delay(ms) # use a delay if you need to wait for something to happen

@currentApplication() # returns the current foreground application

@revealFinderDirectory("~/Documents")

@setVolume(1-100)

@clickServiceItem('item name')

@getClipboard() # returns the current text stored in the clipboard

@setClipboard("someString") # push a certain value onto the system clipboard

@getScreenInfo() # returns screen dimensions and relevant info

@exec("pwd") # run a shell script synchronously (you can use the return value)

@runAtomCommand("commandName", options) # communicates directly to Atom to perform an action

@transformSelectedText("predefinedTransformFunction") # transforms the currently selected text in most applications

@isTextSelected() # determines whether text is currently selected in the frontmost application

@getSelectedText() # returns the currently selected text in the frontmost application

@canDetermineSelections() # determines if the current application allows us to know if text is selected or not

@waitForClipboard() # waits a certain amount of time after a copy operation to make sure the copied text is now in the clipboard

@notify("a message") # does a system notification with a message

@sublime() # returns an object used to interact with Sublime Text (It has it's own API)
```

### Key Names

For the methods `@key()` `@keyDown()` and `@keyUp()`, they each take an argument of a 'key name', followed by an optional list of modifier keys.

#### Available key names

```
A
S
D
F
H
G
Z
X
C
V
B
Q
W
E
R
Y
T
O
U
I
P
L
J
K
N
M
Grave
KeypadDecimal
KeypadMultiply
KeypadPlus
KeypadClear
KeypadDivide
KeypadEnter
KeypadMinus
KeypadEquals
Keypad0
Keypad1
Keypad2
Keypad3
Keypad4
Keypad5
Keypad6
Keypad7
Keypad8
Keypad9
Return
\n
Tab
\t
Space
' ' (blank space)
Delete
Escape
Command
Shift
CapsLock
Option
Control
RightShift
RightOption
RightControl
Function
F17
VolumeUp
VolumeDown
Mute
F18
F19
F20
F5
F6
F7
F3
F8
F9
F11
F13
F16
F14
F10
F12
F15
Help
Home
PageUp
ForwardDelete
F4
End
F2
PageDown
F1
Left
Right
Down
Up
Backspace
Enter
1
2
3
4
5
6
=
9
7
-
8
0
]
[
'
;
\
,
/
.
`
<
>
{
}
)
(
!
|
:
&
%
?
*
~
@
$
^
+
#
_
#
"
```

#### Available modifier keys

```
command
shift
option
control
```

**Example**

    @Key "S", 'command option'

## Choosing A Command Name

The hardest part about adding a command is usually giving it a name. Some considerations that need to be made are:

- Is this command going to be used frequently enough that it is worth giving it a one syllable name? Or should one syllable names be kept open for future common commands.
- Will it be used regularly enough to give it a 2 syllable name?
- Should the command name include a mnemonic reference to its results? Or be completely unrelated?
- Will this command be used frequently in combination with other commands?
  - If so, try verbally saying this command in combination with a bunch of other commands and see how it flows out of your mouth.
- Make sure the command name does not conflict with any English words that you will need to use.

## Choosing A Grammar Type
## Choosing An Activation Scope

## Where To Look For Examples / Inspiration

All the built-in commands are defined in the files under the directory:

    ~/voicecode/commando/lib/execution/map