# simple_console_menu.Menu_old

## Functions


`SimpleConsoleMenu(menuName: str, menuItems: list, inputQuestion='What do you want to do:', menuSize=76, autoAddQuit=False, onlyReturnNumber=True, allowedCharacters='', acceptedQuitCharacters='') ‑> int | str` <br>
:Makes a menu <br>
parameters:
menuName               - Required  : name of the menu (Str) <br>
menuItems              - Required  : menu items ["item 1","item 2"] (List) <br>
inputQuestion          - Optional  : Question input (Str) <br>
menuSize               - Optional  : Size of the menu (Int) <br>
autoAddQuit            - Optional  : automatically add a quit option (Bool) <br>
onlyReturnNumber       - Optional  : only numbers are allowed to return (Bool) <br>
allowedCharacters      - Optional  : specifier which character(s) are allowed if onlyReturnNumber is False, separated with ';' (str) <br>
acceptedQuitCharacters - Optional  : specifier which character is allowed if onlyReturnNumber is False for quit (str) <br>
<br>
    
`SimpleConsoleMenuBlock(menuName: str, menuItems: list, inputQuestion='What do you want to do:', menuSize=76, autoAddQuit=False, onlyReturnNumber=True, allowedCharacters='', acceptedQuitCharacters='') ‑> int | str` <br>
:Makes a menu with a box arround it  <br>
parameters: <br>
menuName               - Required  : name of the menu (Str) <br>
menuItems              - Required  : menu items ["item 1","item 2"] (List) <br>
inputQuestion          - Optional  : Question input (Str) <br>
menuSize               - Optional  : Size of the menu (Int) <br>
autoAddQuit            - Optional  : automatically add a quit option (Bool) <br>
onlyReturnNumber       - Optional  : only numbers are allowed to return (Bool) <br>
allowedCharacters      - Optional  : specifier which character(s) are allowed if onlyReturnNumber is False, separated with ';' (str) <br>
acceptedQuitCharacters - Optional  : specifier which character is allowed if onlyReturnNumber is False for quit (str) <br>