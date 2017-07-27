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

## Handling Keypresses
```
lmc_set_handler('MACROS',function(button, direction)
	if (direction == 1) then return end -- ignore keydown

	if	(button == 67) then lmc_spawn("cmd") -- Keycode for C
	elseif	(buton == string.byte('C') then lmc_spawn("cmd") -- Via String Byte
	end
end)
```


## Minimise application
`lmc_minimize()`  

`lmc.minimizeToTray = true`  
can also be enabled to send the program to the tray

## Launching a program
`lmc_spawn("calc")`  
`lmc_spawn("notepad", "C:\\test.txt")`

## Executing a script from file
`lmc_load('E:\\lmc.lua')`

## Change the window title
`lmc_get_window_title()`

## Text-To-Speech
`lmc_say('Hello, World!')`