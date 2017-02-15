### Easy to use

fixscr is direct, just call it with the name of your pattern or without anything to load the default pattern.

Example `fixscr presentation` will load the `presentation` pattern wrote in the ~/.fixscr config file.

### Additional commands

Also, theres some basic commands to use with fixscr to help:

#### `fixscr list`

This command list all your available patterns, the only pattern that will not show is the `DEFAULT` since its required on all setups.

#### `fixscr show`

This commands actually runs `xrandr` and show your current screen setup and available options to your screen such as available modes, refresh rates, video outputs...

#### `fixscr help`

Show a simple and small help message with all available options.

#### Unavailable pattern names

You wont be able to execute your patterns if you call them `help`, `show` or `list`.