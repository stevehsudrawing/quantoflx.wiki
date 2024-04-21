> [!NOTE]
> This article is still under construction.

Quanto Flx comes with four pre-installed packages:
- [Quanto Flx Gadgets](#Quanto-Flx-Gadgets)
- [Quanto Flx Miscellaneous](#Quanto-Flx-Miscellaneous)
- [Quanto Flx Shortcuts](#Quanto-Flx-Shortcuts)
- [Quanto Flx System](#Quanto-Flx-System)

# Quanto Flx Gadgets

| Item | Item | Item | Item |
|:-:|:-:|:-:|:-:|
| [Calculator](#calculator) | [Calendar](#Calendar) | [Clock](#Clock) | [Desktop](#Desktop) |
| [Folder Viewer](#Folder-Viewer)| [Gallery](#Gallery) | [Media Control](#Media-Control)| [RSS](#RSS) |
| [Start](#Start) | [Search](#Search) | [Sticky Notes](#Sticky-Notes)| [To-Do List](#To-Do-List)|
| [Weather](#Weather) | [WorldClock](#WorldClock) | | |

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/ed75f1ae-64cf-4e28-b0cc-8ec40ce5f939">
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/a0ee902a-6053-4635-b358-336663ca8650">
  <img alt="Calculator Icon" src="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/ed75f1ae-64cf-4e28-b0cc-8ec40ce5f939" align="right" width="32" height="32">
</picture>

## Calculator

<picture>
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/388bbf5e-8d37-49db-a277-82e4a5df37dd">
 <source media="(prefers-color-scheme: dark)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/0ca7be2c-0929-4794-88cb-2d32b89d3b8f">
 <img alt="Calculator Demo" src="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/388bbf5e-8d37-49db-a277-82e4a5df37dd" align="right" width="256" height="160">
</picture>

A simple desktop calculator.

### Usage

Click the button to enter calculations into the calculator. Click "=" to display the operation result, and click "C" to clear the input content.

### Skin Settings

| Option | Type | Possible Values | Description |
|-|-|-|-|
| Sound | Check Box | OFF / ***ON*** | This option determines whether the button makes a sound when clicked. |

<picture>
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/7c56d114-7c76-474c-bbee-e54295b16e6c">
 <source media="(prefers-color-scheme: dark)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/61f816b2-1824-482d-b739-8b4a45626c38">
 <img alt="Calendar Icon" src="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/7c56d114-7c76-474c-bbee-e54295b16e6c" align="right" width="32" height="32">
</picture>

## Calendar

<picture>
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/629746af-fb48-47a3-84ce-0b9c9b25d892">
 <source media="(prefers-color-scheme: dark)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/791f4cea-17ec-4dbd-901e-c501176ab156">
 <img alt="Calendar Demo" src="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/629746af-fb48-47a3-84ce-0b9c9b25d892" align="right" width="192" height="128">
</picture>

Shows today's date or the calendar for the month.

### Usage

For 2x2 styles, there are no operations available.

For 4x4 style: Move the cursor to the highlighted date to view the holiday (if `Show Events` is turned on). Press `<` or slide the wheel up to switch to the previous month, and press `>` or slide the wheel down to switch to the next month. Press the year and month text above to switch to today's month.

### Skin Settings

| Option | Type | Possible Values | Description |
|-|-|-|-|
| Start on Monday | Check Box | ***OFF*** / ON | Use Monday as the first day of the week. |
| Show Events | Check Box | OFF / ***ON*** | If turned off, holidays will not be displayed in the monthly calendar. |

### Other Related Configuration Files

| Friendly File Name | Located in | Description |
|-|-|-|
| List of Events | QuantoFlx\\@Resources\\Config\\Language\\(Language)\\CalendarEvents.xml | You can find the correct way to edit it in the `Using Event Files` entry in [this document](https://smurfier.github.io/LuaCalendar/). |

<picture>
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/58fb4661-0eff-4909-aeac-93c45fee8ed0">
 <source media="(prefers-color-scheme: dark)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/76c5c53e-1ad3-4549-b6c1-64deb9da30a4">
 <img alt="Clock Icon" src="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/58fb4661-0eff-4909-aeac-93c45fee8ed0" align="right" width="32" height="32">
</picture>

## Clock

<picture>
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/2f948cab-3e35-447c-b0fb-7035151fac9d">
 <source media="(prefers-color-scheme: dark)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/51af7466-7fc6-4117-b5fb-d852e3624e48">
 <img alt="Clock Demo" src="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/2f948cab-3e35-447c-b0fb-7035151fac9d" align="right" width="192" height="192">
</picture>

Displays the current time in the form of a digital or skeuomorphic clock.

### Usage

There are no operations available.

### Skin Settings

| Option | Type | Possible Values | Description |
|-|-|-|-|
| String Align | Context Menu | - Left<br>- ***Center***<br>- Right | It's about the way the text is arranged. Only available in 2x1 and 4x2 styles. |
| Always Hide `Second` | Check Box | ***OFF*** / ON | If not enabled, seconds will only be hidden when Energy-Saving Mode is on. |
| Hide `AM/PM` | Check Box | ***OFF*** / ON | Only available in 2x2 and 4x4 styles. |
| Show Second Hand instead of a Circle | Check Box | ***OFF*** / ON | Comparison chart [here](https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/41e26623-bf63-4065-b635-b67e04de31e3). Only available in 2x2 and 4x4 styles. |
| Show Clock Face | Check Box | OFF / ***ON*** | Only available in 2x2 and 4x4 styles. |
| Number Type | Context Menu | - ***None***<br>- Western Arabic<br>- Roman<br>- Chinese Double Hour | Comparison chart [here](https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/42a0fa69-983a-498e-a21a-f0597de1cbe7). Only available in 4x4 style. |
| Display numbers elsewhere | Check Box | ***OFF*** / ON | Comparison chart [here](https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/42a0fa69-983a-498e-a21a-f0597de1cbe7). Only available in 4x4 style. |
| Text Position Offset (Horizontal/Vertical) | Numeric Value | Any number, 0 in default | If the numbers displayed on the skin are in the wrong position, you can try adjusting these values. Only available in 4x4 style. |

<picture>
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/628b55ba-d139-4641-9fbc-fbd3e0ee60ad">
 <source media="(prefers-color-scheme: dark)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/1b852d18-a843-4345-bd57-d76a05739ad6">
 <img alt="Desktop Icon" src="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/628b55ba-d139-4641-9fbc-fbd3e0ee60ad" align="right" width="32" height="32">
</picture>

## Desktop

<picture>
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/fb4eae09-55ec-4626-a458-cf21cfd002bb">
 <source media="(prefers-color-scheme: dark)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/2ade1f8a-eb3f-4074-82ba-903f12ac0b68">
 <img alt="Desktop Demo" src="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/fb4eae09-55ec-4626-a458-cf21cfd002bb" align="right" width="160" height="64">
</picture>

Click to show or hide skins on the desktop.

### Usage

Click to show or hide skins on the desktop.

Only available in `Customizable Size` style: Drag <picture><source media="(prefers-color-scheme: light)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/6a1db6e9-3ab4-4d9a-96d7-1bad7739864c"><source media="(prefers-color-scheme: dark)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/85c42004-45f3-4a27-9044-b89cc5c9cc0e"><img alt="Resize" src="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/6a1db6e9-3ab4-4d9a-96d7-1bad7739864c" width="16" height="16"></picture> in the lower right corner to resize.

### Skin Settings

| Option | Type | Possible Values | Description |
|-|-|-|-|
| Width | Numeric Value | 2 ~ 16, ***4*** | The custom width of this skin in `Customizable Size` style. |
| Height | Numeric Value | 2 ~ 16, ***2*** | The custom height of this skin in `Customizable Size` style. |
| Enable `Quick Resize` | Check Box | OFF / ***ON*** | If turned off, <picture><source media="(prefers-color-scheme: light)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/6a1db6e9-3ab4-4d9a-96d7-1bad7739864c"><source media="(prefers-color-scheme: dark)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/85c42004-45f3-4a27-9044-b89cc5c9cc0e"><img alt="Resize" src="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/6a1db6e9-3ab4-4d9a-96d7-1bad7739864c" width="16" height="16"></picture> will be hidden in `Customizable Size` style. |

<picture>
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/f569e4a5-7d4a-4eb3-99a8-f90fba895354">
 <source media="(prefers-color-scheme: dark)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/b3094278-3237-46c8-a490-da51bff54161">
 <img alt="Folder Viewer Icon" src="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/f569e4a5-7d4a-4eb3-99a8-f90fba895354" align="right" width="32" height="32">
</picture>

## Folder Viewer

<picture>
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/a0d5ad83-9e9b-47f0-a454-4bd932055a51">
 <source media="(prefers-color-scheme: dark)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/a3e9269b-809c-492b-a078-4edfe8144ccb">
 <img alt="Folder Viewer Demo" src="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/a0d5ad83-9e9b-47f0-a454-4bd932055a51" align="right" width="512" height="128">
</picture>

Displays the contents of a folder and can interact with files.

### Usage

This will only work if there are files in the selected folder.

Left-click the icon or name of the file to open it, and right-click to open the menu for operating the file.

When the quantity of files in the folder exceeds the capacity of this panel, you can use the mouse wheel to browse.

Drag <picture><source media="(prefers-color-scheme: light)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/6a1db6e9-3ab4-4d9a-96d7-1bad7739864c"><source media="(prefers-color-scheme: dark)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/85c42004-45f3-4a27-9044-b89cc5c9cc0e"><img alt="Resize" src="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/6a1db6e9-3ab4-4d9a-96d7-1bad7739864c" width="16" height="16"></picture> in the lower right corner to resize.

### Skin Settings

| Option | Type | Possible Values | Description |
|-|-|-|-|
| Path | Text Value | A local path, ***Desktop*** | Select a folder you want to display. |
| Title | Text Value | Any text, ***`[Ms.DftTte]`, the name of this folder*** | You can customize the title of this skin. |
| Quantity | Numeric Value | 4 ~ 32, ***6*** | Defines the capacity of this skin. This will determine the size of it. |
| Dynamic Quantity | Check Box | ***OFF*** / ON | If enabled, this skin will change its size based on the quantity of files in the folder. |
| Hide Extensions | Check Box | OFF / ***ON*** | If turned off, files will show their full name. |
| `Extra Large` Icon Size | Check Box | ***OFF*** / ON | If enabled, the skin will attempt to obtain a higher resolution icon for the file. This will cause icons that only have low resolution to display abnormally. |
| Show `..` Folder | Check Box | ***OFF*** / ON | The `..` folder represents the previous folder. |
| Scaling | Numeric Value | 1 ~ 4, ***2*** | It's only available in `Icons` styles. |

<picture>
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/f8fead4b-bde7-4c76-8d4e-7f536845345e">
 <source media="(prefers-color-scheme: dark)"  srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/2e2b60e9-14cf-478a-b1e5-28fabc782ea7">
 <img alt="Gallery Icon" src="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/f8fead4b-bde7-4c76-8d4e-7f536845345e" align="right" width="32" height="32">
</picture>

## Gallery
### Usage
### Skin Settings
## Media Control
### Usage
### Skin Settings
## RSS
### Usage
### Skin Settings
## Search
### Usage
### Skin Settings
## Start
### Usage
### Skin Settings
## Sticky Notes
### Usage
### Skin Settings
## To-Do List
### Usage
### Skin Settings
## Weather
### Usage
#### What's OpenWeatherMap API key and Why?
#### How to get a API key and use it?
### Skin Settings
## World Clock
### Usage
### Skin Settings
# Quanto Flx Miscellaneous
## Background
### Usage
### Skin Settings
## Control Bar
### Usage
### Skin Settings
## Customizable Image Skins
### Usage
### Skin Settings
## Digital Clock
### Usage
### Skin Settings
## Ruler
### Usage
### Skin Settings
## Skeuomorphic Clock
### Usage
### Skin Settings
## Text Options
### Usage
### Skin Settings
## Visualizer
### Usage
### Skin Settings
# Quanto Flx Shortcuts
## Shortcuts
### Usage
### Skin Settings
## Shortcut Groups
### Usage
### Skin Settings
# Quanto Flx System
## Performance Monitors
### Usage
### Configuration
#### For HWiNFO users
#### For AIDA users
#### Skin Settings and Configurations for HWiNFO/AIDA
#### Customize one
## Recycle Bin
### Usage
### Skin Settings
## Screen Brightness
### Usage
### Skin Settings
## Volume
### Usage
### Skin Settings