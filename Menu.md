# simple_console_menu.Menu

## Menu class

`menu(menu_name: str, menu_items: list, input_question: str = 'What do you want to do:', menu_size: int = 76, auto_add_quit: bool = False, return_type: simple_console_menu.Menu.menu.menu_data_type = menu_data_type.INT)` <br>
    
allows you to create a menu <br>
:param menu_name: name of the menu (Str) <br>
:param menu_items: menu items ["item 1","item 2"] (List) <br>
:param input_question: question to ask the user (Str) <br>
:param menu_size: size of the menu (Int) <br>
:param auto_add_quit: automatically add a quit option (Bool) <br>
:return: None <br>

### Class variables

`ValueToReturnEmptyError` <br>
:raised when the value to return is empty

`display_type`<br>
:display types for the menu <br>
possible values: <br>
- BLOCK <br>
- SIMPLE <br>

`menu_data_type` <br>
:data types for the menu <br>
possible values: <br>
- STRING <br>
- INT <br> 
- FLOAT <br>

### Methods

`add_menu_item(self, menu_item: str) ‑> None` <br>
:adds a menu item <br>
:param menu_item: menu item to add (Str) <br>
:return: None <br>

`display(self, menu_display_type: simple_console_menu.Menu.menu.display_type = display_type.BLOCK) ‑> None` <br>
:displays the menu <br>
:return: None <br>

`get_user_input(self) ‑> str | int | float` <br>
:returns the user input <br>
:return: user input (Str | Int | Float) <br>

`set_auto_add_quit(self, auto_add_quit: bool) ‑> None` <br>
:sets the auto add quit option <br>
:param auto_add_quit: automatically add a quit option (Bool) <br>
:return: None <br>

`set_input_question(self, input_question: str) ‑> None` <br>
:sets the input question <br>
:param input_question: question to ask the user (Str) <br>
:return: None <br>

`set_menu_items(self, menu_items: list) ‑> None` <br>
:sets the menu items <br>
:param menu_items: menu items ["item 1","item 2"] (List) <br>
:return: None <br>

`set_menu_name(self, menu_name: str) ‑> None` <br>
:sets the menu name <br>
:param menu_name: name of the menu (Str) <br>
:return: None <br>

`set_menu_size(self, menu_size: int) ‑> None` <br>
:sets the menu size <br>
:param menu_size: size of the menu (Int) <br>
:return: None <br>

`set_return_type(self, return_type: simple_console_menu.Menu.menu.menu_data_type) ‑> None` <br>
:sets the return type <br>
:param return_type: return type (menu_data_type) <br>
:return: None <br>