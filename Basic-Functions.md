## Assigning An Input
* Via Prompt  
	`lmc_assign_keyboard('MACROS')`
* Via Device ID  
	`lmc_device_set_name('MACROS', '2BA672CB')`
* Listing Devices  
	`lmc_print_devices()`  
	This can be used to obtain the Device ID

## Sending Keys
`lmc_send_keys('Hello world')`

## Minimize application
To minimize luamacros application execute command
`lmc_minimize()`

There's also internal flag (variable) controling whether luamacros is minimized to taskbar (default) or to the tray. When following flag is set to true
`lmc.minimizeToTray = true` then luamacros doesn't appear as application in taskbar (when minimized) but shows only tray icon.

## Launching a program
`lmc_spawn("calc")`  
`lmc_spawn("notepad", "C:\\test.txt")`

## Executing a script from file
`lmc_load('E:\\lmc.lua')`

## Change the window title
`lmc_get_window_title()`

## Text-To-Speech
`lmc_say('Hello, World!')`