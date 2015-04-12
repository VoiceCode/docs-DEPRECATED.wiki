There are two distinct viewpoints for how to handle code snippets for things like defining function blocks or programming language control structures like `if`, `else`, etc.

### Option 1

Add the full code snippet into VoiceCode so it works the same everywhere, even when you’re not in an IDE.

For example the command “roobifelse” will insert an entire ruby “if else” block.

### Option 2

Add them into VoiceCode as snippet triggers that trigger existing snippets in your IDE. So for example to define an if-else block in sublime text or textmate, you would just type the letters 'ife' and then press the tab key.

VoiceCode comes with quite a few of these "code completion" commands included and it is easy to add more.

To trigger one of these code completion commands, you just say `quinn <keyword>` where `keyword` is the snippet to insert. So if you say `quinn if else`, it will type `ife`, followed by the code completion key, which is by default set to `TAB` (can be changed).

Both of these methods have pros and cons and are useful in different scenarios
Honestly, I have not come to a final decision about which one of these options is the best for triggering predefined code snippets (maybe both). So for now, I have not included very many full code snippets in the VoiceCode core. I included a few, just to demonstrate the functionality, however it would take a lot of time to reproduce the vast libraries of code snippets that developers are already using in their IDEs. So for now, I will leave this decision up to each person to add commands for snippets that they use regularly, either as IDE completion snippets like “ife” or as full-blown snippets that insert a full block of code directly. I gladly welcome feedback regarding this issue. My advice for now would be to add to the snippet completion list to trigger the existing snippets in your IDE. It works very well for me.