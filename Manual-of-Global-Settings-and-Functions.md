> [!TIP]
> Use a widescreen device such as a computer or tablet for better readability.

# Content

* [General](#General)
* [Appearance](#Appearance)
* [Global Functions](#Global-Functions)
* [Backup & Restore Function](#backup--restore-function)
* [Update Quanto Flx](#Update-Quanto-Flx)

# General

| Option | Type | Possible Values | Description |
|-|-|-|-|
| Language | Selection | List [here](/SteveHsuDrawing/quantoflx/blob/main/%40Resources/Config/Language/LanguageList.inc) | Choose a language. You can also [create one yourself](/SteveHsuDrawing/quantoflx/blob/main/%40Resources/Config/Language/README.md). |
| 24-Hour Time Format | Boolean Value | True or False | When disabled, all times displayed within Quanto Flx will be displayed in 12-hour format. |
| Imperial Units | Boolean Value | True or False | Temperature and wind speed are expressed in degrees Fahrenheit and miles per second, respectively, when using imperial units, otherwise in degrees Celsius and kilometers per second. |
| Username | String Value | Any text | This option only affects the username displayed within Quanto Flx. |
| User Image | String Value | A vaild local path of an image | This option only affects the user image displayed within Quanto Flx. |
| Refresh System Settings | Action | - | Quanto Flx's identification of your system may not always be accurate. Click `Refresh` to try the calibration. |

# Appearance

| Option | Type | Possible Values | Description |
|-|-|-|-|
| Themes | Action | - | Click to display the list of preset themes. |
| Color Scheme | Selection | `Light` `Dim` `Dark` `Colored` | - |
| Accent Color | Action | - | Click to choose an accent color. In `Colored` color scheme, this color will be the background color of the panel. |
| Foreground Color | Action | - | Click to choose a foreground color. It's only available in `Colored` color scheme. |
| General Font | String Value | Any font installed in your device | This will affect most text display within Quanto Flx. |
| General Font Weight | Integer | [0,1000] | `Weight` refers to the thickness of the font. |
| General Font Scaling | Floating-Point Number | [0.5,2] | - |
| Bold Font Weight | Integer | [0,1000] | This option determines the weight of the font when it is made bold. |
| Clock Font | String Value | Any font installed in your device | This will affect **clock text display** within Quanto Flx. |
| Clock Font Weight | Integer | [0,1000] | - |
| Opacity of Background | Floating-Point Number | [0,1] | - |
| Opacity of Foreground | Floating-Point Number | [0,1] | It is **not recommended** to adjust it to a value that is too low. |
| Opacity of Borders | Floating-Point Number | [0,1] | - |
| Light Intensity | Floating-Point Number | [0,1] | - |
| Light Distance | Integer | Any non-negative number | - |
| Light Angle | Integer | [0,360] | - |
| Spcaing | Integer | Any non-negative number | This option does not affect the actual size of the panel, it just adjusts it visually. |
| Corner Radius | Integer | Any non-negative number | Adjusting it to a value that is too high may cause display abnormalities, such as corners appearing as flat ellipses. |
| Panel Position Offset (Horizontal / Vertical) | Integer | [0,`Spcaing`] | This option does not affect the actual position of the panel, it just adjusts it visually. After adjustment, the appearance of the border will also change. |
| Intensity of Crystal Effect | Floating-Point Number | [0,1] | - |
| Crystal Border | Integer | Any non-negative number | - |
| Scaling | Floating-Point Number | [1,4] | Please adjust according to the actual situation. Positions of skins will **not be scaled** when scaling. |
| Blur Mode | Selection | `OFF` `Aero` `Plugin` | `Aero` is only available in Windows 7. `Plugin` refers to the [`FrostedGlass` Plugin](https://github.com/TheAzack9/FrostedGlass), which is only available in Windows 10/11. |
| Acrylic | Boolean Value | True or False | If turned off, another glass material blur will be tried. This option is only available when `Blur Mode` is `Plugin`. |
| Shadow | Boolean Value | True or False | This option is only available when `Blur Mode` is `Plugin`. |
| Corners | Selection | `Square` `Rounded` `Slightly Rounded` | This option is **independent** of the `Corner Radius` option mentioned above. When this option is set to anything other than `Square`, the skin will render shadows by default and will not be affected by the `Shadow` option mentioned above. This option is only available when `Blur Mode` is `Plugin`. |

# Global Functions

| Option | Description |
|-|-|
| Show Quanto Flx Tray Icon | Through this tray icon, you can perform global operations on Quanto Flx and Rainmeter. |
| Switch the color scheme periodically | You can set a time schedule so that Quanto Flx automatically switches color schemes. |
| Energy-Saving Mode | It will disable animations and reduce the frequency of updates. |
| Make it easier for skins to be selected | If disabled, only the active part of the skin will be considered selected. |

# Backup & Restore Function

The purpose of the "Backup and Restore" function is to facilitate users to back up and restore the skin settings of each Package.

When performing the "Backup" operation, Quanto Flx will copy the skin settings files in this Package to the backup directory in a specific manner. The backup directory can be set in Global Settings.

When performing the "Restore" operation, Quanto Flx will try to read the skin settings file of this Package from the folder and overwrite the existing skin settings with it.

<details>

<summary>How it works (Technical Details)</summary>

> The following is the explanation of some keywords:
> 
> | Keywords | Type | Description | Sample |
> |-|-|-|-|
> | `.\` | - | Current directory. | - |
> | `%USERPROFILE%` | Environment Variable | Directory where users store their personal files. | `C:\Users\(Username)` |
> | `#ROOTCONFIGPATH#` | Rainmeter Built-In Variable | Path to [Root config](https://docs.rainmeter.net/manual/skins/#Root). Here, it refers to the root directory of Quanto Flx. | `%USERPROFILE%\Documents\Rainmeter\Skins\QuantoFlx\` |
> | `#Bkup.Pth#` | Quanto Flx Variable | Backup directory. | `%USERPROFILE%\Documents` |
> | `#Sl.Pk#` | Quanto Flx Variable | The internal name of selected package. | `QuantoFlx.Gadgets` |

The default `#Bkup.Pth#` is `%USERPROFILE%\Documents`. 

When performing the "Backup" operation, The contents of directory `#ROOTCONFIGPATH#Package\#Sl.Pk#\@\Config\SkinSettings` will be copied to directory `#Bkup.Pth#\QuantoFlxBackup\YYYY-MM-DD\Package\#Sl.Pk#\@\Config\SkinSettings`. The first time you execute it, the `QuantoFlxBackup` folder will be created in `#Bkup.Pth#`.

When performing the "Restore" operation, you should select a directory with a `Package` folder. Quanto Flx will try to find the directory `.\Package\#Sl.Pk#\@\Config\SkinSettings` and the file `VersionCheck.inc` in it.

* If the above directory or file does not exist, or the file `VersionCheck.inc` is not in the correct format, the operation will fail.

* According to the file `VersionCheck.inc`, if the Package version applicable to this backup is newer than the one you are currently using, the operation will fail.

* This operation can only be performed if the above directories and files are found and the Package version applicable to this backup is equal to or older than the version you are currently using.

</details>

# Update Quanto Flx

You can check for updates through the Quanto Flx Manager. Just go to "About" page and click "Check Now" or turn on "Automatic Update" to check for updates.

Or, find updates [here](https://github.com/SteveHsuDrawing/quantoflx/releases).

Before updating, it is recommended to back up the skin settings of each package and back up your layout in the Rainmeter Manager so that the settings can be restored after the update.