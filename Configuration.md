### Configuration File

All the configuration goes into the file `~/.fixscr`. This file is required and fixscr will not run without it. So, please, create it and start editing it.

There some required settings that i will present here and also how the level of personalization of this script.

### What are Patterns?

Patterns are configuration settings for all you screen that you can apply at any time you want.

Instead of manually change all settings of any of your video screens, you define a pattern (of a setup if you preffer) and set it anytime you want. So you can have one for reading, one for playing movies and tv shows, one for gaming and so on (as much as you want).

Every pattern is a separate setup for any of your screens. Settings like resolution, frame rate, brightness, location, can be set in every pattern.

Once you set your pattern, you can switch to it by just typing `fixscr pattern-name` inside any terminal emulator.

You can get all information necessary to configure your patterns like video outputs, modes, refresh rate and so on with the command `fixscr show` or `xrandr`.

Example pattern:
```
[myPattern]  # Pattern name
primary = hdmi1  # Primary video output (it will be user by your Desktop Manager), if you have one one screen, just put it here.
screen = hdmi1, vga1  # Comma separated list of video outputs that this pattern will control. You can put only one screen here.
status = on, on  # Status of those screens (in the same order), may be `on` or `off`.
mode = 1920x1080, 1024x768  # Mode of the screen, normally this is the resolution, but you may check `fixscr show` to get more information about the available modes for your screen
brightness = 1, 1  # List of screen brightness separate by comma, 1 is "default".
refresh 60, 60  # Refresh rate for all your screens, you can get details with `fixscr show`
pos = 0x0, 1920x0  # Relative position of the screens, this setting will set HDMI1 to center and VGA1 to the right (displace 1920 pixels to the right. If you put both at 0x0 you get a mirrored screen
connected = no  # This settings allows you to define if fixscr will only setup if all monitors are connected, setting this to no allows you to execute this pattern even if one of the screens are disconnected.
```

#### Required Options

All options are required and none of then can be ommited. The order of options is not relevant.

#### Simplifies options

Any options other than `screen`, `primary` and `connected` can be simplified.

If you dont set the same amount of values as you set of `screens` fixscr will use the first value to all screens, making easy to setup some repeated settings, for example this incomplete pattern:
```
[simplePattern]
screen = HDMI1, VGA1, eDP1
brightness = 1
refresh = 60
```
I've only set one brightness and one refresh for three screens, that means that all screens (VGA1, HDMI1, eDP1) will have brightness of 1 and refresh rate of 60. This makes easy to use repeated settings.

### The `DEFAULT` pattern.

The `DEFAULT` pattern is the only one required to fixscr to work, this pattern determine the default behavior when you call `fixscr` without options. This was actually the primary reason for why i wrote fixscr, be able with a simple, single command fix my screen setup when exiting apps that keep messing everything up.

So, you will need  a `DEFAULT` pattern with your default setttings, as you can call those by just typing `fixscr`.

### Many pattern as you want

You can add many pattern as you want, you will only need the `DEFAULT` pattern and anything else, but you can increment more options.

### Examples

Config for a HDMI and VGA screen with only DEFAULT pattern
```
[DEFAULT]
primary = VGA1
screen = HDMI1, VGA1
status = on
mode = 1280x720, 1024x768
brightness = 1
refresh = 60
pos = 1280x0, 0x0
connected = yes
```

Config for a HDMI and VGA with mirrored screens, simplifing settings
```
[DEFAULT]
primary = VGA1  # Indiferent in that case
screen = HDMI1, VGA1
status = on
mode = 1024x768
brightness = 1
refresh = 60
pos = 0x0
connected = yes
```

Config for a secondary screen in presentation mode
```
[DEFAULT]  # Presentation mode off
primary = eDP1
screen = eDP1, HDMI1
status = on, off
mode = 1366x768
brightness = 1
refresh = 60
pos = 0x0
connected = no

[presentation]
primary = eDP1
screen = eDP1, HDMI1
status = on, on
mode = 1366x768, 1024x768
brightness = 1, 2
refresh = 60
pos = 0x0, 1366x0
connected = yes
```

Config for a single screen
```
[DEFAULT]
primary = HDMI1
screen = HDMI1
status = on
mode = 1920x1080
brightness = 1
refresh = 60
pos = 0x0
connected = yes
```