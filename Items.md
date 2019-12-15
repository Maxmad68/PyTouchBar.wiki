## Populate TouchBar
To add items to the TouchBar, just use function `PyTouchBar.set_touchbar([item1, item2, ...])`<br>
Items are all defined in `PyTouchBar.TouchBarItems`.<br>
There are many items you can add, such as:
* [Spaces](#Spaces)
* [Labels](#Label)
* [Buttons](#Buttons)
* [Color Picker](#ColorPicker)
* [Slider](#Slider)
* [Segmented Controls](#SegmentedControl)
* [Popovers](#Popover)



Example showing two labels:

    lbl1 = PyTouchBar.TouchBarItems.Label(text='Hello')
    space = TouchBarSpace.Flexible()
	  lbl2 = TouchBarLabel(text='World')
	  ptb.set_touchbar([lbl1, space, lbl2])


***

# Items
## Spaces
Spaces are the most common items in a TouchBar.<br>
In fact, you cannot set the position (left, right, center,...) of an item in a TouchBar. To place your items, you need to use spaces between them. Flexible spaces will take all the space they can by pushing other items to the sides of the TouchBar.<br>
Example:
Settings TouchBar like this: [item1, Flexible Space, item2] will show the item1 on the left of the TouchBar and item2 on the right of the TouchBar.<br><br>
There are three different space items:
* Small space: `item = PyTouchBar.TouchBarItems.Space.Small()`
* Large space: `item = PyTouchBar.TouchBarItems.Space.Large()`
* Flexible space: `item = PyTouchBar.TouchBarItems.Space.Flexible()`
<br>There is no parameters to set on space items.
***
## Label
A label is an item showing text.

    label = PyTouchBar.TouchBarItems.Label(text = 'Foo Bar')
    
![Example](http://madrau.fr/PyTouchBar-Github/tblabel.png)
    
###### Parameters:
 - text (String, get & set) : The text to be shown on the label
 - text_color (tuple, get & set) : The color of the text to be shown as (r, g, b, a) where values are decimal numbers between 0 and 1. You can use the color constants (<a href="https://github.com/Maxmad68/PyTouchBar/blob/master/README.md#color">see below</a>)
 - alignment (get & set) : The alignment of the text in the label. Alignments are defined in constants (<a href="https://github.com/Maxmad68/PyTouchBar/blob/master/README.md#alignment">see below</a>)
 - font_name (String, get & set) : Default is Arial. The font name of the text to show
 - font_size (Int, get & set) : Default is 16. The font size of the text to show
***
## Button

A button the user can click, that will call actions.

    def function(button):
      print ('Button clicked!')

    button = PyTouchBar.TouchBarItems.Button(title = 'Click me!', action = function)
    
![Example](http://madrau.fr/PyTouchBar-Github/tbbutton.png)
    
###### Parameters:
 - title (String or None, get & set) : The string that will be displayed in the button
 - color (tuple or None, get & set) : The button background color. Formatted as (r, g, b, a) where values are decimal numbers between 0 and 1. You can use the color constants (<a href="https://github.com/Maxmad68/PyTouchBar/blob/master/README.md#color">see below</a>)
 - image (String or None, get & set) : A path to an image file that will be shown on the button
 - image_position : The position of the image relative to the title. Image positions are defined in constants (<a href="https://github.com/Maxmad68/PyTouchBar/blob/master/README.md#imageposition">see below</a>)
 - image_scale : The image scaling. Image scales are defined in constants (<a href="https://github.com/Maxmad68/PyTouchBar/blob/master/README.md#imagescale">see below</a>)
 - action (function) : The function that will be called when the user touchs the button

***
## ColorPicker

A color picker is a button, which open a color selector when pressed.

    def function(picker):
      print ('Color:', picker.color)

    cpk = PyTouchBar.TouchBarItems.ColorPicker(action = function, type = PyTouchBar.Items.ColorPicker.Type.color)
    
![Example](http://madrau.fr/PyTouchBar-Github/tbcpk1.png)
![Example](http://madrau.fr/PyTouchBar-Github/tbcpk2.png)
    
###### Parameters:
 - alpha (Bool) : True if user can select alpha value, False otherwise
 - type ([ColorPicker.Type](#ColorPicker.Type)): The type of color picker. Color picker types are defined in constants.
 - image (String) : If type is ColorPickerType.image, you can define the image displayed in the color picker button by specifying this parameter. This is the path of an image file.
 - action (function) : The function that will be called when the user change the value of the color picker
 - color (tuple, get & set) : You can retrieve and set the selected color by using or setting this variable. Formatted as (r, g, b, a) where values are decimal numbers between 0 and 1. You can use the color constants.

***

## Slider
An item you can drag.

    def function(slider):
      print ('Value:', slider.value * 100)

    slider = PyTouchBar.TouchBarItems.Slider(action = function)
    
![Example](http://madrau.fr/PyTouchBar-Github/tbslider.png)
    
###### Parameters:
 - title (String) : The title of the slider, that will be displayed next to the slider
 - value (Float, get & set) : The default value as a decimal number between 0 and 1
 - color (tuple) : The tint color of the slider. Formatted as (r, g, b, a) where values are decimal numbers between 0 and 1. You can use the color constants (<a href="https://github.com/Maxmad68/PyTouchBar/blob/master/README.md#color">see below</a>)
  - action (function) : The function that will be called when the user change the value of the slider
***
## Popover

A button that will show another TouchBar when clicked.

    label = TouchBarLabel(text = 'Inside my Popover')    

    popover = PyTouchBar.TouchBarItems.Popover([label])
    
![Example](http://madrau.fr/PyTouchBar-Github/tbpopover1.png)
![Example](http://madrau.fr/PyTouchBar-Github/tbpopover2.png)
    
###### Parameters:
 - title (String) : The title of the popover, that will be displayed next on the button
 - shows_close_button (Bool) : If True, once the popover is opened, will show a close button. If False, it won't and the only way to close the popover is to call popover.close()
 - holdItems (list) : A list containing items that will be shown if the button is touched and hold by the user. It's kind of another TouchBar

 
##### Methods:
 - popover.reload() : If the sub-TouchBar content is modified and the sub-TouchBar needs to be reloaded, this command will do so.
 - popover.open() : Open the popover
 - popover.close() : Close the popover

