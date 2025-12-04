First, import the Library into your addon. Embed the EditModeExpanded-1.0 directory, and include EditModeExpanded-1.0.xml in your .toc or .xml

Next, EditModeExpanded needs a Saved Variable table to work with. This can be a subtable, or a table created by AceDB, or some other method. As long as you initialised the table - EME won't initialise it for you.

Create a library instance by using LibStub:

`local lib = LibStub:GetLibrary("EditModeExpanded-1.0")`

During an ADDON_LOADED event, or later - at any point after Saved Variables have been loaded, register your frame by calling this function:

`lib:RegisterFrame(frame, localizedName, db, anchorTo, anchorPoint, clamped)`

- frame - this is the Frame you want to register to be moved and resized in Edit Mode
- localizedName - this is the name of the frame you want to appear over the frame when selected during Edit Mode
- db - this is an empty table somewhere in your saved variables where the library can save size and position information about your frame between sessions
- anchorTo: frame to anchor to, default is UIParent
- anchorPoint: point to anchor, default is BOTTOMLEFT
- clamped: whether to enable "clamped to screen". default is TRUE

By default, this will add movement support to Edit Mode. To add more features, use these functions:

Call this to add a slider to the frames dialog box, allowing it to be resized using frame:SetScale
- frame: an edit mode registered frame, either one already registered by Blizz, or a custom one you have registered with lib:RegisterFrame
- minSize: minimum size, default will be 10
- maxSize: maximum size, default will be 200
- step: step size, default will be 5

`lib:RegisterResizable(frame, minSize, maxSize, step)`

Call this if you need to update the size of the frame to whatever has been set by the player from their lib:RegisterResizable setting.

`lib:UpdateFrameResize(frame)`

Call this to add a checkbox to the frames dialog box, allowing the frame to be permanently hidden outside of Edit Mode
- frame: an edit mode registered frame, either one already registered by Blizz, or a custom one you have registered with lib:RegisterFrame
- onEventHandler: optional function that is called when an event is fired for this frame, while it is shown. This will replace any existing event handlers, so it is useful to disable events on frames while it is hidden, and re-enable them while it is shown.

`lib:RegisterHideable(frame, onEventHandler)`

Call this to find out if the user has marked the frame hidden by their lib:RegisterHideable setting

`lib:IsFrameMarkedHidden(frame)`

A simple check of "has this frame been registered with EME" - maybe you want to test if another addon registered it already?

`lib:IsRegistered(frame)`

Is the Expanded frame checkbox checked for this frame, making it visible during Edit Mode?

`lib:IsFrameEnabled(frame)`

Call this to register a custom checkbox where you're providing the handler
- internalName is a name to use in the database to identify this checkbox
- returns: function that can be called to reset this back to off

`lib:RegisterCustomCheckbox(frame, name, onChecked, onUnchecked, internalName)`

Use this if a frame by default doesn't have a size set yet, or the size is very small and you want the Edit Mode selection box to be bigger

`lib:SetDefaultSize(frame, x, y)`

Use this for small frames - frames that have a dimension < 40, that you don't want to be bumped up to 40 during Edit Mode

`lib:SetDontResize(frame)`

Call this if the frame needs to be moved back into position at some point after ADDON_LOADED

`lib:RepositionFrame(frame)`

Call this to change what the frame is anchored to. Its position will remain the same.

`lib:ReanchorFrame(frame, anchorTo, anchorPoint)`

Call this to register a custom button. The button will not save any settings.

`lib:RegisterCustomButton(frame, name, onClick)`

Call this to register a frame to have its position specified by the user using screen coordinates

`lib:RegisterCoordinates(frame)`

Call this to register a custom dropdown menu.
- Requirement: must have LibUIDropDownMenu installed
- frame: parent frame to create a dropdown about
- libUIDropDownMenu: - an instance of LibUIDropDownMenu obtained from LibStub:GetLibrary("LibUIDropDownMenu")
- internalName: - a name used in the database to identify this dropdown
- return1: the dropdown created by LibUIDropDownMenu, for you to call UIDropDownMenu_Initialize on
- return2: a function that returns a table for you to save/retrieve settings from, based on the currently selected profile

`lib:RegisterDropdown(frame, libUIDropDownMenu, internalName)`

Register a custom slider

`lib:RegisterSlider(frame, name, internalName, onChanged, min, max, step)`

Allow a frame to be pinned to the minimap
- Prerequsities: LibDataBroker and LibDBIcon
- Must be called during PLAYER_ENTERING_WORLD or later, or issues with MinimapBagButton compatibility can occur

`lib:RegisterMinimapPinnable(frame)`

Will make the frame not shown during edit mode by default

`lib:HideByDefault(frame)`

Adds an option to hide the frame during combat
- Frame must be already have had :RegisterHideable called on it for this to work

`lib:RegisterToggleInCombat(frame)`

Allows frames to be grouped into a single option on the Expanded frame
- frames: a table of frames that have all already been registered that you want to group
- name: the text to display in the Expanded frame for the group

`lib:GroupOptions(frames, name)`

Adds the option to make this frame hidden except while mouseover
- name: localized description for the checkbox to show. Defaults to "Hide Until Mouseover"

`lib:RegisterHiddenUntilMouseover(frame, name)`