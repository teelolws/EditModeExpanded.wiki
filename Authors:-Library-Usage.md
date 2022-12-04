First, import the Library into your addon. Embed the EditModeExpanded-1.0 directory, and include EditModeExpanded-1.0.xml in your .toc or .xml

Next, EditModeExpanded needs a Saved Variable table to work with. This can be a subtable, or a table created by AceDB, or some other method. As long as you initialised the table - EME won't initialise it for you.

Create a library instance by using LibStub:

`local lib = LibStub:GetLibrary("EditModeExpanded-1.0")`

During an ADDON_LOADED event, or later - at any point after Saved Variables have been loaded, register your frame by calling this function:

`lib:RegisterFrame(frame, localizedName, db)`

- frame - this is the Frame you want to register to be moved and resized in Edit Mode
- localizedName - this is the name of the frame you want to appear over the frame when selected during Edit Mode
- db - this is an empty table somewhere in your saved variables where the library can save size and position information about your frame between sessions

By default, this will add movement support to Edit Mode. To add more features, use these functions:

`lib:RegisterResizable(frame)`

`lib:RegisterHideable(frame)`

`lib:RegisterCustomCheckbox(frame, name, onChecked, onUnchecked)`