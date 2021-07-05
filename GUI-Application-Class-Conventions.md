## tkinter object
a _tkinter object_ is a function that either
- creates ONE tkinter widget

or

- acts as a container for ONE tkinter widget and one or more _tkinter objects_
***


initialise EVERY _tkinter object_ that you create _in the class file_

Like so:

`self.lower_frame = None`

`lower_frame(self, self.master)`
***

put EVERY _tkinter object_ in the corresponding file
- e.g. frames go to gui/builder_toolbox/tkinter_objects/frames.py
***

EVERY _tkinter object_ gets at least TWO inputs
- self: an instance of the Application Class
- location: another _tkinter object_, typically a frame
***

EVERY _tkinter object_ gets THE EXACT SAME name as the tkinter widget it creates

Like so:

`def lower_frame(self, location):`

`self.lower_frame = Frame(location, bg=col_bg)`

`self.lower_frame.pack(side=BOTTOM, fill=BOTH, expand=True)`
***