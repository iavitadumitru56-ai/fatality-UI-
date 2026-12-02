Here is the complete, professional English documentation formatted specifically
for a GitHub README.md.

# ⚡ Fatality-Dark UI Library

A modern, optimized, and feature-rich UI library for Roblox scripts, heavily inspired by the aesthetic of **Neverlose** and **Fatality**.

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Roblox](https://img.shields.io/badge/Roblox-Engine-red.svg)
![Version](https://img.shields.io/badge/Version-1.6-purple.svg)

---

## 🌟 Key Features

- 🎨 **Neverlose / Fatality Dark Aesthetic:** Sleek dark interface, subtle neon accents, crisp borders, and clean gradients.
- ⚙️ **Built-in Configuration System:** Save, load, overwrite, delete, and manage multiple `.json` configs directly using exploit filesystem APIs (`writefile`, `readfile`, `isfolder`, etc.).
- 🔍 **Interactive Search:** Global search across all tabs, sections, and controls with direct teleportation to the element's location.
- 🎯 **Right-Click Element Keybinding:** Right-click on controls (Toggles, Sliders, Buttons) to attach keybinds supporting `Hold` and `Toggle` modes, as well as mouse buttons (`M1`, `M2`, `M3`).
- 📋 **Watermark & Keybind Overlay:** Built-in floating panels displaying real-time FPS, Ping, Memory usage, place info, and active keybind states.
- 🖼️ **Hundreds of Lucide Icons:** Extensive icon catalog included out of the box with fallback support for asset IDs.
- 🐈 **Animated Mascot:** Dynamic sprite-sheet mascot running animations smoothly atop the main window.
- 📱 **Cross-Platform:** Full compatibility with mobile devices, touch controls, and desktop input.

---

## 📦 Quick Start

```lua
local Fatality = loadstring(game:HttpGet("https://raw.githubusercontent.com/4lpaca-pin/Fatality/main/source.lua"))()

-- (Optional) Intro Loader animation
Fatality:Loader({
    Name = "FATALITY",
    Duration = 2.5,
    Scale = 3
})

-- Create the main window
local Window = Fatality.new({
    Name = "FATALITY",
    Scale = UDim2.new(0, 750, 0, 500),
    Keybind = "Insert", -- Toggle Key (string or Enum.KeyCode)
    Expire = "never"   -- Subscription status display
})

-- Create a Tab
local Tab = Window:AddMenu({
    Name = "Aimbot",
    Icon = "target", -- Lucide icon name or rbxassetid://
    AutoFill = false
})

-- Create a Section
local Section = Tab:AddSection({
    Name = "Main Settings",
    Position = "left", -- "left" | "center" | "right"
    Height = 0
})

-- Add Elements
Section:AddToggle({
    Name = "Enabled",
    Default = false,
    Callback = function(state)
        print("Aimbot state:", state)
    end
})

Section:AddSlider({
    Name = "FOV Radius",
    Min = 0,
    Max = 360,
    Default = 90,
    Round = 0,
    Type = "°",
    Callback = function(val)
        print("FOV:", val)
    end
})

📖 API Reference

1. Fatality:Loader(Config)

Displays an animated intro screen with background blur and scaling typography.

| Parameter  | Type     | Default      | Description                            |
| :--------- | :------- | :----------- | :------------------------------------- |
| `Name`     | `string` | `"FATALITY"` | Text shown during the load sequence    |
| `Duration` | `number` | `3.5`        | How long the loader plays (in seconds) |
| `Scale`    | `number` | `3`          | Font scale multiplier                  |

2. Fatality.new(Config)

Initializes the main window and launches the Watermark, Keybind List, and bottom
control bar.

local Window = Fatality.new({
    Name = "FATALITY",
    Scale = UDim2.new(0, 750, 0, 500),
    Keybind = Enum.KeyCode.Insert, -- Enum.KeyCode or string ("Insert", "MouseRight", etc.)
    Expire = "Lifetime"
})

Window Methods:

  - Window:SetVisible(bool) — Manually toggle menu visibility.
  - Window:SetUsername(name) — Overrides the username in the top header.
  - Window:SetProfile(rbxassetid) — Sets custom avatar image thumbnail.
  - Window:SetExpire(str) — Updates the subscription expiration badge.
  - Window:AddConfig() — Attaches the Config Manager window toggle to the bottom
    bar.
  - Window:AddSave(callback) — Binds an action to the bottom-bar floppy disk
    icon.
  - Window:AddInfo(callback) — Binds an action to the bottom-bar info icon.
  - Window:GetButton() — Returns a mobile/backpack quick-toggle button.

3. Tabs: Window:AddMenu(Config)

local Tab = Window:AddMenu({
    Name = "Ragebot",
    Icon = "flame",     -- Icon name from Fatality.Lucide or asset string
    AutoFill = false    -- Automatically stretch vertical flex layout
})

Each Tab contains 3 layout columns: "left", "center", and "right".

4. Layout Containers

4.1. Section: Tab:AddSection(Config)

Groups controls inside a structured box.

local Section = Tab:AddSection({
    Name = "Combat",
    Position = "left", -- "left" | "center" | "right"
    Height = 0        -- Additional padding height
})

4.2. Preview Window: Tab:AddPreview(Config)

Returns an empty interactive Frame to render ViewportFrames, 3D character
previews, or custom GUI elements.

local PreviewFrame = Tab:AddPreview({
    Name = "Character Preview",
    Position = "right",
    Height = 120
})

4.3. ListBox: Tab:AddListBox(Config)

A scrollable, searchable list of string items.

local ListBox = Tab:AddListBox({
    Name = "Weapon Profiles",
    Position = "center",
    Values = {"Rifle", "Pistol", "Shotgun", "Sniper"},
    Default = "Rifle",
    Multi = false, -- Set to true for multi-selection
    Callback = function(selected)
        print("Selected:", selected)
    end
})

4.4. Image List: Tab:AddImageList(Config)

Card-based list with search and avatar/asset thumbnail rendering.

local ImageList = Tab:AddImageList({
    Name = "Players List",
    Position = "right",
    Thumb = "AvatarHeadShot", -- "AvatarHeadShot" | "Asset"
    Values = {
        { name = "Player1", display = "ProGamer", id = 1234567 },
        { name = "Player2", display = "Admin", id = 7654321 }
    },
    Default = "Player1",
    Callback = function(target)
        print("Selected player:", target)
    end
})

5. UI Controls (Elements)

All controls must be added to a Section.

💡 Tip: Right-clicking on Toggles, Sliders, or Buttons opens the interactive
Keybinding Menu.

5.1. Toggle

local MyToggle = Section:AddToggle({
    Name = "Silent Aim",
    Default = false,
    Risky = false,      -- Highlights label in warning orange
    Option = true,      -- Appends a gear icon on the right for sub-menus
    Flag = "SilentAim", -- Identifier for the config manager
    Callback = function(state)
        print("Toggle changed:", state)
    end
})

-- If Option = true, you can attach nested sub-elements:
local SubMenu = MyToggle.Option
SubMenu:AddSlider({ Name = "Hit Chance", Min = 0, Max = 100, Default = 100 })

5.2. Slider

local MySlider = Section:AddSlider({
    Name = "Speed",
    Min = 16,
    Max = 150,
    Default = 24,
    Round = 0,          -- Decimal rounding precision
    Type = " studs",    -- Unit suffix
    Flag = "SpeedVal",
    Option = false,
    Callback = function(value)
        print("Slider value:", value)
    end
})

5.3. Button

Section:AddButton({
    Name = "Kill Character",
    Risky = true,
    Callback = function()
        game.Players.LocalPlayer.Character:BreakJoints()
    end
})

5.4. ColorPicker

Supports full HSV tuning, hex-input, copying/pasting, and alpha transparency.

Section:AddColorPicker({
    Name = "Chams Color",
    Default = Color3.fromRGB(0, 162, 255),
    Transparency = 0, -- 0 to 1
    Flag = "ChamsCol",
    Callback = function(color, transparency)
        print("Color:", color, "Alpha:", transparency)
    end
})

5.5. Dropdown

local MyDropdown = Section:AddDropdown({
    Name = "Target Hitbox",
    Values = {"Head", "Torso", "Arms", "Legs"},
    Default = "Head",
    Multi = false,       -- Set true for dictionary selection table
    AutoUpdate = false,
    Flag = "Hitbox",
    Callback = function(val)
        print("Hitbox:", val)
    end
})

-- Dynamic updates:
MyDropdown:SetData({"Head", "Neck", "Pelvis"})

5.6. PlayerDropdown

Specialized dropdown featuring player avatars and Roblox user handles.

Section:AddPlayerDropdown({
    Name = "Prioritize Player",
    Values = {
        { name = "Player1", display = "Friend", id = 123456 },
        { name = "Player2", display = "Target", id = 654321 }
    },
    Default = "Player1",
    Multi = false,
    Callback = function(selected)
        print("Selected:", selected)
    end
})

5.7. Keybind

Standalone keybind button supporting Keyboard keys and Mouse inputs.

Section:AddKeybind({
    Name = "Fly Keybind",
    Default = Enum.KeyCode.X,
    Flag = "FlyKey",
    Callback = function(keyName)
        print("Keybind triggered:", keyName)
    end
})

5.8. TextBox

Section:AddTextBox({
    Name = "Custom Clan Tag",
    Placeholder = "Enter tag...",
    Default = "",
    Flag = "ClanTag",
    Callback = function(text)
        print("Input:", text)
    end
})

6. Notifications

6.1. Standard Notification (Top Right)

Ideal for system, script, or configuration notices.

Fatality:CreateNotifier():Notify({
    Title = "Configuration",
    Content = "Settings successfully applied.",
    Duration = 4,
    Icon = "check" -- Lucide icon name or rbxassetid://
})

6.2. Event Notification (Center Screen)

Compact horizontal badges; perfect for combat events, kill logs, or state
warnings.

Fatality:CreateEventNotifier():Notify({
    Title = "Hit player 'Noob123' for 45 HP",
    Duration = 3,
    Icon = "shield-alert"
})

7. Runtime Theme Customization

You can change any theme palette group live at runtime:

-- Change the primary accent color across the entire library
Fatality:UpdateColors("Main", Color3.fromRGB(255, 65, 65)) -- Red accent

-- Available theme categories:
-- "Main", "Black", "Header", "Border", "Section", "Element"

💾 Flags & Config System

When an element has a Flag property, it is registered inside the window's flag
manager:

⚠️ Note: The library appends a type suffix automatically ("Toggle", "Slider",
"Dropdown", "ColorPicker", "Keybind", "ListBox", "ImageList").

local Flags = Window:GetFlags()

-- Access element controller by flag name + type:
Flags["SilentAimToggle"]:SetValue(true)
Flags["SpeedValSlider"]:SetValue(50)

-- Read stored values directly:
local state = Flags["SilentAimToggle"]:GetValue()

📜 License

This project is licensed under the MIT License. See the LICENSE file for
details.

