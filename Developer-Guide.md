The Telescope Control System (TCS) hardware is composed of a Linux PC that interfaces with the telescope's three drives: RA, Dec, and focus. 

TC_Server is C++ software that communicates with a motion control board manufactured by PMC Corp, controlled by their Motion Control Application Programming Interface (MCAPI). The board controls the three axes of the telescope (RA and Dec servo motors, and a focus stepper motor) and monitors both paddles. TC_Server also distributes time and axis position to other programs via a logfile. Note that the current MCAPI drivers do not work on linux kernel >=4.0, Heimdall is configured to boot linux kernel 3.3.

The user interface to the TCS is Bifrost, a GUI built in Python 2.7 sends commands to TC_Server via TCP. Typically Bifrost is started by a short shell script, Bifrost/Bifrost_Bash.sh, that ensures that TC_Server isn't already running. If it isn't, Bifrost (actually Bifrost/tccv3.py) initializes and starts TC_Server/TC_Server as a subprocess. Otherwise you can start the TC_Server, then run tccv3.py.

The Dome paddle is an X-box controller that wirelessly communicates to an Arduino, which switches the existing low-voltage circuits.

### Installation

On Ubuntu 17.10, here is how to install all of Bifrost's dependencies.

```
sudo git clone https://github.com/UWMRO/TCS.git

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

