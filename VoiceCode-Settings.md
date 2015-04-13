# Overview

Many VoiceCode commands operate differently based on configurable settings, also many commands operate based on predefined 'lists' or 'options'. These types of settings and options are defined in the following file:

    ~/voicecode/commando/config/default/settings.coffee

I recommend reading through this file so you know what is in it.

To add or override settings, do so in the following file:

    ~/voicecode/commando/config/user_settings.coffee

### How to work with lists of options

Many VoiceCode commands use a predefined list of options to make decisions. For example, using the `webs` command to open a website from your predefined websites list.

These lists are defined as a simple mapping (JavaScript Object) where the spoken form is represented as the 'key' or *left-hand side*, and the represented value is the 'value' or *right-hand side*.

## Websites

A list of your commonly used websites

#### Used in:

- `webs [website]` (opens a website in your default browser)
- Alfred Workflow: `vw `

#### Customizing:

```coffeescript
_.extend CommandoSettings.websites,
  example: "http://example.com"
  "another example": "https://www.anotherexample.com"
```

## Applications

A list of your commonly used applications

#### Used in:

- `fox [application_name]` (opens an application)
- Alfred Workflow: `va `

#### Customizing:

```coffeescript
_.extend CommandoSettings.applications,
  find: "Finder"
  chrome: "Google Chrome"
  tunes: "iTunes"
```
