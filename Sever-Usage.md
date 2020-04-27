## Testing the Server
For testing purposes you can run the server from the command line.  Any logging will be mirrored to the display.

### On Windows
Make sure your in the iguana-blaster directory and then type:

`"C:\Program Files\Python38\python.exe" execute.py server`  
(path may vary depending on your Python install)

The server will run in the command window until terminated by `CTRL-C`.

### All Other Platforms
Make sure your in the iguana-blaster directory and then type:

`python3 execute.py server`

The server will run in the current session until terminated by `CTRL-C`.

## In Production
Once you're done with testing, you'll want a way for the server to start automatically and keep running.

### On Windows
The easiest thing to do is to create a batch file with this command:

`"C:\Program Files\Python38\python.exe" "C:\path\to\iguana-blaster\execute.py server"`

You'll need to put in the correct Python path and path to the iguana-blaster script.  Unfortunately this spawns a command window, but if you're running this on a Windows machine that isn't used by people day to day, that's fine.  If you want to stop the server, just type `CTRL-C` in the command window.  Windows is not one of my strong suits, so getting this to run without a command window opening isn't something I know how to do.  If someone has suggestions, I'll update the wiki.

### On All Other Platforms
Most Linux platforms use `systemctl` to control things that run in the background.  If you are on a system that doesn't, hopefully this example will be enough to help you get it setup.

Create a file in systemd called blaster.service:

`sudo nano /lib/systemd/system/blaster.service`

In the nano window type:

```
[Unit]
Description = Start/Stop Blaster Websocket Server
After = network.target

[Service]
Type = simple
User = pi
KillSignal = SIGINT
ExecStart = /usr/bin/python3 /home/pi/iguana-blaster/execute.py server

[Install]
WantedBy = multi-user.target
```

Depending on where you installed iguana-blaster (and which platform, this example is for a Raspberry Pi) you will need to adjust `ExecStart` accordingly.  Quit nano (it will prompt you to save the file).

Now you need to change the permissions of the file and tell the system about it:

```
sudo chmod 644 /lib/systemd/system/blaster.service
sudo systemctl daemon-reload
sudo systemctl enable blaster.service
```

At this point the blaster server will start at every boot, so you can reboot to start the blaster server.  Alternatively you tell the system to start it now by using:

`sudo service start blaster`

If you want to stop the server for some reason (like an upgrade), use:

`sudo service stop blaster`

This is a temporary stop.  If you restart the computer, the blaster server will restart as usual.