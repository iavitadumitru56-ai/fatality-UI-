# Fatality --- Dark Interface

A dark, customizable Roblox UI library for building client-side
interfaces with menus, sections, interactive controls, notifications,
keybinds, and configuration support.

> **Author:** 4lpaca\
> **License:** MIT\
> **Repository:** https://github.com/4lpaca-pin/Fatality\
> **Library version in source:** `1.6`

------------------------------------------------------------------------

## Table of Contents

-   [Overview](#overview)
-   [Requirements and compatibility](#requirements-and-compatibility)
-   [Installation](#installation)
-   [Quick start](#quick-start)
-   [Window](#window)
-   [Menus and sections](#menus-and-sections)
-   [Controls](#controls)
    -   [Toggle](#toggle)
    -   [Slider](#slider)
    -   [Button](#button)
    -   [Color picker](#color-picker)
    -   [Dropdown](#dropdown)
    -   [Player dropdown](#player-dropdown)
    -   [Keybind](#keybind)
    -   [Text box](#text-box)
-   [Additional menu components](#additional-menu-components)
    -   [Preview](#preview)
    -   [List box](#list-box)
    -   [Image list](#image-list)
-   [Notifications](#notifications)
-   [Window methods](#window-methods)
-   [Configuration and flags](#configuration-and-flags)
-   [Loader](#loader)
-   [Icons](#icons)
-   [Default theme colors](#default-theme-colors)
-   [API reference](#api-reference)
-   [Troubleshooting](#troubleshooting)
-   [License](#license)

------------------------------------------------------------------------

## Overview

Fatality provides a ready-made interface system. Its main building
blocks are:

-   **Window** --- the main draggable interface.
-   **Menu** --- a top-level tab with an icon.
-   **Section** --- a content panel inside a menu.
-   **Controls** --- toggles, sliders, buttons, color pickers,
    dropdowns, keybinds, and text boxes.
-   **Additional components** --- previews, searchable list boxes, and
    image lists.
-   **Notifications** --- timed notification cards.
-   **Configuration support** --- element flags, flag-value export, and
    a built-in configuration window.
-   **Utility UI** --- a loader, watermark, and active-keybind list.

The library creates its own Roblox GUI instances and handles much of the
visual layout and animation for you.

## Requirements and compatibility

Fatality is written for a Roblox client environment. The source uses
Roblox services and APIs such as `Players`, `TweenService`,
`UserInputService`, `CoreGui`, `Font`, and GUI instances.

The source also contains compatibility fallbacks for several
executor-style functions, including `cloneref`, `clonefunction`,
`hookfunction`, `getgenv`, and GUI protection functions. These fallbacks
do **not** guarantee that every environment is supported.

Some functionality depends on environment-specific APIs. In particular:

-   The GUI parent is resolved using `gethui()` when available,
    otherwise the library attempts to use Roblox GUI containers.
-   File-based configuration features expect file functions such as
    `readfile`, `writefile`, `isfile`, `makefolder`, `listfiles`, and
    `delfile` to be available in the runtime.
-   The source includes a Studio file-system simulation. It stores
    simulated file data in instances under a folder named `WORKSPACE` in
    `ReplicatedFirst`; this is not the same as writing files to the
    computer.

Use the library only in environments where you are authorized to run
custom client scripts. This README describes the supplied source and
does not promise compatibility with every executor or Roblox update.

## Installation

The repository source is the library itself. Add the source to your
project as a ModuleScript or load it using the distribution method you
choose.

If you package it as a ModuleScript, the expected usage is:

``` lua
local Fatality = loadstring(game:HttpGet("https://raw.githubusercontent.com/iavitadumitru56-ai/fatality-UI-/refs/heads/main/UI%20sorse"))()
```

If you distribute the source through a hosted loader, replace the line
above with your own loader. No hosted raw-file URL or release URL is
specified here, so this README intentionally does not invent one.

## Quick start

The following example demonstrates the public API structure used by the
library:

``` lua
local Fatality = loadstring(game:HttpGet("https://raw.githubusercontent.com/iavitadumitru56-ai/fatality-UI-/refs/heads/main/UI%20sorse"))()

-- Optional intro animation
Fatality:Loader({
    Name = "MY PROJECT",
    Duration = 3.5,
    Scale = 3
})

-- Create the main window
local Window = Fatality.new({
    Name = "My Interface",
    Keybind = "Insert",
    Scale = UDim2.new(0, 750, 0, 500),
    Expire = "never"
})

-- Create a tab
local MainTab = Window:AddMenu({
    Name = "Main",
    Icon = "home",
    AutoFill = true
})

-- Create a section
local MainSection = MainTab:AddSection({
    Name = "General",
    Position = "left",
    Height = 0
})

-- Add controls
MainSection:AddToggle({
    Name = "Example toggle",
    Default = false,
    Flag = "ExampleToggle",
    Callback = function(value)
        print("Toggle:", value)
    end
})

MainSection:AddButton({
    Name = "Print message",
    Callback = function()
        print("Button clicked")
    end
})

-- Send a notification
Window.Notifier:Notify({
    Title = "Fatality",
    Content = "The interface is ready.",
    Duration = 4,
    Icon = "check"
})
```

`path.to.Fatality` is a placeholder. Replace it with the actual
ModuleScript path in your project.

------------------------------------------------------------------------

## Window

Create a window with `Fatality.new(Config)`.

``` lua
local Window = Fatality.new({
    Name = "My Interface",
    Keybind = "Insert",
    Scale = UDim2.new(0, 750, 0, 500),
    Expire = "never"
})
```

  -----------------------------------------------------------------------------------
  Property          Type              Default                       Description
  ----------------- ----------------- ----------------------------- -----------------
  `Name`            `string`          `"FATALITY"`                  Window title.

  `Keybind`         `string` or       `"Insert"`                    Key used to
                    `Enum.KeyCode`                                  toggle the
                                                                    window.

  `Scale`           `UDim2`           `UDim2.new(0, 750, 0, 500)`   Window size.

  `Expire`          `string`          `"never"`                     Expiration text
                                                                    displayed in the
                                                                    window header.
  -----------------------------------------------------------------------------------

The constructor returns a window object. The window opens when created
and provides methods for adding menus, changing profile information,
accessing flags, and controlling visibility.

## Menus and sections

### AddMenu

`Window:AddMenu(Config)` creates a top-level tab and returns a menu
object.

``` lua
local VisualTab = Window:AddMenu({
    Name = "Visuals",
    Icon = "eye",
    AutoFill = true
})
```

  -----------------------------------------------------------------------
  Property          Type              Default           Description
  ----------------- ----------------- ----------------- -----------------
  `Name`            `string`          `"EXAMPLE"`       Tab label.

  `Icon`            `string`          `"eye"`           Icon name
                                                        resolved by the
                                                        library's icon
                                                        table.

  `AutoFill`        `boolean`         `true`            Enables automatic
                                                        vertical filling
                                                        for the tab's
                                                        columns.
  -----------------------------------------------------------------------

Each menu has three content columns: `left`, `center`, and `right`.
Sections and other components use the `Position` property to choose a
column.

The first menu added becomes the selected menu by default.

### AddSection

`Menu:AddSection(Config)` creates a section and returns an elements
object. Use that returned object to add controls.

``` lua
local VisualSection = VisualTab:AddSection({
    Name = "World",
    Position = "left",
    Height = 0
})
```

  -----------------------------------------------------------------------
  Property          Type              Default           Description
  ----------------- ----------------- ----------------- -----------------
  `Name`            `string`          `"SECTION"`       Section title.

  `Position`        `string`          `"center"`        Column: `"left"`,
                                                        `"center"`, or
                                                        `"right"`.

  `Height`          `number`          `0`               Extra height
                                                        added to the
                                                        section layout.
  -----------------------------------------------------------------------

Example with multiple columns:

``` lua
local LeftSection = VisualTab:AddSection({
    Name = "Lighting",
    Position = "left"
})

local RightSection = VisualTab:AddSection({
    Name = "Effects",
    Position = "right"
})
```

------------------------------------------------------------------------

## Controls

All controls are added to a section returned by `AddSection`.

### Toggle

`Section:AddToggle(Config)`

``` lua
Section:AddToggle({
    Name = "Enable feature",
    Default = false,
    Flag = "EnableFeature",
    Risky = false,
    Option = false,
    Callback = function(value)
        print(value)
    end
})
```

  --------------------------------------------------------------------------------
  Property          Type                  Default           Description
  ----------------- --------------------- ----------------- ----------------------
  `Name`            `string`              `"Toggle"`        Display name.

  `Default`         `boolean`             `false`           Initial state.

  `Callback`        `function(boolean)`   Empty function    Called with the new
                                                            state.

  `Risky`           `boolean`             `false`           Marks the control as a
                                                            risky action in the
                                                            control UI.

  `Option`          `boolean`             `false`           Enables the control's
                                                            option/configuration
                                                            affordance.

  `Flag`            `string` or `nil`     `nil`             Identifier used to
                                                            access and export the
                                                            control value.
  --------------------------------------------------------------------------------

### Slider

`Section:AddSlider(Config)`

``` lua
Section:AddSlider({
    Name = "Walk speed",
    Default = 16,
    Min = 0,
    Max = 100,
    Round = 0,
    Type = "",
    Flag = "WalkSpeed",
    Callback = function(value)
        print("Slider:", value)
    end
})
```

  -----------------------------------------------------------------------------
  Property          Type                 Default           Description
  ----------------- -------------------- ----------------- --------------------
  `Name`            `string`             `"Slider"`        Display name.

  `Default`         `number`             `50`              Initial value.

  `Min`             `number`             `0`               Minimum value.

  `Max`             `number`             `100`             Maximum value.

  `Round`           `number`             `0`               Decimal rounding
                                                           setting used by the
                                                           slider.

  `Type`            `string`             `""`              Optional
                                                           value-type/display
                                                           setting.

  `Callback`        `function(number)`   Empty function    Called with the
                                                           slider value.

  `Risky`           `boolean`            `false`           Risk marker for the
                                                           control.

  `Option`          `boolean`            `false`           Enables the option
                                                           affordance.

  `Flag`            `string` or `nil`    `nil`             Identifier for the
                                                           control value.
  -----------------------------------------------------------------------------

### Button

`Section:AddButton(Config)`

``` lua
Section:AddButton({
    Name = "Run action",
    Risky = false,
    Callback = function()
        print("Action executed")
    end
})
```

  -----------------------------------------------------------------------
  Property          Type              Default           Description
  ----------------- ----------------- ----------------- -----------------
  `Name`            `string`          `"Slider"`        Button label.
                                      (source default)  

  `Callback`        `function()`      Empty function    Called when the
                                                        button is
                                                        activated.

  `Risky`           `boolean`         `false`           Risk marker for
                                                        the control.
  -----------------------------------------------------------------------

### Color picker

`Section:AddColorPicker(Config)`

``` lua
Section:AddColorPicker({
    Name = "Accent color",
    Default = Color3.fromRGB(0, 162, 255),
    Transparency = 0,
    Flag = "AccentColor",
    Callback = function(color, transparency)
        print(color, transparency)
    end
})
```

  ---------------------------------------------------------------------------------------
  Property          Type              Default                           Description
  ----------------- ----------------- --------------------------------- -----------------
  `Name`            `string`          `"Color Picker"`                  Display name.

  `Default`         `Color3`          `Color3.fromRGB(255, 255, 255)`   Initial color.

  `Transparency`    `number`          `0`                               Initial
                                                                        transparency.

  `Callback`        `function(...)`   Empty function                    Called when the
                                                                        selected color
                                                                        changes.

  `Flag`            `string` or `nil` `nil`                             Identifier for
                                                                        the color value.

  `Option`          `boolean`         `false`                           Enables the
                                                                        option
                                                                        affordance.
  ---------------------------------------------------------------------------------------

The selected color is represented by a `Color3`; the picker also tracks
transparency. Check the callback values in your target build if your
script needs to depend on a particular callback signature.

### Dropdown

`Section:AddDropdown(Config)`

``` lua
Section:AddDropdown({
    Name = "Material",
    Values = {"Plastic", "Neon", "ForceField"},
    Default = "Plastic",
    Multi = false,
    AutoUpdate = true,
    Flag = "Material",
    Callback = function(value)
        print("Selected:", value)
    end
})
```

  -------------------------------------------------------------------------
  Property          Type                Default           Description
  ----------------- ------------------- ----------------- -----------------
  `Name`            `string`            `"Dropdown"`      Display name.

  `Values`          `{string}`          `{}`              Available
                                                          choices.

  `Default`         `string` or         `nil`             Initial
                    `{string}`                            selection.

  `Callback`        `function(value)`   Empty function    Called with the
                                                          selected value or
                                                          selection table.

  `Multi`           `boolean`           `false`           Allows multiple
                                                          selections when
                                                          enabled.

  `AutoUpdate`      `boolean`           `false`           Refreshes the
                                                          dropdown's data
                                                          when it is
                                                          opened.

  `Option`          `boolean`           `false`           Enables the
                                                          option
                                                          affordance.

  `Flag`            `string` or `nil`   `nil`             Identifier for
                                                          the selected
                                                          value.
  -------------------------------------------------------------------------

For a single-selection dropdown, the callback receives a string. For a
multi-selection dropdown, it receives a table representing the selected
choices.

### Player dropdown

`Section:AddPlayerDropdown(Config)` provides a player-oriented selector.

``` lua
Section:AddPlayerDropdown({
    Name = "Players",
    Default = {},
    Multi = true,
    AutoUpdate = true,
    Callback = function(selectedPlayers)
        print(selectedPlayers)
    end
})
```

The control uses player data and displays player names and avatar
thumbnails. Its configuration follows the dropdown pattern: `Name`,
`Default`, `Multi`, `AutoUpdate`, `Values`, and `Callback`. The callback
receives the selected player data. The source's player dropdown builds
its data from the current player list; verify the exact data shape in
your version before relying on individual fields.

### Keybind

`Section:AddKeybind(Config)`

``` lua
Section:AddKeybind({
    Name = "Toggle feature",
    Default = Enum.KeyCode.Q,
    Flag = "FeatureKey",
    Callback = function(key)
        print("Key changed:", key)
    end
})
```

  --------------------------------------------------------------------------
  Property          Type                 Default           Description
  ----------------- -------------------- ----------------- -----------------
  `Name`            `string`             `"Keybind"`       Display name.

  `Default`         `string` or          `nil`             Initial key.
                    `Enum.KeyCode`                         

  `Callback`        `function(string)`   Empty function    Called when the
                                                           assigned key
                                                           value is changed
                                                           through the
                                                           control.

  `Option`          `boolean`            `false`           Enables the
                                                           option
                                                           affordance.

  `Flag`            `string` or `nil`    `nil`             Identifier for
                                                           the key value.
  --------------------------------------------------------------------------

Click the key field to begin binding, then press a keyboard key or mouse
button. The keybind implementation also supports Toggle and Hold modes
in its keybind menu. For Toggle mode, a bound toggle switches state; for
Hold mode, it is enabled while the key is held and disabled on release.
Slider keybind support is also implemented internally.

### Text box

`Section:AddTextBox(Config)`

``` lua
Section:AddTextBox({
    Name = "Custom text",
    Default = "",
    Placeholder = "Type here...",
    Flag = "CustomText",
    Callback = function(text)
        print("Entered:", text)
    end
})
```

  ----------------------------------------------------------------------------
  Property          Type                 Default             Description
  ----------------- -------------------- ------------------- -----------------
  `Name`            `string`             `"TextBox"`         Display name.

  `Default`         `string`             `""`                Initial text.

  `Placeholder`     `string`             `"Enter text..."`   Placeholder text.

  `Callback`        `function(string)`   Empty function      Called with the
                                                             text value.

  `Flag`            `string` or `nil`    `nil`               Identifier for
                                                             the text value.
  ----------------------------------------------------------------------------

`AddTextBox` is implemented in the source even though it is not included
in the exported `Elements` type declaration.

------------------------------------------------------------------------

## Additional menu components

These methods are available on the menu object returned by
`Window:AddMenu`, rather than on a section's elements object.

### Preview

`Menu:AddPreview(Config)` creates an empty preview panel and returns its
inner frame. You can parent your own preview UI to that frame.

``` lua
local PreviewFrame = VisualTab:AddPreview({
    Name = "Preview",
    Position = "right",
    Height = 120
})

-- Add your own preview instances under PreviewFrame.
```

  -----------------------------------------------------------------------
  Property          Type              Default           Description
  ----------------- ----------------- ----------------- -----------------
  `Name`            `string`          `"PREVIEW"`       Panel title.

  `Position`        `string`          `"left"`          `"left"`,
                                                        `"center"`, or
                                                        `"right"`.

  `Height`          `number`          `0`               Additional
                                                        preview height.
  -----------------------------------------------------------------------

### List box

`Menu:AddListBox(Config)` creates a searchable list component.

``` lua
VisualTab:AddListBox({
    Name = "Available items",
    Position = "left",
    Height = 100,
    Values = {"Item A", "Item B", "Item C"},
    Default = {},
    Multi = true,
    Callback = function(values)
        print(values)
    end
})
```

  ---------------------------------------------------------------------------
  Property          Type                 Default            Description
  ----------------- -------------------- ------------------ -----------------
  `Name`            `string`             `"LIST BOX"`       List title.

  `Position`        `string`             `"left"`           Column placement.

  `Height`          `number`             `0`                Additional layout
                                                            height.

  `Values`          `{ValueBase}`        `{}`               Values shown in
                                                            the list.

  `Default`         `ValueBase` / table  Source-dependent   Initial
                                                            selection.

  `Multi`           `boolean`            `false`            Enables multiple
                                                            selection.

  `Flag`            `string` or `nil`    `nil`              Optional
                                                            identifier.

  `Option`          `boolean`            `false`            Optional option
                                                            affordance.

  `Callback`        `function(values)`   Empty function     Receives selected
                                                            values.
  ---------------------------------------------------------------------------

The exported type describes `Values` as `{ValueBase}`. Use the value
object format expected by the implementation in your current source
version.

### Image list

`Menu:AddImageList(Config)` creates a searchable list with images or
thumbnails.

``` lua
VisualTab:AddImageList({
    Name = "Image collection",
    Position = "right",
    Height = 100,
    Values = {},
    Multi = false,
    Thumb = "Asset",
    Callback = function(value)
        print(value)
    end
})
```

The source supports these configuration fields:

  -------------------------------------------------------------------------
  Property          Type                Default           Description
  ----------------- ------------------- ----------------- -----------------
  `Name`            `string`            `"LIST"`          List title.

  `Position`        `string`            `"left"`          Column placement.

  `Height`          `number`            `0`               Additional layout
                                                          height.

  `Values`          `table`             `{}`              Entries to
                                                          display.

  `Multi`           `boolean`           `false`           Enables multiple
                                                          selection.

  `Thumb`           `string`            `"Asset"`         Thumbnail/data
                                                          mode used by the
                                                          component.

  `Default`         `any`               `nil` or `{}` for Initial
                                        multi-select      selection.

  `Callback`        `function(value)`   Empty function    Receives the
                                                          selection.
  -------------------------------------------------------------------------

The exact entry schema is determined by the image-list implementation.
Inspect the source where your entries are constructed before assuming a
particular field layout.

------------------------------------------------------------------------

## Notifications

Create a notifier with `Fatality:CreateNotifier()`. A notifier is also
created automatically when a window is constructed and is available as
`Window.Notifier`.

``` lua
local Notifier = Fatality:CreateNotifier()

Notifier:Notify({
    Title = "Success",
    Content = "Your settings have been applied.",
    Duration = 4,
    Icon = "check"
})
```

  ------------------------------------------------------------------------
  Property          Type              Default            Description
  ----------------- ----------------- ------------------ -----------------
  `Title`           `string`          `"Notification"`   Notification
                                                         heading.

  `Content`         `string`          Empty content      Notification
                                                         message.

  `Duration`        `number`          `5`                Time before the
                                                         notification is
                                                         dismissed.

  `Icon`            `string` or asset `"settings"`       Lucide name,
                    reference                            numeric asset ID,
                                                         `rbxassetid://`
                                                         URI, HTTP(S) URL,
                                                         or `rbxthumb://`
                                                         URI.

  `Flag`            `string` or `nil` Not used by the    Reserved in the
                                      visible notifier   exported type.
                                      implementation     
  ------------------------------------------------------------------------

The notifier is cached: calling `CreateNotifier()` again returns the
cached notifier instance.

The source also exposes `Fatality:CreateEventNotifier()`, a separate
event-style notification interface. Its API is implemented
independently; inspect that function before using it because its
behavior and layout differ from `CreateNotifier()`.

------------------------------------------------------------------------

## Window methods

The object returned by `Fatality.new()` exposes the following methods
and fields:

  -----------------------------------------------------------------------
  Member                              Description
  ----------------------------------- -----------------------------------
  `Window:AddMenu(config)`            Adds a tab and returns its menu
                                      API.

  `Window:SetUsername(name)`          Changes the displayed profile name.
                                      Defaults to the local player's
                                      display name when passed no value.

  `Window:SetProfile(icon)`           Sets the profile image. Defaults to
                                      the local player's headshot
                                      thumbnail when passed no value.

  `Window:SetExpire(text)`            Updates the expiration text shown
                                      in the header.

  `Window:GetFlags()`                 Returns the window's
                                      flag-to-control table.

  `Window:GetFlagConfig()`            Builds a table containing
                                      serializable values from flagged
                                      controls, plus keybind and
                                      UI-position data.

  `Window:AddConfig()`                Opens/creates the built-in
                                      configuration interface and returns
                                      its response object.

  `Window:LoadConfig(config)`         Applies a configuration table to
                                      the window's controls and supported
                                      saved UI state.

  `Window:AddSave(callback)`          Connects a callback to the window's
                                      save button.

  `Window:AddInfo(callback)`          Connects a callback to the window's
                                      information button.

  `Window:GetButton()`                Creates and returns a separate
                                      button that toggles the window UI.

  `Window:SetVisible(boolean)`        Shows or hides the window.

  `Window.Notifier`                   Notifier object associated with the
                                      window.

  `Window.Menus`                      Array of menu records.

  `Window.MenuSelected`               Currently selected menu record.

  `Window.Toggle`                     Current visibility state.
  -----------------------------------------------------------------------

Example:

``` lua
Window:SetUsername("Guest")
Window:SetExpire("Lifetime")

local Flags = Window:GetFlags()
local CurrentConfig = Window:GetFlagConfig()

Window:SetVisible(false)
Window:SetVisible(true)
```

`AddSave` and `AddInfo` register callbacks; they do not automatically
serialize or display custom content. Your callback defines what happens
when the corresponding button is clicked.

------------------------------------------------------------------------

## Configuration and flags

Controls that accept a `Flag` can be accessed through the window's flag
table. Flags should be unique within a window.

``` lua
local Section = MainTab:AddSection({
    Name = "Settings",
    Position = "left"
})

Section:AddToggle({
    Name = "Enabled",
    Default = false,
    Flag = "Enabled",
    Callback = function(value)
        print(value)
    end
})

local Flags = Window:GetFlags()
local EnabledControl = Flags.EnabledToggle
```

The implementation appends a control-type suffix to several flag keys.
For example, a toggle with `Flag = "Enabled"` is stored using the key
`EnabledToggle`; dropdowns use `Dropdown`, color pickers use
`ColorPicker`, and keybinds use `Keybind`. Check `Window:GetFlags()` in
your build to confirm the exact key for a control.

Flag response objects expose methods such as `GetValue()` and
`SetValue(...)`; some controls also expose additional methods such as
`Rename(...)` or `SetData(...)`.

``` lua
local Flags = Window:GetFlags()

-- Example for a flagged toggle:
local ToggleControl = Flags.EnabledToggle

if ToggleControl then
    print(ToggleControl:GetValue())
    ToggleControl:SetValue(true)
end
```

`Window:GetFlagConfig()` exports current values in a structured table.
The source handles strings, booleans, numbers, enum items, colors, and
tables, and also includes supported keybind data and positions for the
watermark/keybind list.

### Built-in configuration interface

``` lua
local ConfigManager = Window:AddConfig()
```

`AddConfig()` creates the built-in configuration UI. The source includes
operations for refreshing the configuration list, loading, saving, and
deleting configuration files. These operations rely on the file APIs
available in the execution environment and the configuration directory
managed by the implementation.

To apply a configuration table directly:

``` lua
Window:LoadConfig(configTable)
```

The `configTable` must use the structure produced by the library's
configuration system. Do not pass an arbitrary table of control values
unless you have converted it to the expected flag/config format.

------------------------------------------------------------------------

## Loader

`Fatality:Loader(Config)` displays an animated full-screen intro and
then destroys its temporary GUI.

``` lua
Fatality:Loader({
    Name = "FATALITY",
    Duration = 3.5,
    Scale = 3
})
```

  -----------------------------------------------------------------------
  Property          Type              Default           Description
  ----------------- ----------------- ----------------- -----------------
  `Name`            `string`          `"FATALITY"`      Text displayed by
                                                        the loader.

  `Duration`        `number`          `3.5`             Loader display
                                                        duration used by
                                                        its animation
                                                        sequence.

  `Scale`           `number`          `3`               Text scale.
  -----------------------------------------------------------------------

The loader also creates a temporary blur effect in `Lighting` while it
is displayed.

------------------------------------------------------------------------

## Icons

The library includes a built-in `Fatality.Lucide` lookup table
containing Lucide-style icon names mapped to Roblox asset IDs.

Use icon names for menu and notification configuration:

``` lua
local Tab = Window:AddMenu({
    Name = "Visuals",
    Icon = "eye"
})

Window.Notifier:Notify({
    Title = "Visuals",
    Content = "Visual settings loaded.",
    Icon = "eye"
})
```

The menu icon is resolved through `Fatality:GetIcon(name)`. The source
also provides:

``` lua
Fatality:GetIcon("eye")
Fatality:SetIcon("custom-icon", "rbxassetid://123456789")
```

For notifications, `Icon` can be a known icon name, a numeric asset ID,
a numeric string, or a supported image URI.

The exact supported icon names are the keys in `Fatality.Lucide`. If a
name is not present, add it with `SetIcon` or use an asset URI where
supported.

------------------------------------------------------------------------

## Default theme colors

The library's default palette is defined in `Fatality.Colors`:

  Color key       Default RGB Purpose
  ----------- --------------- -------------------------
  `Black`        `16, 16, 16` Dark base surfaces.
  `Main`        `0, 162, 255` Accent color.
  `Header`       `21, 21, 21` Header surfaces.
  `Border`       `29, 29, 29` Borders and outlines.
  `Section`      `19, 19, 19` Section surfaces.
  `Element`      `24, 24, 24` Inner element surfaces.

The source includes `RegisterColorElement(colorType, element, property)`
and `UpdateColors(colorType, newColor)` to register and update tracked
UI colors.

``` lua
Fatality:UpdateColors("Main", Color3.fromRGB(255, 70, 120))
```

Use one of the existing color keys when updating a built-in color group.
The library updates registered elements belonging to that group.

------------------------------------------------------------------------

## API reference

### Main library

  -------------------------------------------------------------------------------
  API                                         Purpose
  ------------------------------------------- -----------------------------------
  `Fatality.new(windowConfig)`                Creates a window.

  `Fatality:Loader(loaderConfig)`             Displays the intro loader.

  `Fatality:CreateNotifier()`                 Gets the standard notifier.

  `Fatality:CreateEventNotifier()`            Gets the event-style notifier.

  `Fatality:GetIcon(name)`                    Resolves a registered icon name.

  `Fatality:SetIcon(name, asset)`             Registers or replaces an icon
                                              mapping.

  `Fatality:UpdateColors(colorType, color)`   Updates a registered color group.
  -------------------------------------------------------------------------------

### Menu object

  -----------------------------------------------------------------------
  API                                 Purpose
  ----------------------------------- -----------------------------------
  `Menu:AddSection(config)`           Adds a section and returns its
                                      controls API.

  `Menu:AddPreview(config)`           Adds a preview panel and returns
                                      its inner frame.

  `Menu:AddListBox(config)`           Adds a searchable list box.

  `Menu:AddImageList(config)`         Adds an image-based list.
  -----------------------------------------------------------------------

### Section elements object

  API                                   Purpose
  ------------------------------------- -------------------------
  `Section:AddToggle(config)`           Adds a toggle.
  `Section:AddSlider(config)`           Adds a slider.
  `Section:AddButton(config)`           Adds a button.
  `Section:AddColorPicker(config)`      Adds a color picker.
  `Section:AddDropdown(config)`         Adds a dropdown.
  `Section:AddPlayerDropdown(config)`   Adds a player selector.
  `Section:AddKeybind(config)`          Adds a keybind control.
  `Section:AddTextBox(config)`          Adds a text input.

------------------------------------------------------------------------

## Troubleshooting

### The window does not appear

-   Confirm that the script is running in a supported client
    environment.
-   Check the output for errors related to GUI parenting, `CoreGui`, or
    `gethui`.
-   Make sure the source was loaded as a complete module and that
    `Fatality.new()` is called.

### Configuration saving or loading does not work

-   Confirm that the runtime provides the file functions required by the
    configuration system.
-   Check whether the configuration folder exists and whether the
    runtime permits file writes.
-   In Studio, remember that the source's fallback file system is
    simulated with instances; it does not create normal files on disk.

### An icon is missing

-   Check that the icon name exists in `Fatality.Lucide`.
-   Register a custom mapping with `Fatality:SetIcon(name, assetId)`, or
    pass a supported image URI where applicable.

### A control is not found in `GetFlags()`

-   Confirm that the control has a `Flag`.
-   Check the control-type suffix used by the library, such as `Toggle`,
    `Slider`, `Dropdown`, `ColorPicker`, or `Keybind`.
-   Print the keys returned by `Window:GetFlags()` to inspect the actual
    registered names.

### Dropdown values do not refresh

-   Set `AutoUpdate = true` if the dropdown should refresh its data when
    opened.
-   For programmatic updates, use the response methods exposed by the
    returned control object where available, such as `SetData(...)`.

------------------------------------------------------------------------

## License

Fatality is marked as **MIT** in the source header. See the repository's
`LICENSE` file for the full license text.

------------------------------------------------------------------------

## Credits

Created by **4lpaca**.

Repository: https://github.com/4lpaca-pin/Fatality
