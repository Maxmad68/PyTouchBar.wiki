Some constants are defined to make the use of items easier.
# All items
Those ones can be used in several item types
## Color
PyTouchBar.Color<br>
Some basics colors are predefined so you don't have to deal with RGB for them.<br>
* green
* blue
* red
* yellow
* orange
* purple
* cyan
* white
* black
* clear (alpha = 0)

## ImagePosiiton
PyTouchBar.ImagePosition<br>
* noimage
* imageonly
* left
* right
* below
* above
* overlaps

## ImageScale
PyTouchBar.ImageScale
* proportionnaly_down
* axes_independently
* none
* proportionnaly_up_or_down

## Alignment
* left
* right
* center
* justified
* natural

## CustomizationMode
* none
* allowed
* required
<br>

| CustomizationMode. | Add / Move | Remove |
|--------------------|------------|--------|
| none               | No         | Yes    |
| allowed            | Yes        | Yes    |
| required           | No         | No     |

***

# Item Specific
## Segmented Controls Type
PyTouchBar.TouchBarItems.SegmentedControls.Type
* select_one (only one control can be selected at a time)
* select_any (multiple controls can be selected at a time)
* momentary (controls act like buttons)

## Color Picker Type
PyTouchBar.TouchBarItems.ColorPicker.Type
* color
* text
* stroke
* image