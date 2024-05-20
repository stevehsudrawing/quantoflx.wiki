> [!TIP]
> Use a widescreen device such as a computer or tablet for better readability.

# Content

* [Overview](#Overview)
* [Shortcut Wizard](#Shortcut-Wizard)
* [Shortcut Group and Auto-Hide Function](#Shortcut-Group-and-Auto-Hide-Function)

# Overview

<picture>
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/516c96c0-6e0d-406d-a06f-84bdfb4ce192">
 <source media="(prefers-color-scheme: dark)"  srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/649eb9f3-544c-4014-a794-ce8b3b535461">
 <img alt="Shortcut Demo" src="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/516c96c0-6e0d-406d-a06f-84bdfb4ce192" align="right" width="128" height="160">
</picture>

Similar to the Shortcuts on the desktop, in Quanto Flx, these shortcuts are designed in the form of tiles.

This package comes with 130 preset shortcuts and up to 240 custom shortcuts can be set.

<picture>
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/51856ed9-3192-4f60-9d4d-af693151eb03">
 <source media="(prefers-color-scheme: dark)"  srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/1efe80ad-8c52-4821-b287-a457c9e04f39">
 <img alt="Shortcut Overview" src="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/51856ed9-3192-4f60-9d4d-af693151eb03" width="540" height="288">
</picture>

## Usage

There are four sizes of shortcut: 1x1, 2x2, 4x1, and 4x2. Click to open its target you set.

## Skin Settings

### Options that can be set in `Skin Settings`

| Option | Type | Possible Values | Default | Description |
|-|-|-|-|-|
| Scaling | Floating-Point Number | [1,16] | 1 | It only works in 2x2 and 4x2 sizes. |
| Belongs to Group... | Selection | `01` `02` `03` `04` `05` `06` `07` `08` `09` `10` `11` `12` `13` `14` `15` `16` | `01` | See [this](#Shortcut-Group-and-Auto-Hide-Function) for the purpose of this option. |
| Auto-Hide | Boolean Value | True or False | False | See [this](#Shortcut-Group-and-Auto-Hide-Function) for the purpose of this option. |

### Modifiable Internal Variables

The following settings need to be set using the [Shortcut Wizard](#Shortcut-Wizard). The Default Value referred to below refers to the default value of the custom shortcut.

| Variable Name | Friendly Name | Type | Possible Values | Default | Description |
|-|-|-|-|-|-|
| `StCt.Nm` | Name of the Shortcut | String Value | Any text | `#SrCtNm.9000#` | - |
| `StCt.Tg` | Target of the Shortcut | String Value | Any path, e.g. local path, Intrnet link | (Empty) | - |
| `StCt.Im.Cl` | Colored Part of the Icon | String Value | The path of a local image | `#ROOTCONFIGPATH#Package\QuantoFlx.Shortcuts\@\Image\Icons_0\9000.png` | - |
| `StCt.Im.Mn` | Monochrome Part of the Icon (Advanced) | String Value | The path of a local image | `#@#Image\Null.png` | Monochrome icons are colored with the foreground color, which overlays the colored icon. |
| `StCt.2x2.UIII` | Show Large Icon instead of Small Icon (2x2) (Advanced) | Boolean Value | True or False | False | - |
| `StCt.2x2.Im.Cl` | Colored Part of the Large Icon (2x2) (Advanced) | String Value | The path of a local image | `#@#Image\Null.png` | - |
| `StCt.2x2.Im.Mn` | Monochrome Part of the Large Icon (2x2) (Advanced) | String Value | The path of a local image | `#@#Image\Null.png` | - |
| `StCt.4x2.UIII` | Show Banner instead of Icon (4x2) (Advanced) | Boolean Value | True or False | False | - |
| `StCt.4x2.Im.Cl` | Colored Part of the Banner (4x2) (Advanced) | String Value | The path of a local image | `#@#Image\Null.png` | - |
| `StCt.4x2.Im.Mn` | Monochrome Part of the Banner (4x2) (Advanced) | String Value | The path of a local image | `#@#Image\Null.png` | - |

# Shortcut Wizard

<picture>
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/7d3d3185-5f04-4190-b075-631dc8df9104">
 <source media="(prefers-color-scheme: dark)"  srcset="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/dc6fe1d4-dafa-4f0e-a3d8-2d79cf356841">
 <img alt="Wizard Demo" src="https://github.com/SteveHsuDrawing/quantoflx/assets/122773837/7d3d3185-5f04-4190-b075-631dc8df9104" align="right" width="304" height="304">
</picture>

Use the Shortcut Wizard to quickly and intuitively set up a shortcut.

## Usage

### Modify default shortcuts

### Create/Modify custom shortcuts

# Shortcut Group and Auto-Hide Function