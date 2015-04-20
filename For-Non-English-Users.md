### Settings Needed For Scripting Dragon

VoiceCode does some UI scripting of Dragon Dictate, and sometimes relies on things like the names of windows or buttons in order to work properly.

By default, these settings are set as:

```coffeescript
Settings = 
  locale: "en"
    localeSettings:
      en:
        dragonApplicationName: "Dragon Dictate"
        dragonCommandsWindowName: "Commands"
        dragonSaveButtonName: "Save"
        dragonGlobalName: "Global"
```

If you have your operating system set in a different language or are using a different language version of Dragon Dictate, these are the settings you would need to change. Here is an example:

In the file: `~/voicecode/commando/config/user_settings.coffee` add:

```coffeescript
Settings.locale = "de"

Settings.extend "localeSettings",
  de:
    dragonApplicationName: "Dragon Dictate Deutsche"
    dragonCommandsWindowName: "Befehle"
    dragonSaveButtonName: "Speichern"
    dragonGlobalName: "Weltweit"
```

If you customize this for your language, please send the settings you change to ben@voicecode.io so they can be incorporated into the defaults for future users of the same language.