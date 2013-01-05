## Ubuntu 11.10 oneiric

    sudo apt-get install libopenal-dev

## 64bit

You obviously should use the 64bit build.

If you chose to use the 32bit build you will need to install 32bit libs.

Check out [forsaken-libs](https://github.com/ForsakenX/forsaken-libs) for a semi updated list of 32bit libs you'll need.

## Mouse Issues

### Hitting both left/right buttons same time.

Linux commonly defaults to sending a middle click if both left/right buttons are clicked.  You can disable three mouse button emulation in your Xorg configuration.

A quick fix is to bind the middle button to the same actions as both mouse buttons.  But then you loose the ability to use middle click on it's own if you have the button.

## Joysticks

Ubuntu 11.04, 11.10 and 12.04.

For joystick axis to work correctly:

* Add SDL_JOYSTICK_DEVICE=/dev/input/js0 to /etc/environment and relogin.
* Then recalibrate (jscal -c /dev/input/js0).

The settings will be lost on reboot unless you also save the calibration:

* Save with: jscal -p /dev/input/js0 > /etc/joystick.cal
* Add: source /etc/joystick.cal to /etc/bash.bashrc