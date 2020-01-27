For most circumstances you will be able to run the standalone app without any additional configuration.  If you do need to override any of the default settings, create a file called `settings.py` in the iguana-blaster `data` folder.  All settings are in `setting_name = value` (for numbers) or `setting_name = 'value'` (for strings) format unless otherwise noted.  Many of these settings can be overridden at the command line.  More information is available about that in the usage section.

**path_to_IGC** (default: '')<br />
By default the server assumes the igclient has been installed in the normal location for your platform.  You only need to have this setting if you installed it in a non-standard location.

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

**logbackups** (default: 1)<br />
By default the system rolls the log files each day and keeps one day of past logs.  If you want to increase the number of log files to keep, increase this number.

**debug** (default: False)<br />
By default the system logs a small amount of information.  If you're having problems and want more logging, change this to True.  Note that this setting is a Python boolean, so capitalization counts.  It needs to be set to True **not** true (or 1).