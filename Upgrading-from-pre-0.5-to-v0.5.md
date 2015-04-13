Upgrading from pre-0.5 to v0.5 will take some time so make sure not to try to perform the update in the middle of your workday when you need to be using VoiceCode. Set aside a few hours to perform the upgrade and familiarize yourself with the changes

### Key Differences

- Repeatable commands are handled via repetition keywords rather than number arguments.
- All keystrokes, mouse events, and most other commands interface directly with the OS instead of relying on applescript
- Brand-new command API
- Dragon connects to VoiceCode via a socket rather than http
- All commands are processed and executed directly in VoiceCode, and never cached in Dragon
 - Means any changes you make in VoiceCode will take effect immediately

