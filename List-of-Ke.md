## Supported modifiers for keystroke sequence
* `+` = Shift  
* `^` = Control  
* `%` = Alt  

## Surround sequences 
Characters or key names with parentheses in order to modify them as a group.  
For example, `+abc` shifts only `a`, while `+(abc)` shifts all three characters.  
Supported special characters;  
* `~` = Enter  
* `(` = Begin modifier group (see above)  
* `)` = End modifier group (see above)  
* `{` = Begin key name text (see below)  
* `}` = End key name text (see below)

## Supported Key Names

* `BKSP`, `BS`, `BACKSPACE`
* `BREAK`
* `CAPSLOCK`
* `CLEAR`
* `DEL`
* `DELETE`
* `DOWN`
* `END`
* `ENTER`
* `ESC`
* `ESCAPE`
* `F1`,`F2`,`F3`,`F4`,`F5`,`F6`,`F7`,`F8`,`F9`
* `F10`,`F11`,`F12`,`F13`,`F14`,`F15`,`F16`,`F18`,`F19`
* `F20`,`F21`,`F22`,`F23`,`F24`
* `HELP`
* `HOME`
* `INS`
* `LEFT`
* `NUMLOCK`
* `PGDN`
* `PGUP`
* `PRTSC`
* `RIGHT`
* `SCROLLLOCK`
* `TAB`
* `UP`

Follow the keyname with a space and a number to send the specified key a given number of times  
e.g. `{left 6}` will send `left` six times