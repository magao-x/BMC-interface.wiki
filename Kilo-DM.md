# Software setup

This implementation of BMC control software is really a collection of a few software packages:
* BMC API
* cacao
* BMC-interface

# Powering on

**Wear a heel grounding strap and use an ESD wrist strap whenever handling the DM or the DM driver.**

1. Turn on the dry air from the wall
2. Plug in the USB cable from the Arduino humidity monitor into corona
3. Launch the humidity monitor process on corona
   1. In a shell session, call `arduino &`
   2. In the window that pops up, load the humidity monitor sketch: `File > Examples > DHT > DHTtester
   3. Verify and upload the sketch (check mark and arrow icons)
   4. Launch the monitor (magnifying glass icon)
4. When relative humidity drops below 10%, use the switch on the rear side of the driver to power on the 1K. (The driver is ESD sensitive, so you'd better be wearing a heel and wrist strap! I normally use the attachable alligator clips to ground myself to the driver rack.)
5. Launch the DM control process on corona
   1. in a shell session, call `/home/lab/github/BMC-interface/build/runBMC2K "11W194B#004" <shmim name>` where `<shmim name>` is the name of the shared memory image that holds the DM commands. The first argument is the serial number of the 1K and won't ever change.
   2. To kill the control process, hit ctrl + c. This will zero out the DM and safely close the driver connection.

# Powering off

1. ctrl + c to kill the DM process
2. power off driver (ESD SAFETY)
3. turn off DM air
4. unplug arduino usb cable from back of corona

# Setting a flat

loadfits /path/to/flat.fits

# Sending commands

## using predefined shell scripts

loadfits, setpix, etc.

## in the cacao CLI

launch cacao CLI, setpix, imzero, etc.

## in python

imagestreamiowrap, etc. (maybe use magpyx)

# Coordination with Zygo measurements

zygo-automation package, mounting shared network drive (copy /etc/fstab entry)

notebooks for collecting influence functions, flattening in closed loop, etc?


