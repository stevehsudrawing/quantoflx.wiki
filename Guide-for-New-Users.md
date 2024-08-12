# Content

- [Install Rainmeter & Quanto Flx](#install-rainmeter--quanto-flx)
  - [If it fails to initialize the default layout](#if-it-fails-to-initialize-the-default-layout)
  - [If the Rainmeter skins appear blurry on your device](#if-the-rainmeter-skins-appear-blurry-on-your-device)
- [Use Quanto Flx](#use-quanto-flx)
  - [Skins](#skins)
  - [Skin Settings](#skin-settings)
  - [Quanto Flx Manager](#quanto-flx-manager)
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

Quanto Flx's "skin" may have many forms, such as panels that follow a certain size and other components without background.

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

Open Skin Settings to set various parameters of the skin. There are two common setting options:

| Option | Description |
|-|-|
| Gradient Background | Enabling this feature will allow you to set the background of this skin to any solid color or gradient. |
| Combination | Enabling this feature can help keep your layout from looking too loose and more organized. It should be noted that this will *only make visual changes*, it does not actually form a "skin group", and you still need to hold down Ctrl+Alt to move skins in batches. |

## Quanto Flx Manager

<picture>
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/user-attachments/assets/823e8d7c-a0dd-4174-ade0-140aef1ec182">
 <source media="(prefers-color-scheme: dark)"  srcset="https://github.com/user-attachments/assets/b7d58bfb-aad6-43cc-9b2b-29cac28e1750">
 <img alt="Quanto Flx Manager Demo" src="https://github.com/user-attachments/assets/823e8d7c-a0dd-4174-ade0-140aef1ec182" align="right" width="288" height="288">
</picture>

You can open the Quanto Flx Manager, which is the control center of Quanto Flx, through the context menu or by clicking the "gear" icon on the "Control Bar". Quanto Flx Manager provides the information of installed Packages, including the skin list and the global settings of the skin in the Package. The left side is the Package list, and the upper is the function entrance.

## Something you should know

Quanto Flx **has always been a desktop customization tool** based on **Rainmeter**, not a Windows Explorer replacement. It does not have the function of managing windows, nor does it change the global visual style of Windows.

It's **supposed to work with Windows Explorer**, and the most you need to do is *hide the desktop icons* (via the context menu that appears when you right-click the empty area of the desktop) instead of closing Explorer.