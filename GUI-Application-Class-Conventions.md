## tkinter object
a _tkinter object_ is a function that either
- creates ONE tkinter widget, e.g. button, radiobutton, label, optionmenu,... (toplevel)

or

- acts as a container for ONE tkinter widget and one or more _tkinter objects_, e.g. frame, Toplevel,... (non toplevel)
***


initialise every non-toplayer _tkinter object_ that you create _in the class file_

Like so:

`self.lower_frame = None`

`lower_frame(self, self.master)`
***

if possible, use the generator functions for toplevel _tkinter object_ (default_*)
***

put EVERY _tkinter object_ in the corresponding file
- e.g. frames go to gui/builder_toolbox/tkinter_objects/frames.py
***

EVERY _tkinter object_ gets at least a location (another _tkinter object_, typically a frame)
***

if possible, use the generator functions (`default_*`) to create toplevel _tkinter objects_
***
