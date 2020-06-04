## Python
iguana blaster uses Python3.  Most Linux installs at this point should have Python3 installed by default, but if not, you should be able to install it using your package manager.  For OSX you will need to [install homebrew](https://brew.sh/) and then use it to install Python3.  For Windows, Python3 downloads are available at [https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/).

## iguana-blaster software

Download the most current zip file from [the Releases page](https://github.com/pkscout/iguana-blaster/releases).  You may unzip it where ever you like.

**FOR NEXTPVR USERS**  
Please note that version 3.x and later work **ONLY** with NextPVR 5.  If you are still using NextPVR 4 then you need to use the 2.x version of this app.

iguana-blaster can work in two ways.
1. As an application on a single machine that has the Iguanaworks software installed and access to both the analog encoder and the Iguanaworks IR transciever.
2. As a client/server pair.  In this mode the client **DOES NOT** have to have the Iguanaworks software installed, but it does need to be able to talk to the iguana-blaster server via websockets.  The server has to have the Iguanaworks software installed as well as access to both the analog encoder and the Iguanaworks IR transciever so it can send the IR commands the client asks it to send.

All needed files for either mode are included in the zip file for iguana-blaster, so if you are using client/server mode, just download the zip file twice and install it on both machines.

### Additional Install Instructions for Client/Server Mode
If you are going to use Client/Server mode, you will need to install an additional python module on the client machine (using pip3 would be my suggestion) in order to communicate with the server.  The Windows Python install includes pip3, so if your on Windows you shouldn't need to install anything.  On Linux/MacOSX use your package manager to install pip3.  Once installed you install the needed component by typing:

**On Windows**<br />
 `pip3 install websocket-client`

**On OSX/Linux**<br />
 `sudo pip3 install websocket-client` (this ensures it's available for all users)
