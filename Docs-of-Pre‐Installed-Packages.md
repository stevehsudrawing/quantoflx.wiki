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
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/e84c7b75-7a98-4bfc-ae50-05b28fec938d">
 <source media="(prefers-color-scheme: dark)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/0ca7be2c-0929-4794-88cb-2d32b89d3b8f">
 <img alt="Calculator Demo" src="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/e84c7b75-7a98-4bfc-ae50-05b28fec938d" align="right" width="256" height="160">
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
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/43ca7ace-c7cd-4ad9-b8de-6e108ce2ed36">
 <source media="(prefers-color-scheme: dark)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/791f4cea-17ec-4dbd-901e-c501176ab156">
 <img alt="Calendar Demo" src="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/43ca7ace-c7cd-4ad9-b8de-6e108ce2ed36" align="right" width="192" height="128">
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
| Edit the list of events | - | - | Click to open the event file. You can find the correct way to edit it in the `Using Event Files` entry in [this document](https://smurfier.github.io/LuaCalendar/). |

<picture>
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/58fb4661-0eff-4909-aeac-93c45fee8ed0">
 <source media="(prefers-color-scheme: dark)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/76c5c53e-1ad3-4549-b6c1-64deb9da30a4">
 <img alt="Clock Icon" src="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/58fb4661-0eff-4909-aeac-93c45fee8ed0" align="right" width="32" height="32">
</picture>

## Clock

<picture>
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/bfd2190e-b7a5-4780-8c8c-ff9eff218cfc">
 <source media="(prefers-color-scheme: dark)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/51af7466-7fc6-4117-b5fb-d852e3624e48">
 <img alt="Clock Demo" src="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/bfd2190e-b7a5-4780-8c8c-ff9eff218cfc" align="right" width="192" height="192">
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
| Show Second Hand instead of a Circle | Check Box | ***OFF*** / ON | Comparison chart [here](https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/41e26623-bf63-4065-b635-b67e04de31e3). Only available in 2x1 and 4x2 styles. |
| Show Clock Face | Check Box | OFF / ***ON*** | Only available in 2x2 and 4x4 styles. |
| Number Type | Context Menu | - ***None***<br>- Western Arabic<br>- Roman<br>- Chinese Double Hour | Comparison chart [here](https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/42a0fa69-983a-498e-a21a-f0597de1cbe7). Only available in 4x4 styles. |
| Display numbers elsewhere | Check Box | ***OFF*** / ON | Comparison chart [here](https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/42a0fa69-983a-498e-a21a-f0597de1cbe7). Only available in 4x4 styles. |
| Text Position Offset (Horizontal/Vertical) | Numeric Value | Any number, 0 in default | If the numbers displayed on the skin are in the wrong position, you can try adjusting these values. Only available in 4x4 styles. |

## Desktop
### Usage
### Skin Settings
## Folder Viewer
### Usage
### Skin Settings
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