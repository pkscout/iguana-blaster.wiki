## General Usage
```
usage: execute.py [-h] [-c CHANNEL | -m CMDS] [-i IRC] [-n POSTCHANNEL]
                  [-b PRECMD] [-e POSTCMD] [-w WAIT] [-a] [-o]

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
```

### Notes:
* If you use a pipe in any command string, you must surround the string with single quotes.
* An empty pipe in a command string is interpreted as an extra wait.
* `-c` and `-m` CANNOT be used together. You will get a command line error if you try.
* `-n` is ignored if you don't use `-c`
* By using -i in the command and properly configuring your DVR software, it is possible to control up to 4 different set top boxes with a single instance of the app.

## Using with NextPVR
While this app can likely be used with any DVR application, it was mostly built with NextPVR in mind.  If you're using something other than NextPVR, hopefully these examples will give you some ideas how to use it with your DVR.

### Changing Channels in NextPVR4
With NextPVR4 there is an analog device type called HDPVR that allows you to provide a channel change script to change the channels on the setup box.  To use this app with that, you need to put the following into the channel change area:

**Executable:** `C:\Python38\pythonw.exe`<br />
**Paramaters:** `C:\path\to\iguana-blaster\execute.py -c {channel}`

### Changing Channels in NextPVR5
As far as I know, any device that needs an external channel change is considered an Extra device by NextPVR5.  Configuring an Extra device is beyond the scope of this document.  You can find more information about setting up Extra devices in the [NextPVR5 wiki](https://github.com/sub3/NextPVR/wiki/Extras).  That said, here's a simple example of and Extras shell script on Linux that changes the channel with iguana-blaster and then opens the stream from a network based analog encoder.

```
# change the channel
python3 /config/scripts/iguana-blaster/execute.py -c $1

# open the stream
curl  http://172.16.1.4/0.ts
wait
exit $?
```
### Checking the Set Top Box with a Scheduled Recording
It's possible to have the script check a scheduled recording just like it does with LiveTV, but there is a little extra work to do.  NextPVR needs to tell iguana-blaster where the recording file is in a way the iguana-blaster will be able to use.  To do that we need to add a Parallel Processing script to NextPVR.

#### On Windows
On Windows the file you need to create is ParallelProcessing.bat, and it needs to include the following:

```
rem this tells the IR blaster software where the recording file for analog encoded channels are
rem so it can make sure they're working

rem in this example the file is only created for channels 1016 and 1100 and up

IF %2 EQU 1016 ECHO %1 > "C:\CustomApps\iguana-blaster\data\recordingpath-%2.txt"
IF %2 GEQ 1100 ECHO %1 > "C:\CustomApps\iguana-blaster\data\recordingpath-%2.txt"
```

In this example the file only gets created if NextPVR is tuning to channel 1016 or any channel 1100 or greater.  So if you're analog encoder only tunes certain channels you can make sure the file is only created.

#### On Other Platforms
For other platforms, NextPVR uses ParallelProcessing.sh, and it would need to include the following:

```
# this tells the IR blaster software where the recording file for analog encoded channels are
# so it can make sure they're working

# in this example the file is only created for channels 1016 and 1100 and up

if [ "$2" -eq "1016" ] || [ "$2" -ge "1100" ]
then
    echo $1 > /config/scripts/iguana-blaster/data/recordingpath-$2.txt
fi
```

As before, this would generate the needed file only for recordings on channel 1016 and any channel 1100 or greater.