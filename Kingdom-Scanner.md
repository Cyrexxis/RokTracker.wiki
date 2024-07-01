This is the main part of this project. All the settings are explained in this wiki entry.

### Scan name
This is the name that will be used for the results file. To make it less likely that you override it, it is combined with the scan UUID and the start date/time.

### Bluestacks name
This option is only useful when you have configured a bluestacks config path in the config. In that case, it searches the config and sets the port to the port of the instance with the given name

### Adb port
This is the adb port to connect to the emulator. Set it to the port your emulator shows you in the settings. For bluestacks it should be automatically set when you have a config file and the correct name.

### People to scan
The amount of people you want to scan. Skipped governors don't count towards that amount.

### Resume scan
Use this option if you want to start somewhere in the middle of the list. It will click on the 5th governor from the top.

### Advanced scroll
This is a better scroll that should always scroll the same amount of pixels, it is recommended to use it. If the scrolling doesn't work, uncheck it and post a bug report with your bluestacks or ld player version.

### Track inactives
Use this option if you want screenshots of inactive players.

### Validate kills
When this option is enabled, the scanner prints a warning in the log when the kill points don't add up. It will also save a screenshot of the killpoints/kills and the profile in a manual review folder

### Reconstruct kills
This option only works when "validate kills" is also on. It tries to reconstruct the wrong part of the kills/killpoints by calculating it based on the correct sum.

### Validate power
When this option is enabled, the scanner will print a warning when the current governor has more power than the previous one. Obviously, only use this option when you scan from the power page.

### Power tolerance
A tolerance that is allowed before a power warning is logged.

### More info wait
This option sets the minimum wait time the scanner waits after clicking on the more info button.

### Governor wait
This option sets the minimum wait time the scanner waits after clicking on a governor

### Output format
Here you can select what the output should be. You can choose any combination.

### What to scan
On the left side of the UI scanner, you can select the stats you want to scan. It is divided into first/second/third screen, if a screen has no ticks it will get skipped to save time. For the console variant there are three options: Seed (only first page), Full (everything) and Custom (you can select what you want)