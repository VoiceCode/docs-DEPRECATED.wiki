Upgrading from pre-0.5 to v0.5 will take some time so make sure not to try to perform the update in the middle of your workday when you need to be using VoiceCode. Set aside a few hours to perform the upgrade and familiarize yourself with the changes

### Key Differences

- Repeatable commands are handled via repetition keywords rather than number arguments.
- All keystrokes, mouse events, and most other commands interface directly with the OS instead of relying on applescript
- Brand-new command API
  - Is now a 'functional' rather than an 'imperative' api - has much more flexibility, and is less verbose.
- Dragon connects to VoiceCode via a socket rather than http
- All commands are processed and executed directly in VoiceCode, and never cached in Dragon
 - Means any changes you make in VoiceCode will take effect immediately
- Commands are no longer installed from a file
  - VoiceCode communicates with Dragon to determine which commands need creating, updating, deleting
  - Creating, updating, deleting large numbers of commands can take quite a while so do it when your computer is free to sit uninterrupted
- No more dependency on BetterTouchTool for any commands
- More and better mouse commands
- More and better scrolling commands
- Modifier keys and all keystrokes should now work correctly in a virtual machine, i.e. Parallels
- More and better window positioning commands (and easily add your own)
- Commands execute way faster (AppleScript was way too slow)
- All commands are disabled by default, and you enable them as you need / discover them
- Interface improvements
  - New font
  - Many things are simplified
  - On the commands page, shows the tags for each command - click on a tag to see related commands
  - Better display of things like "modifier keys", "arrow keys", etc.
  - Grid / Matrix view for modifier commands
- Many new commands