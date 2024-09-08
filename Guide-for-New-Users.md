# Content

- [Install Rainmeter & Quanto Flx](#install-rainmeter--quanto-flx)
  - [If it fails to initialize the default layout](#if-it-fails-to-initialize-the-default-layout)
  - [If the Rainmeter skins appear blurry on your device](#if-the-rainmeter-skins-appear-blurry-on-your-device)
- [Use Quanto Flx](#use-quanto-flx)
  - [Skins](#skins)
  - [Skin Settings](#skin-settings)
  - [Quanto Flx Manager](#quanto-flx-manager)
    - [Skin List of Package](#skin-list-of-package)
    - [Settings](#settings)
    - [Backup & Restore](#backup--restore)
  - [Something you should know](#something-you-should-know)

# Install Rainmeter & Quanto Flx

<picture>
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/user-attachments/assets/f6ba712f-def5-4076-a59b-11e565165581">
 <source media="(prefers-color-scheme: dark)"  srcset="https://github.com/user-attachments/assets/f6ba712f-def5-4076-a59b-11e565165581">
 <img alt="Rainmeter Icon" src="https://github.com/user-attachments/assets/f6ba712f-def5-4076-a59b-11e565165581" align="right" width="64" height="64">
</picture>

1. Go to [Rainmeter Offcial Website](https://rainmeter.net), then click "Download". Follow the instructions to install.

2. Back here and [download the latest release](/SteveHsuDrawing/quantoflx/releases).

3. Run it, and click "Install". Follow the wizard to initialize Quanto Flx.

## If it fails to initialize the default layout

If Rainmeter ***becomes unresponsive for a long time or quits unexpectedly*** when the layout was applied, try *restarting Rainmeter* first.

If you are ***unable to launch Rainmeter*** because the default layout is applied, *hold down Ctrl* while trying to open Rainmeter, which will cause Rainmeter to use the safe layout. Then start Rainmeter Manager, open the "Layouts" page and try to load the `QuantoFlx` layout.

If you really ***can't load the `QuantoFlx` layout***, please launch Rainmeter as above, start Rainmeter Manager, open the "Skin" page, load the `QuantoFlx\Package\~!Settings\Main\Main.ini` skin, and add skins through Quanto Flx Manager. When adding skins, be careful about which skins will cause your Rainmeter to stop working. If you find such a skin, please mention it in [Issues](/SteveHsuDrawing/quantoflx/issues) immediately.

## If the Rainmeter skins appear blurry on your device

<div align="center"><img width="750" alt="High DPI Sample" src="https://github.com/user-attachments/assets/e96f5d1d-fcd6-490d-8110-ce808c43086e"></div>

This is because Rainmeter will be forcibly enlarged on high DPI screens. Please follow the steps below to turn off the forced enlargement feature:

1. Find the executable program/shortcut of Rainmeter.

2. Right-click it, and select "Properties".

3. Select "Compatibility" page.

4.1. For Windows 10/11 users: click "Change High DPI Settings", check "Override high DPI scaling behavior", and change "Scaling performed by" to "Application".

4.2. For Windows 7/8/8.1 users: check "Disable display scaling on high DPI settings".

4. Confirm all and restart Rainmeter process.

Quanto Flx provides "Scaling" function in the "Appearance - 2" page of "Global Settings", where you can set it to an appropriate size.

# Use Quanto Flx

## Skins

<picture>
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/user-attachments/assets/74436945-249d-4a5f-b527-36966f24f725">
 <source media="(prefers-color-scheme: dark)"  srcset="https://github.com/user-attachments/assets/999c1e17-153a-4945-9290-918231389517">
 <img alt="Demo" src="https://github.com/user-attachments/assets/74436945-249d-4a5f-b527-36966f24f725" align="right" width="304" height="304">
</picture>

**Quanto Flx's "skin"** may have many forms, such as panels that follow a certain size and other components without background.

When your cursor is pointing to a skin:

Hold down the left button and drag to move it. To batch move skins, hold Ctrl+Alt to select skins on screen and drag.

Middle-click to switch its scale/style (if available). Many skins have alternative scales/styles.

Right-click to display the context menu. The context menu generally complements the usage of the skin and is the entry point to the Skin Settings, which is an important part of understanding the usage of the skin and customizing it. Hold Ctrl and right-click to open the Rainmeter skin generic context menu, ignoring the state (includes "Click through").

| Context Menu Option | Description |
|-|-|
| Skin Settings | Open its skin settings |
| Manage Quanto Flx | Open Quanto Flx Manager |
| Help | See the corresponding tips in the Quanto Flx Wiki, or the tips page given by the package author |
| Variants... | View the list of styles available for this skin |
| Refresh | Refresh this skin instantly |
| Unload | Unload/Close this skin instantly |
| More... | Switch to Rainmeter skin generic context menu |

## Skin Settings

<picture>
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/user-attachments/assets/aa42051a-33e4-4142-b589-e698b7901482">
 <source media="(prefers-color-scheme: dark)"  srcset="https://github.com/user-attachments/assets/e1184af0-af17-4645-9a03-c4601285cb00">
 <img alt="Skin Settings Demo" src="https://github.com/user-attachments/assets/aa42051a-33e4-4142-b589-e698b7901482" align="right" width="128" height="128">
</picture>

Open **Skin Settings** to set various parameters of the skin. There are 3 common setting options:

| Option | Description |
|-|-|
| Gradient Background | Enabling this feature will allow you to set the background of this skin to any solid color or gradient. |
| Combination | Enabling this feature can help keep your layout from looking too loose and more organized. It should be noted that this will *only make visual changes*, it does not actually form a "skin group", and you still need to hold down Ctrl+Alt to move skins in batches. |
| Opacity | You can adjust the opacity of each skin individually. Adjusting this option may have different effects on different skins, such as changing the opacity of the background for the panel, while adjusting other skins without a background will change the overall opacity. |

## Quanto Flx Manager

<picture>
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/user-attachments/assets/823e8d7c-a0dd-4174-ade0-140aef1ec182">
 <source media="(prefers-color-scheme: dark)"  srcset="https://github.com/user-attachments/assets/b7d58bfb-aad6-43cc-9b2b-29cac28e1750">
 <img alt="Quanto Flx Manager Demo" src="https://github.com/user-attachments/assets/823e8d7c-a0dd-4174-ade0-140aef1ec182" align="right" width="288" height="288">
</picture>

When you need to add skins, modify settings, or enable features, you can open the **Quanto Flx Manager**, which is the control center of Quanto Flx, through the context menu of every skin or by clicking the "gear" icon on the "Control Bar".

The vertically arranged buttons on the left side of the interface are the Package list, and the horizontally arranged buttons above are the function list. Quanto Flx Manager provides the information of installed Packages, including the skin list and the global settings of the skin in the Package, and the global settings of Quanto Flx.

### Skin List of Package

Each Package provides **a skin list** for adding skins to your desktop.

Left-click the candidate box to the right of the option to expand the context menu of all sizes/styles of the selected skin, then make further selections to load it to the desktop; right-click to unload it from the desktop. Can't find the selected skin on the desktop? click "↗" to move it to the upper right corner of the Quanto Flx Manager window.

Some skins have multiple clones, click ">" to view them. The method for adding them is the same as above.

### Settings

Not satisfied with the preset appearance provided? You can adjust them through **[Global Settings](/SteveHsuDrawing/quantoflx/wiki/Manual-of-Global-Settings-and-Functions)**. Global settings provide you with settings for language, appearance, and some additional features, and **appearance settings** provide you with global color settings as well as pixel-level detail settings. It also provide some **additional automation features** and some **practical features**, such as touch screen mode, style clipboard, etc.

Some packages may also provide **global settings for its skins**.

Don't forget to refresh all skins after adjusting the settings (click the "Refresh" button at the top of the interface)!

### Backup & Restore

Worried about losing your settings due to Quanto Flx updates or other mishaps? **Back them up**!  Most packages provide a **"Backup and Restore" page** to quickly back up or restore your settings. With just a few simple steps, you can back up or restore all skin settings. You may need to set the backup directory in "Global Settings" first.

Please note that not all packages can restore all skin settings from an older backup. But despite it, Quanto Flx will provide you with **the function of "checking" the settings** file for manual comparison settings.

[Learn more about it.](/SteveHsuDrawing/quantoflx/wiki/Manual-of-Global-Settings-and-Functions#backup--restore-function)

## Something you should know

Quanto Flx **has always been a desktop customization tool** based on **Rainmeter**, not a Windows Explorer replacement. It does not have the function of managing windows, nor does it change the global visual style of Windows.

It's **supposed to work with Windows Explorer**, and the most you need to do is *hide the desktop icons* (via the context menu that appears when you right-click the empty area of the desktop) instead of closing Explorer.