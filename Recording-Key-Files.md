For most circumstances you will be able to run record.py without any additional configuration.  To run it, change directories so you're in the iguana-blaster folder.

### On Windows
`"C:\Program Files\Python38\python.exe" execute.py record`<br />
(path may vary depending on your Python install)

### All Other Platforms
`python3 execute.py record`

## Usage
You will be prompted to input the key you want to record (1,2,3, POWER, etc.).  Once you enter the key, you have 3 seconds to press the remote key **ONCE** while pointed at the Iguanaworks IR Transceiver.  The script will then create a key file in data/keys that is appropriate for use with iguana-blaster.  You'll be returned to the prompt so you can do another key.  When you're done, just hit ENTER without entering a key name and the program will exit.

## Configuration
If you do need to override any of the default settings, create a file called `settings_record.py` in the iguana-blaster `data` folder.  All settings are in `setting_name = value` (for numbers) or `setting_name = 'value'` (for strings) format.

**path_to_IGC** (default: '')<br />
By default the server assumes the igclient has been installed in the normal location for your platform.  You only need to have this setting if you installed it in a non-standard location.

**ig_sleep** (default: 3)<br />
The number of seconds to wait for a remote command when recording.  If you're really fast with the remote you could decrease this to save a little time.

**key_ext** (default: '.txt')<br />
By default the server assumes that the extension for the key files is `.txt`. If for some reason you need them to have a different extension, you can change it here.  Make sure it include the dot at the beginning.

**logbackups** (default: 1)<br />
By default the system rolls the log files each day and keeps one day of past logs.  If you want to increase the number of log files to keep, increase this number.

**debug** (default: False)<br />
By default the system logs a small amount of information.  If you're having problems and want more logging, change this to True.  Note that this setting is a Python boolean, so capitalization counts.