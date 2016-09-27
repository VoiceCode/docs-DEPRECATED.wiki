## Electron VoiceCode (βvc)
While early versions of VoiceCode were based on   [Meteor framework](https://www.meteor.com/), βvc is a complete rewrite on [electron](http://electron.atom.io/).

## Why
Meteor framework might have its advantages while building real-time websites, but for our purposes most of it is just bloat. It was great for a quick prototype(which served us well for about a year), but the overall architecture was not future proof and very limited in extensibility options.

## Architecture overview
The main idea was to separate responsibilities between the main process which should be responsible for
  - emitting a ton of events along the way
  - managing state (current application, window, url of the browser tab, etc.)
  - loading user settings and code
  - managing packages
  - generating grammars
  - listening for and executing commands
  - UI

and a package system. A package is βvc code grouped by domain/application/some kind of logic.
Package could, but is not limited to, define one or many
  - scopes
  - commands
  - actions
  - implementations
  - befores
  - afters
  - settings
  - vocabularys

some of the larger packages (atom, chrome) run lots of support code which allows for tight integration with their respective applications.

## Events
βvc is yelling about everything it is doing via events, which you can subscribe to via the global Events object.

Subscribing:
```javascript
  Events.on(
    'someEvent',
    function (some, args, orMaybe, not) {
      // your code here
    }
  )
```
Events are being called sequentially/synchronously in order of subscription. You can find events by either going through the codebase or toggling the 'lab' icon on the log page of main window.

## Scopes

## Commands

## Actions / Implementations

## Before / After


## Requirements
  - x-code commandline tools
  - node


## Installation
Unpack of the .app somewhere.
Make sure `voicecode` directory does not exist in your home folder, as this is our working directory.

## Getting Started Tips

### Installing initial packages

You will need to enable lots of packages in order to match the set of commands which come with voice code 1.  Voicecode 2 comes with very few packages by default.  Install packages that sound useful and then run the following command to enable all of the commands in these newly installed packages.

```
npm install -g repl-client
rc /tmp/repl/voicecode_production.sock
>> Commands.enableAll()
```

### Fox switcher
If you want to add commonly used applications to fox switcher, add this to your `~/voicecode/settings.coffee`:
```Settings.application = {
    applications: {
        slack: "Slack"
    }
}```
