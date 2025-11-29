# dc.xyz-freecad-macros
A collection of the FreeCAD macros I've made to make my CAD life easier.
Hopefully they are useful to you as well. 😁

## File Browser
This macro creates a floating file browser window for viewing `*.FCStd` files as
thumbnails. Set a default path to start in by changing the `DEFAULT_DIR` variable
in the configuration section below. From there, you can navigate to
sub-directories, and go back up to previous directories using the "up" button at
the top of the window. Double-click a file to open it.

The macro operates with a toggle behavior. Once the browser window is
open, you can close it by running the macro again, or by clicking the X. This
allows for convenient on/off toggling of the file browser via a keyboard
shortcut.

For this macro to work properly, you must ensure "Save thumbnail into project
file when saving document" option is enabled. It is located in Preferences >
Document > Storage.

## Console Toggle
A very simple macro to show/hide the report view and Python console. Add the
macro to your toolbar and assign it a keyboard shortcut.
