VoiceCode can run in a master/slave set up. This means that you have VoiceCode running on multiple computers or on multiple virtual machines.

This is useful if you want to remote control another computer - or for the case when you want to use VoiceCode on Linux (because Dragon is not available on Linux).

## Set up

The connection between master and slave is handled via local or remote network - so you will need to have some type of home network set up so the computers can communicate. Most wi-fi routers have this automatically enabled.

### Master

In your user settings on your main computer (currently Mac only) add settings for one or more slaves. For each slave specify its name (the keyword you will say to activate it), host, and port.

```
Settings.extend "slaves",
  "laptop": ["localhost", "4444"]
```

### Slave

First install VoiceCode on the slave machine (currently Mac and some Linux support). Next in the user settings file **on the slave machine**, enable slave mode and set the port number to match what you specified on the master machine.

Now when VoiceCode is started on the slave/remote machine, it will listen on the specified port for commands coming from the master computer.

```
Settings.slaveMode = true
Settings.slaveModePort = 4444
```

## Usage

Now on the master machine, make sure to enable the command called "slaver". You will still be able to use VoiceCode normally on the master machine. To switch into slave control mode, say `"slaver <slave machine name>"` or from the example above it would be `"slaver laptop"`. After activation, any commands you say will be directed to the other computer. To disable remote control and go back to controlling the host computer, just say "slaver" with no argument after it.