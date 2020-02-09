The telescope control system (TCS) is composed of two main pieces of software: Bifrost (the GUI, written in python) and TelescopeServer (C++), which runs the motion control board that is the hardware interface to the telescope. Our motion control board is manufactured by PMC Corp and requires their Motion Control Application Programming Interface (MCAPI). 

- Bifrost, the GUI, built in Python 2.7, for controlling the primary Ritchey-Chretien Telescope. This GUI is intended to allow control of the telescope as well as a new auto-guiding system being developed for MRO. The new TCC saw first use in Summer 2017.
- TelescopePi, software for the Telescope-mounted Raspberry Pi that controls the filter wheel and (soon) various other telescope functions. 
- TelescopeServer, software that interprets commands from Bifrost and sends them to motor control board that communicates with the telescope hardware.

Bifrost is typically started by a short shell script, Bifrost/Bifrost_Bash.sh, that ensures that TelescopeServer isn't already running. If it isn't, Bifrost (actually Bifrost/tccv3.py) initializes and starts TelescopeServer/TelescopeServer as a subprocess.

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
python tccv3.py
```
Note that the old version of wxPython (wxgtk3.0) is required, not the current version (v4.x) wxPython, which is called Pheonix and represents a major overhaul of the package.

tccv3.py should run fine, but Oliver has started to look at running TelescopeServer on machines with no telescope attached.
