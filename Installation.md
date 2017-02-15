Here i will explain the necessary details to install fixscr.

### Dependencies

Before starting fixscr installation you need to take care of a few dependencies. First of all, fixscr is written in Python and needs it to run. Since Python is not 100% backward compatible you will need at least Python 2.7 (wich should be in most recent Unix Systems).

Also, you need some core Python libraries, normally those libraries came with default installation of Python, since they are core libraries, but if you get some problems you can check it out:

* subpcorcess
* sys
* os
* configparser
* time

Xorg and the xorg utility `xrandr` are necessary. This util is for any unix system (including Linux and BSDs) wich use Xorg. I dont pretend to support Wayland, OS X, Windows, or any other system simply because i dont use them. But i will add anyone who wants to add a different implementation for any other system or graphics manager and its nice coded (or even sugestion as issues).

### Installation

~~The install process is really hard~~, you need to copy the `fixscr` file to any of your executables path (i recoomend `/usr/local/bin` since its default for non-official packages on POSIX).

Then add execution permission (Example: `chmod +x /usr/local/bin/fixscr`).

And its ready to be configured and used.

### Configuration

All the settings are made in a required file located at your home directory, with the name of `.fixscr`.

You can get all details of how to configure fixscr in the [Configuration page](https://github.com/h0m3/fixscr/wiki/Configuration).