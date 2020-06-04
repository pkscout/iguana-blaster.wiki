For most circumstances you will be able to run the standalone app without any additional configuration.  If you do need to override any of the default settings, create a file called `settings.py` in the iguana-blaster `data` folder (if the folder doesn't exist, you should create it).  All settings are in `setting_name = value` (for numbers) or `setting_name = 'value'` (for strings) format unless otherwise noted.  Many of these settings can be overridden at the command line.  More information is available about that in the usage section.

**dvr_type** (default: 'nextpvr')<br />
Every DVR will create the LiveTV and recording files differently, so iguana-blaster can be configured to work with a number of different DVRs when checking to see if the analog recording is working right.  At least in theory.  Currently the only supported DVR is NextPVR, so changing this setting will cause iguana-blaster put a note in the log and quit without doing anything.  In the future when other DVRs are added you'll be able to select your DVR type with this setting.

**dvr_host** (default: '127.0.0.1') **NEW FOR 3.x** <br />
The IP of your DVR.

**dvr_port** (default: 8866) **NEW FOR 3.x** <br />
The port on which your DVR communiates.

**dvr_user** (default: '') **NEW FOR 3.x** <br />
The user name if your DVR requires authentication (for NextPVR this is not needed).

**dvr_auth** (default: '0000') **NEW FOR 3.x** <br />
The password (or in NextPVR the PIN) if your DVR requires authentication.

**path_to_IGC** (default: '')<br />
By default the server assumes the igclient has been installed in the normal location for your platform.  You only need to have this setting if you installed it in a non-standard location.  
**Note:** The path needs to be noted in POSIX format (i.e. `/this/is/the/path`) and start at the root directory for the file system.  For Windows include the drive letter as the first directory (i.e. `/C:/this/is/the/path`).

**digit_map** (default is a Python dict)<br />
This maps the digits 0 - 9 to a filename.  By default the file is KEY_<NUMBER> (i.e. KEY_1), but if you need to have a different naming structure, you can provide a different dict.  Here's the format of the dict:

```
'digit_map' = {'0':'KEY_0',
               '1':'KEY_1',
               '2':'KEY_2',
               '3':'KEY_3',
               '4':'KEY_4',
               '5':'KEY_5',
               '6':'KEY_6',
               '7':'KEY_7',
               '8':'KEY_8',
               '9':'KEY_9'}
```

**key_ext** (default: '.txt')<br />
By default the server assumes that the extension for the key files is `.txt`. If for some reason you need them to have a different extension, you can change it here.  Make sure it include the dot at the beginning.

**wait_between** (default: 0.1)<br />
This is the time the server will wait between sending one command and the next.  Depending on your cable box or TV device, you might need to increase the gap some to make sure all the channel numbers get recognized.

**irc** (default: '1234')<br />
Allows you to send the IR command to one or more of the ir channels available to the device.  Depending on the Iquana USB blaster you got, you have either 2 or 4 channels available (see https://www.iguanaworks.net/wiki/hardware).  By default this script sends an IR signal on all channels (so you don't have to worry about what version you have or where you plug anything in).  If you're having problems with the IR signal not reaching your device, you might want to tell the script to only use the channel you're using.  To send to channels 1 and 3 you would use --irc 13. For just channel 4 you would use --irc 4.

**post_channel** (default: '')<br />
If your set top box requires a command or set of commands after the channel number (like Enter), you can put it here.  The string is the name of the key file you created for that remote command (without the extension).  So something like:

`post_channel = 'ENTER'`

For this option as well as `pre_cmd`, `post_cmd`, and `analog_fail_cmds` you can use a pipe symbol `|` to separate commands, meaning you can send more than one command.  Two pipes in a row represent a delay for `wait_between` seconds (helpful if you have to time commands some).

**pre_cmd** (default: '')<br />
This is an optional way to send a command or set of commands before the channel change.  This can be helpful if you have a set top box with discrete power on and power off commands.  To make sure the box is on you can send the POWERON command before the channel change (perhaps with some delay after it to make sure the box comes on).

**post_cmd** (default: '')<br />
This is an optional way to send a command or set of commands after the channel change.  I'm honestly not sure what the use case for this is, but it is an option.

**ignore_precmd_for** (default: 0)<br />
If you only want to send the precommand once in awhile (like maybe assume that if the set top box is on it'll probably be on an hour later), you can add this setting.  The number is the number of minutes before the app will send the precommand again.

**ignore_postcmd_for** (default: 0)<br />
Same as the above setting but for the post command.

**livetv_dir** (default: '') **DEPRECIATED AND UNUSED IN 3.x ONWARD**<br />
If you set this to the directory your DVR saves the LiveTV buffer in, the app can check to see if the file has been created and, if it hasn't been, assume your set top box is off and issue the commands in `analog_fail_cmds` below and then tune the channel.

**livetv_ext** (default: '.ts') **DEPRECIATED AND UNUSED IN 3.x ONWARD**<br />
The app assumes the live TV file is a ts file.  If it's something different, add this setting with the correct extension.  Make sure to include to dot at the beginning.

**analog_check** (default: False) **NEW FOR 3.x** <br />
If enabled, the app can check to see if the file has been created and, if it hasn't been, assume your set top box is off and issue the commands in `analog_fail_cmds` below and then tune the channel.

**analog_alt_check** (default: False)<br />
Some analog encoders are continuously streaming even if the source device (your set top box) is off.  If you set this to True (this is a Python boolean, so capitalization counts), then the app will look at the file size after a few seconds.  If it's below `analog_threshold` (below), the app will assume the set top box is off, try and turn it on, and then send the channel again.

**analog_threshold** (default: 1024)<br />
The size in megabytes (MB) the file has to be to assume the set top box is on.  If the file is smaller than this, the app will try and turn the set top box on and tune to the correct channel.

**analog_wait** (default: 6)<br />
The number of seconds for the app to wait before checking for the LiveTV file.  The script can also check for a recording file, but that requires some additional setup within the DVR.  More info on that is available on the Standalone Usage page.

**analog_fail_cmds** (default: '')<br />
The commands to send to the set top box if the analog encoder isn't recording anything.

**aborttime** (default: 10)<br />
The amount of time to wait before assuming there is a problem and aborting the script.

**logbackups** (default: 1)<br />
By default the system rolls the log files each day and keeps one day of past logs.  If you want to increase the number of log files to keep, increase this number.

**debug** (default: False)<br />
By default the system logs a small amount of information.  If you're having problems and want more logging, change this to True.  Note that this setting is a Python boolean, so capitalization counts.  It needs to be set to True **not** true (or 1).