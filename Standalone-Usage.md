## General Usage
```
usage: execute.py [-h] [-c CHANNEL | -m CMDS] [-i IRC] [-n POSTCHANNEL]
                  [-b PRECMD] [-e POSTCMD] [-w WAIT] [-a] [-o] [-g]

optional arguments:
  -h, --help            show this help message and exit
  -c CHANNEL, --channel CHANNEL
                        the channel number
  -m CMDS, --cmds CMDS  arbitrary string of commands
  -i IRC, --irc IRC     the IR channel(s) on which to send the command
  -n POSTCHANNEL, --postchannel POSTCHANNEL
                        the command to send after the channel number
  -b PRECMD, --precmd PRECMD
                        the string of commands (separated by pipe) to
                        send before any other commands
  -e POSTCMD, --postcmd POSTCMD
                        the string of commands (separated by pipe) to
                        send after any other commands
  -w WAIT, --wait WAIT  the amount of time (in seconds) to wait between commands
  -a, --forcepre        force pre commands to run no matter what
  -o, --forcepost       force post commands to run no matter what
  -g, --analogcheck     check the analog encoder file and try channel
                        again if not present
```

### Notes:
* If you use a pipe in any command string, you must surround the string with single quotes.
* An empty pipe in a command string is interpreted as an extra wait.
* `-c` and `-m` CANNOT be used together. You will get a command line error if you try.
* `-n` is ignored if you don't use `-c`
* By using -i in the command and properly configuring your DVR software, it is possible to control up to 4 different set top boxes with a single instance of the app.
