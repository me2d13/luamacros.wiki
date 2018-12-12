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
To attach a handler to an entire keyboard:
```
lmc_set_handler('MACROS',function(button, direction)
	if (direction == 1) then return end -- ignore keydown

	if	(button == 67) then lmc_spawn("cmd") -- Keycode for C
	elseif	(button == string.byte('C') then lmc_spawn("cmd") -- Via String Byte
        else    print('Pressed button number ' .. button)
	end
end)
```
Or, to attach a handler to a specific key on a keyboard, and let everything else work normally:
```
lmc_set_handler('MACROS', 109, 1, '%+h') -- rebinds NUMPAD_MINUS to Alt+Shift+h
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