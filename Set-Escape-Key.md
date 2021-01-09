A new feature of PyTouchBar is the ability to change the escape key button.<br>
All you have to do is create the new button (see [TouchBarItems.Button](https://github.com/Maxmad68/PyTouchBar/wiki/Populate-TouchBar#Button)), and set this button as the escape key with the set_touchbar's esc_key parameter.

    button = PyTouchBar.TouchBarItems.Button(title = "Foo", action = function)
    PyTouchBar.set_touchbar(... , esc_key = button) 


![Example](http://madrau.fr/PyTouchBar-Github/tbesckey.png)
