The telescope control system (TCS) hardware is composed of a Linux PC that interfaces with the telescope hardware (RA and Dec servo motors, Focus stepper, paddle controllers, etc.) and a telescope-mounted Raspberry Pi that runs associated systems (the filter wheel). 

The Linux PC contains a motion control board manufactured by PMC Corp, controlled by their Motion Control Application Programming Interface (MCAPI). The board controls the three axes of the telescope (RA, Dec, and focus) as well as monitors both paddles. The pc runs two pieces of software: 
- Bifrost: the GUI, built in Python 2.7 sends commands to the telescope via TCP.
- TelescopeServer: (C++) software that receives and interprets commands from Bifrost, and sends them to motor control board that communicates with the telescope hardware. Additionally, it distributes time and axis position to other programs via a logfile. Note that the current MCAPI drivers do not work on linux kernel >=4.0, Heimdall is configured to boot linux kernel 3.3.

The TelescopePi is physically mounted to the telescope and controls the filter wheel and (soon) various other telescope functions. It runs:
- TelescopeServer.py: Receives (via TCP) and interprets commands from the camera control software.

The Dome paddle is an X-box controller that wirelessly communicates to an Arduino, which switches the existing low-voltage circuits.

Other directories:
- bct: Initial try at creating a Telescope Server by swigging the MCAPI and using INDI to communicate with it.
- bct_sim: Attempt to create a dummy telescope from bct files.
- parsercode: Release version of TelescopeServer with additional working files.
- targetlists: Bifrost can read targets from files of this format. 

### Installation

On Ubuntu 17.10, here is how to install all of Bifrost's dependencies.

```
sudo git clone https://github.com/UWMRO/TCC.git

sudo apt-get install python-wxgtk3.0
sudo apt-get install python-astropy
sudo apt-get install python-ephem
(Apparently order is important for the next three steps...)
sudo apt-get install python-numpy (unnecessary as it turned out)
sudo apt-get install python-scipy
sudo apt-get install python-matplotlib
sudo apt-get install python-astroplan
sudo apt-get install python-twisted
sudo apt-get install python-astroquery

mkdir logs
```
Note that the old version of wxPython (wxgtk3.0) is required, not the current version (v4.x) wxPython, which is called Phoenix and represents a major overhaul of the package.

### Running It

Typically Bifrost is started by a short shell script, Bifrost/Bifrost_Bash.sh, that ensures that TelescopeServer isn't already running. If it isn't, Bifrost (actually Bifrost/tccv3.py) initializes and starts TelescopeServer/TelescopeServer as a subprocess. Otherwise you can start the TelescopeServer, then run tccv3.py.

