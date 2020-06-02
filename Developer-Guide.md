The Telescope Control System (TCS) hardware is composed of a Linux PC that interfaces with the telescope's drives and an X-box controller that acts as our dome paddle. The Linux PC runs the telescope control server (TC_Server) and the user interface (Bifrost).

TC_Server is C++ software that communicates with a motion control board manufactured by PMC Corp, controlled by their Motion Control Application Programming Interface (MCAPI). The board controls the three axes of the telescope (RA and Dec servo motors, and a focus stepper motor) and monitors both paddles. TC_Server also distributes time and axis position to other programs via a logfile. Note that the current MCAPI drivers do not work on linux kernel >=4.0, Heimdall is configured to boot linux kernel 3.3.

The user interface to the TC_Server is Bifrost, a GUI built in Python 2.7 that sends commands to TC_Server via TCP. Typically Bifrost is started by a short shell script, Bifrost/Bifrost_Bash.sh, that ensures that TC_Server isn't already running. If it isn't, Bifrost (actually Bifrost/tccv3.py) initializes and starts TC_Server/TC_Server as a subprocess. Otherwise you can start the TC_Server, then run tccv3.py.

The Dome paddle is an X-box controller that wirelessly communicates to an Arduino, which switches the existing low-voltage circuits.

### Python Dependancies / Installation

Note that the old version of wxPython (wxgtk3.0) is required, not the current version  wxPython (v4.x, or Phoenix--a major overhaul of the package).

```
wxgtk3.0
astropy (implies numpy)
ephem
scipy(maybe? Don't see an import statement)
matplotlib
astroplan
twisted
astroquery
```
Pip works for most libraries except: 
- I haven't tested pip install of wxpython
- matplotlib with python2.7 may fail with the error that it can't find 'py27-backports-functools_lru_cache'. Solution is to:
```
sudo pip2 uninstall backports.functools-lru-cache
sudo apt install python-backports.functools-lru-cache
```
After dependancies are met, prepare the logfile directory:
```
mkdir logs
```