I'm including this section here because the Iguanaworks site has really bad, outdated information that they don't seem interested in fixing.

## Windows
Go to the [Iguanaworks download page for Windows](https://www.iguanaworks.net/downloads-page/?OS=WIN).  Download the exe file near the bottom of the page and run it.  It should install all the IguanaWorks files in `C:\Program Files(x86)\iguanaIR`.

## Linux (RPM)
Go to the [Iguanaworks download page for RPM based Linux systems](https://www.iguanaworks.net/downloads-page/?OS=RPM).  Follow the instructions for downloading the RPM that best matches your system.

## Linux (DEB)
**NOTE that this does not include the Raspberry Pi**  Go to the [Iguanaworks download page for DEB based Linux systems](https://www.iguanaworks.net/downloads-page/?OS=DEB).  Follow the instructions for adding their PPA to your repository list.  After you have added it, run `sudo apt-get iguanair` to install the software.

## Raspberry Pi
The Iguanaworks folks are no longer maintaining a repository for the Raspberry Pi.  It is still possible to install the software using the DEB repository, but it takes some extra steps.
### Add the repository
`sudo nano /etc/apt/sources.list.d/iguanaworks.list`

In the nano editor window, type:
`deb [trusted=yes] http://ppa.launchpad.net/iguanaworks/iguanair/ubuntu cosmic main`

Quit nano (nano will prompt you to save the file before you exit).

