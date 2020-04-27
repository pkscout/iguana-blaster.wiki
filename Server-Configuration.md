For most circumstances you will be able to run the server without any additional configuration.  If you do need to override any of the default settings, create a file called `settings_server.py` in the iguana-blaster `data` folder (if the folder doesn't exist, you should create it).  All settings are in `setting_name = value` (for numbers) or `setting_name = 'value'` (for strings) format.

**path_to_IGC** (default: '')<br />
By default the server assumes the igclient has been installed in the normal location for your platform.  You only need to have this setting if you installed it in a non-standard location.  
**Note:** The path needs to be noted in POSIX format (i.e. `/this/is/the/path`) and start at the root directory for the file system.  For Windows include the drive letter as the first directory (i.e. `/C:/this/is/the/path`).

**key_ext** (default: '.txt')<br />
By default the server assumes that the extension for the key files is `.txt`. If for some reason you need them to have a different extension, you can change it here.  Make sure it include the dot at the beginning.

**wait_between** (default: 0.1)<br />
This is the time the server will wait between sending one command and the next.  Depending on your cable box or TV device, you might need to increase the gap some to make sure all the channel numbers get recognized.

**ws_ip** (default: '0.0.0.0')<br />
This is the IP address/range the server is listening for clients on.  By default the server will listen to any client on the local network.  If you want to restrict it to just one client, put the IP address **of the client** in here.  There is currently no way to have the server listen for a restricted number of clients (plural).  You can either have it listen to everyone or to only one client.

**ws_port** (default: 9001)<br />
By default the server listens on port 9001, but if you need to use a different port for some reason, you can change that here.  Remember to change the port in the client config too.

**logbackups** (default: 1)<br />
By default the system rolls the log files each day and keeps one day of past logs.  If you want to increase the number of log files to keep, increase this number.

**debug** (default: False)<br />
By default the system logs a small amount of information.  If you're having problems and want more logging, change this to True.  Note that this setting is a Python boolean, so capitalization counts.  It needs to be set to True **not** true (or 1).