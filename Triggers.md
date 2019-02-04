## Triggers
Luamacros performs tasks (macros) scripted in lua language based on some actions - triggers. The most common trigger is pressing key at some keyboard but luamacros supports others. Currently (in Feb 2019) these triggers are available
* keyboard key
* game device (joystick) button
* game device axis value change, e.g. moving joystick, turning steering wheel
* data arriving on COM port
* request to build-in http server
* X plane dataref change
* timer - tasks performed after specified time

Let's have a closer look how are those triggers defined in lua.

### Keyboards
#### Specific key
The most specific way how to define action for keyboard key is to use `lmc_set_handler` with 4 parameters
* logical name of the keyboard
* key number - this is [virtual key code](https://keycode.info/)
* direction flag - value 1 means action is triggered on key press, 0 means on key release
* handler - the lua function itself which is executed on key press/release

The handler function can read up to 3 parameters
* key number - in this case it will be always the same value as 2nd parameter of lmc_set_handler
* direction - again for this case it will be always the same value as 3rd parameter of lmc_set_handler
* timestamp in milliseconds - unix epoch timestamp indicating when exactly the action happened. Note this doesn't have to be current time - handlers can get delayed in [lua queue](Internals#Lua-callbacks)

So for example to define handler that just prints some output when key A is pressed you can do
```
log_handler = function(button, direction, ts)
  print('Callback for keyboard: button ' .. button .. ', direction '..direction..', ts '..ts)
end

lmc_set_handler('KEYBOARD_1',65,1,log_handler)
```

Or inline and simple version
```
lmc_set_handler('KEYBOARD_1',65,1,function()
  print('A was pressed')
end)
```

#### Whole keyboard
Defining macro for specific key is useful if you need single or a few keys as macro triggers. Rest of the keyboard is not affected by luamacros. However it's quite common that you connect additional keyboard dedicated for macros.
In this case you can set handler for whole keyboard and perform appropriate action in handler code - based on scanned key code. When lua handler is assigned to whole keyboard then luamacros blocks all key actions in Windows.
In other words key press and release never arrives to active application even if you don't perform any action in lua handler. There are technical reasons why you cannot control this blocking/passing e.g. by return value of the handler.
If you need to pass some keys from the keyboard to active application you have to define macros for each separate keys (see above).

To define handler for whole keyboard you the same call `lmc_set_handler` but with 2 parameters only
* logical name of the keyboard
* handler - the lua function itself which is executed on key press/release

Handler parameters are the same and now they come handy because you can find out which key was pressed/released and act accorodigly
* key number - virtual key code of pressed/released key
* direction - 1 for press, 0 for release
* timestamp in milliseconds - unix epoch timestamp indicating when exactly the action happened

Simple example of whole device handler
```
log_handler = function(button, direction, ts)
  print('Callback for keyboard: button ' .. button .. ', direction '..direction..', ts '..ts)
end

lmc_set_handler('KEYBOARD_1',log_handler)
```

Actually there's optional 3rd parameter even for setting up whole device callback. This is because of behavior of previous versions of luamacors. Prior to version 0.1.1.93 the handler function was called only for key release.
Which was kind of unexpected behavior considering the handler receives direction as parameter. So its value was always 0 (key release). This was fixed in 0.1.1.93 but default behavior stayed as it was to keep backward compatibility of lua scripts.
So from 0.1.1.93 there's optional 3rd parameter to indicate which direction should trigger the handler. It has 3 possible string values (case insensitive)
* UP - handler will be triggered for key release - this is default value to keep backward compatibility
* DOWN - handler will be triggered for key press
* BOTH - handler will be triggered for key press and also for key release. You can read direction value in handler to see what was the action
Also note that because of key repeat windows feature you can receive more key press callbacks the key release callbacks.

Finally similar example for handler being call for key press and release
```
log_handler = function(button, direction, ts)
  print('Callback for keyboard: button ' .. button .. ', direction '..direction..', ts '..ts)
end

lmc_set_handler('KEYBOARD_1',log_handler, 'both')
```