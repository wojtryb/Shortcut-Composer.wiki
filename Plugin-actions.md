While `Shortcut Composer` is highly configurable and extendable, the add-on comes with pre-made, plug-and-play actions.

## Pie menus:
Pie menu is a widget displayed on the canvas while a key is pressed. It will disappear as soon, as the key is released. Moving cursor in a direction of an icon, activates its value on key release. **The action only requires hovering**. Pie menu does nothing if the cursor is not moved out of the deadzone.

Clicking the settings button in bottom-right corner switches into `Edit mode` which allows to modify pie. At this point the keyboard button no longer needs to be pressed. In this mode values one can:
- drag icons to change their order
- drag icons out of the ring to remove them
- drag icons from the settings window to add them

Settings window visible in `Edit mode` also allows to change the local settings of the pie. When done, press the tick button to apply the changes.

- ### Pick brush presets (red, green, blue)
  Three color coded pie menus that let you pick a **brush preset** from related **tag** with brush presets.

  Used tag can be changed in pie settings by entering `Edit mode`. Presets in the pie depend on the tag, so they cannot be removed or added with dragging, but it is possible to change their order. When presets are added or remove from the tag, pie should update automatically.

  Default tag mapping is as follows:
  - <span style="color:red">red</span>: "★ My Favorites"
  - <span style="color:green">green</span>: "RGBA"
  - <span style="color:blue">blue</span>: "Erasers"

- ### Pick misc tools
  Pie menu for picking **active tools**. It is recommended to change the default values being:
  - crop tool,
  - reference tool,
  - gradient tool,
  - multi_brush tool,
  - assistant tool

- ### Pick painting blending modes
  Pie menu for picking **painting blending modes**. It is recommended to change the default values being:
  - normal
  - overlay,
  - color,
  - multiply,
  - add,
  - screen,
  - darken,
  - lighten

- ### Create painting layer with blending mode
  Pie menu for creating a new layer with picked **blending mode**. It is recommended to change the default values being:
  - normal
  - erase
  - overlay,
  - color,
  - multiply,
  - add,
  - screen,
  - darken,
  - lighten

## Cursor trackers
Cursor tracker is an action for switching values using cursor movement, while the keyboard key is pressed. It changes a single krita property according to the cursor movement along horizontal or vertical axis. **The action does not recognise mouse clicks, and only requires hovering**

- ### Scroll isolated layers
  Scrolls the layers by sliding the cursor vertically. Can be used for picking the active layer and analizing the layer stack. While the key is pressed, isolates the active layer to give better response of which layer is active.
  - Key press: isloate active layer
  - Horizontal: -
  - Vertical: scroll all layers

- ### Scroll timeline or animated layers
  Variation on "Scroll isolated layers" for animators. Scrolling is restricted only to layers pinned to the animation timeline. Horizontal mouse movement changes the current frame.
  - Key press: isloate active layer
  - Horizontal: scroll animation frames
  - Vertical: scroll layers pinned to timeline

- ### Scroll undo stack
  Extends the krita undo action <kbd>ctrl</kbd>+<kbd>z</kbd>. While the key is pressed, horizontal mouse movement controls the undo stack by performing undo and redo actions. Usual undo with short key press is still possible.
  - Key press: undo last operation
  - Horizontal: scroll left to undo, or right to redo
  - Vertical: -

- ### Scroll brush size or opacity
  Allows to control both `brush size` or `opacity` with a single key. Opacity changes contiguously with vertical mouse movement, while brush size snaps to custom values.
  - Key press: -
  - Horizontal: scroll brush size (descrete)
  - Vertical: scroll painting opacity (contiguous)

- ### Scroll canvas zoom or rotation
  Allows to control both `canvas zoom` or `canvas rotation` with a single key. Does not block the ability to paint.
  - Key press: -
  - Horizontal: canvas rotation (contiguous)
  - Vertical: canvas zoom (contiguous)

## Canvas previews
Canvas preview is an action which changes canvas elements when the key is pressed, and changes them back to their original state on key release.

- ### Preview current layer visibility
  Changes active layer visibility on key press and release. Allows to quickly check layer's content.

- ### Preview projection below
  Hides all visible layers above the active one on key press, and reverses this change on key release. Allows to check what is the position of current layer in a stack. It is possible to paint while action is active.

## Multiple assignments:
Multiple assignment is an action which cycles between multiple values of single krita property. Each key press activates next list element. Performing a long press breaks the cycle and sets a default value, which does not have to belong the the list.

- ### Cycle selection tools
  Pressing a key repeatedly cycles most commonly used selection tools:
  - freehand selection tool,
  - rectangular selection tool,
  - contiguous selection tool

  Performing a long press, goes back to the `freehand brush tool`. Tools can be used while the key is pressed.

  Default values can be modified in `Edit mode`. To enter it, long press the button, and click on the button which appears in top-left corner of painting area.

  Values are added by selecting the list value(s) on the left and pressing the green **add** button. Analogically, selecting values on the right, and pressing the **remove** button, removes the values from action. Dragging values on the right, allow to change their order.

- ### Cycle painting opacity
  Pressing a key repeatedly cycles brush predefined opacity values: `100%`, `70%`, `50%`, `30%`

  Performing a long press, goes back to the `100%` opacity. Modified opacity can be used while the key is pressed.

  Currently does not allow to configure predefined values without editing code.

## Temporary keys:
- ### Temporary move tool
  Pressing a key temporarily activates the `move tool` which goes back to the `freehand brush tool` after the key release. Short key presses allow to permanently toggle between those two tools.

- ### Temporary eraser
  Pressing a key temporarily activates the `eraser` mode which gets turned off after the key is released. Short key presses allow to permanently toggle between those two states.

- ### Temporary preserve alpha
  Pressing a key temporarily activates the `preserve alpha` mode which gets turned off after the key is released. Short key presses allow to permanently toggle between those two states.
