## Installing The Default Commands

### The Commands Page

VoiceCode comes as a blank slate. It has a ton of built-in commands, however they are all disabled by default. Every user has different workflows, needs, and preferences for which commands they want. Also, by starting from a blank slate you will be aware of every command that you 'enable', and you will not accidentally trigger commands that you are unaware of or otherwise do not need.

Navigate in your browser to: [http://commando:5000/commands](http://commando:5000/commands)

You should see a page that looks similar to:

![commands page](https://github.com/VoiceCode/docs/blob/master/images/commands_page.png)

Notice the commands are sorted on two levels: `enabled / disabled / all` and by tag or category.

You can click on any of the 'enabled', 'disabled', 'all', or individual tags to filter the commands that are shown in the interface.

Next, notice the checkbox to the right of each command name. To enable a command, simply click its checkbox. Alternatively, click the header 'toggle all' to toggle all the shown checkboxes at once.

At any time, you can come here to find new commands and enable them. Or if there is a command you no longer use, you can disable it.

### Recommended Commands

An initial set of commands have been grouped with the tag "recommended". If you want a quick start, simply click on that tag then click 'toggle all' to get a good "out-of-the-box" command set enabled. This default set contains most of the important basic commands, however you will still want to look through the rest of the commands and enable other commands as you need them.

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

[http://commando:5000/updates](http://commando:5000/updates)

This page is mostly self-explanatory. First make sure Dragon is already running, then click the blue button: "Run Command Check".

VoiceCode will then do some fancy behind the scenes AppleScript magic to see what changes need to be made to keep Dragon in sync with VoiceCode.

After it shows the results of the initial check, click on the buttons presented to perform the synchronization.

It may take quite a while to perform the initial synchronization (especially if you are upgrading from an earlier version of VoiceCode). Make sure you set aside time where your computer will not be needed or bothered while it is working. It is using UI automation so it cannot be done in the background.

TIP: After adding or removing a large number of commands, sometimes the Dragon profile starts behaving strangely or recognition accuracy plummets. If this happens, make a new Dragon profile after the command synchronization, and reperform Dragon's voice training. This will fix the issue.

### Scopes

Dragon Dictate supports "application scopes" for commands, and the default scope is "Global". For other scopes such as "iTerm", "Google Chrome", etc. - They need to be manually created on Dragon's Commands page. 

To create a "scope", launch Dragon Dictate, open the "commands" window, and look at the list on the left hand side of the window. Press the "+" sign under the list of application contexts, then choose an application such as "iTerm", "Google Chrome", or whichever application you are trying to enable commands for.

Additionally, VoiceCode needs to get feedback from Dragon Dictate about which commands have been created in each application scope. Unfortunately, Dragon only sends info about a scope if there is at least one command created in that scope. So when creating a new application context (scope), also create a single command by clicking the "+" button. Then, after VoiceCode creates its commands, you can delete the the dummy command you just created.

If you are adding application-specific commands or wanting to use certain built-in application-specific commands, make sure the corresponding "scope" is already created in Dragon Dictate. Furthermore, sometimes Dragon fails to communicate necessary info about "scopes" which contain no commands yet. If the automatic synchronization is not working for a certain scope and that scope is empty (contains no commands), simply add any command to that scope using Dragon's interface - and then retry the auto-synchronization.