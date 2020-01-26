I'm including this section here because the Iguanaworks site has really bad, outdated information that they don't seem interested in fixing.
## Mac OSX
You can't use the IguanaWorks IR transceiver natively in OSX.  You can still use iguana-blaster, but only in client/server mode (see the section on client/server mode for more information).

## Docker Container
You can't use the IguanaWorks IR transceiver in a Docker container.  You can still use iguana-blaster, but only in client/server mode (see the section on client/server mode for more information).

## Windows
Go to the [Iguanaworks download page for Windows](https://www.iguanaworks.net/downloads-page/?OS=WIN).  Download the exe file near the bottom of the page and run it.  It should install all the IguanaWorks files in `C:\Program Files(x86)\iguanaIR`.

## Linux (RPM)
Go to the [Iguanaworks download page for RPM based Linux systems](https://www.iguanaworks.net/downloads-page/?OS=RPM).  Follow the instructions for downloading the RPM that best matches your system.  After you install the software, please see the last section on enabling it.

## Linux (DEB)
**NOTE that this does not include the Raspberry Pi.**  Go to the [Iguanaworks download page for DEB based Linux systems](https://www.iguanaworks.net/downloads-page/?OS=DEB).  Follow the instructions for adding their PPA to your repository list.  After you have added it, run `sudo apt-get iguanair` to install the software.  After you install the software, please see the last section on enabling it.

## Raspberry Pi
The Iguanaworks folks are no longer maintaining a repository for the Raspberry Pi.  It is still possible to install the software using the DEB repository, but it takes some extra steps.
### Add the repository
Create a new sources file:<br />
`sudo nano /etc/apt/sources.list.d/iguanaworks.list`

In the nano editor window, type:<br />
`deb [trusted=yes] http://ppa.launchpad.net/iguanaworks/iguanair/ubuntu cosmic main`

Quit nano (nano will prompt you to save the file before you exit).

Now update the repositories and install the software:<br />
```
sudo apt-get update
sudo apt-get install iguanair
```
## Enabling the IguanaIR software in Linux
On most Linux systems, there is a kernel driver installed (either by default or by the iguanaworks installer software) that you need to disable to be able to use the Iguanaworks software.  To do that you need to blacklist it in modprobe.

Create a modprobe entry:<br />
`sudo nano /etc/modprobe.d/iguanair.conf`

In the nano editor window, type:<br />
`blacklist iguanair`

Quit nano (nano will prompt you to save the file before you exit).  Reboot your machine to disable to kernel driver.  After restart, you need to enable the iguanaIR service to start every time the system starts:

`sudo systemctl enable iguanaIR`

At this point you can either reboot or start the service manually using:

`sudo service start iguanaIR`
## Testing
On Linux systems type:

`igclient --get-version`

On Windows systems type:

`C:\Program Files(x86)\iguanaIR\igclient.exe --get-version`

If all went well, you should get back a response that looks like:

`get version: success: version=0x0308`

