## Introduction

Before we layout proper use of the software for the observer, it is necessary to communicate the hardware and software needed for correct operation.

### Heimdall

The TCC is run on Heimdall, the right-hand computer in the control room. It will only work as intended on Heimdall, as it utilizes the mcapi telescope drivers located on the machine. Note that these drivers do not work on linux kernel >=4.0, Heimdall is configured to boot linux kernel 3.3. In general, Heimdall should be kept on at all times, but in the event of a necessary reboot a click can be heard from the computer rack when the mcapi drivers successfully initialize.

### Bifrost

The Graphical User Interface for the TCC has been given the name Bifrost. Bifrost will be the primary piece of software discussed in this user manual. When booted, Bifrost will attempt to launch the rest of the TCC. This means the user will not usually have to interact with any of the other TCC components during observing, but in the event of complications or crashes Bifrost will usually need to be restarted. A desired feature in the future is to save the observing session so that Bifrost can pick up where it left off prior to a reboot, but for now Bifrost will need to be reinitialized on launch.