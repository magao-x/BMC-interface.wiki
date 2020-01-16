# Software setup

This implementation of BMC control software is really a collection of a few software packages:
* BMC API
* cacao
* BMC-interface

# Powering on

**Wear a heel grounding strap and use an ESD wrist strap whenever handling the DM or the DM driver.**

1. Turn on the dry air from the wall
2. Plug in the USB cable from the Arduino humidity monitor into corona
3. Launch the humidity monitor process
   i. in a shell session...
4. When relative humidity drops below 10%, power on the 1K driver (switch on the rear side) (ESD SAFETY)
5. Launch the DM process
   i. in a shell session...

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


