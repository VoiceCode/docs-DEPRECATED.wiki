This version brings some fairly major changes.

### Continuous versus non-continuous

The grammar now has a concept of "continuous" and "non-continuous" commands. Continuous means that the command can be chained in a phrase. "Non-Continuous" means that the command can only trigger if it is the first element in a phrase - but other continuous commands can still follow a non-continuous command.

By default, all commands are "continuous".

To designate a command as "non-continuous", simply set `continuous: false` in the command definition. As an example: 

```coffeescript
Commands.create
  "new file":
    triggerScopes: ["Atom"]
    continuous: false
    action: (input) ->
      @runAtomCommand "trigger", "tree-view:add-file"
```

#### Rationale

You want to make a command "non-continuous" when its name is something that you would like to be able to still speak in other places without accidentally triggering the command. In other words, when the command name is not a "nonsense-word" and it is an english phrase or word that you would still like to use in other places, make the command `continuous: false`