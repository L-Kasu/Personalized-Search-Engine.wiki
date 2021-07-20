## general
put EVERY tkinter object in the corresponding file
- e.g. frames go to gui/builder_toolbox/tkinter_objects/frames.py

## toplayer tkinter object
This is a function that creates ONE tkinter widget, e.g. button, radiobutton, label, optionmenu,...

toplayer tkinter objects get at least a location

if possible, use the generator functions (`default_*`) to create toplayer tkinter objects

## non-toplayer tkinter object
This is a function that acts as a container for ONE tkinter widget and one or more tkinter objects, e.g. frame, Toplevel,...

initialise every non-toplayer tkinter object that you create in the constructor of the class file

Like so:

`self.lower_frame = None`

`lower_frame(self, self.master)`

non-toplayer tkinter objects get at least self and a location

