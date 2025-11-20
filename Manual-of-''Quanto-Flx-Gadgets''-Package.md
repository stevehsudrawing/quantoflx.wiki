> [!TIP]
> Use a widescreen device such as a computer or tablet for better readability.

# Content

| Item					| Item				| Item					| Item				|
|:-------------------------------------:|:-----------------------------:|:-------------------------------------:|:-----------------------------:|
| [Calculator](#calculator)		| [Calendar](#Calendar)		| [Clock](#Clock)			| [Desktop](#Desktop)		|
| [Folder Viewer](#Folder-Viewer)	| [Gallery](#Gallery)		| [Media Control](#Media-Control)	| [RSS](#RSS)			|
| [Start](#Start)			| [Search](#Search)		| [Sticky Notes](#Sticky-Notes)		| [To-Do List](#To-Do-List)	|
| [Weather](#Weather)			| [World Clock](#World-Clock)	|					|				|

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Calculator_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Calculator_1.png">
	<img alt="Calculator Icon" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Calculator_0.png" align="right" width="32">
</picture>

# Calculator

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Calculator_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Calculator_1.png">
	<img alt="Calculator Demo" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Calculator_0.png" align="right" width="256">
</picture>

A simple desktop calculator.

## Usage

Click buttons to enter the formula into the calculator. Click `=` to display the operation result, and click `C` to clear the input content.

## Extra Context Menu

| Option		| Description					|
|-----------------------|-----------------------------------------------|
| Copy the Value	| Copy the calculation in the calculator.	|

## Skin Settings

| Common Options	| Availability	|
|:----------------------|:-------------:|
| Gradient Background	| 🟢		|
| Combination		| 🟢		|
| Opacity		| 🟢		|

| Variable Name	| Friendly Option Name	| Type		| Possible Values	| Default	| Description								|
|---------------|-----------------------|---------------|-----------------------|---------------|-----------------------------------------------------------------------|
| `Sound`	| Sound			| Integer	| 0/1			| 1		| This option determines whether the button makes a sound when clicked.	|

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Calendar_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Calendar_1.png">
	<img alt="Calendar Icon" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Calendar_0.png" align="right" width="32">
</picture>

# Calendar

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Calendar_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Calendar_1.png">
	<img alt="Calendar Demo" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Calendar_0.png" align="right" width="192">
</picture>

Shows today's date or the calendar for the month.

## Usage

For 2x2 styles, there are no operations available.

For 4x4 style: Move the cursor to the highlighted date to view the holiday (if "Show Events" is turned on). Press `<` or slide the wheel up to switch to the previous month, and press `>` or slide the wheel down to switch to the next month. Click the text of year and month above to switch to today's month.

## Skin Settings

| Common Options	| Availability	|
|:----------------------|:-------------:|
| Gradient Background	| 🟢		|
| Combination		| 🟢		|
| Opacity		| 🟢		|

| Variable Name		| Friendly Option Name	| Type		| Possible Values	| Default	| Description									|
|-----------------------|-----------------------|---------------|-----------------------|---------------|-------------------------------------------------------------------------------|
| `StartOnMonday`	| Start on Monday	| Integer	| 0/1			| 0		| Use Monday as the first day of the week.					|
| `ShowEvents`		| Show Events		| Integer	| 0/1			| 1		| If turned off, holidays will not be displayed in the monthly calendar.	|

## Other Related Configuration Files

| Friendly File Name	| Located in						| Description																|
|-----------------------|-------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| List of Events	| `#Pk@#\Config\SkinSettings\CalendarEvents.xml`	| You can find the correct way to edit it in the "Using Event Files" entry in [this document](https://smurfier.github.io/LuaCalendar/).	|

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Clock_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Clock_1.png">
	<img alt="Clock Icon" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Clock_0.png" align="right" width="32">
</picture>

# Clock

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Clock_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Clock_1.png">
	<img alt="Clock Demo" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Clock_0.png" align="right" width="192">
</picture>

Displays the current time in the form of a digital or skeuomorphic clock.

## Skin Settings

| Common Options	| Availability	|
|:----------------------|:-------------:|
| Gradient Background	| 🟢		|
| Combination		| 🟢		|
| Opacity		| 🟢		|

| Variable Name			| Friendly Option Name				| Type		| Possible Values											| Default	| Description																						|
|-------------------------------|-----------------------------------------------|---------------|-------------------------------------------------------------------------------------------------------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Align`			| String Align					| Selection	| `Left` - Left	<br>`Center` - Center		<br>`Right` - Right					| `Center`	| It's about the way the text is arranged. Only available in 2x1 and 4x2 styles.													|
| `AHS`				| Always Hide "Second"				| Integer	| 0/1													| 0		| If not enabled, seconds will only be hidden when Energy-Saving Mode is on.														|
| `AHT` 			| Hide "AM/PM"					| Integer	| 0/1													| 0		| Only available in 2x2 and 4x4 styles.																			|
| `ScndHnd`			| Show Second Hand instead of a Circle		| Integer	| 0/1													| 0		| Comparison chart [here](/stevehsudrawing/quantoflx/blob/main/.github/images/QuantoFlx.Gadgets/Images/Misc/Clock_0001.png). Only available in 2x2 and 4x4 styles.	|
| `ShowFace`			| Show Clock Face				| Integer	| 0/1													| 1		| Only available in 2x2 and 4x4 styles.																			|
| `MainNm`			| Number Type					| Selection	| `00` - None	<br>`01` - Western Arabic	<br>`02` - Roman	<br>`03` - Chinese Double Hour	| `00`		| Comparison chart [here](/stevehsudrawing/quantoflx/blob/main/.github/images/QuantoFlx.Gadgets/Images/Misc/Clock_0002.png). Only available in 4x4 style.		|
| `OthrNm`			| Display numbers elsewhere			| Integer	| 0/16													| 0		| Comparison chart [here](/stevehsudrawing/quantoflx/blob/main/.github/images/QuantoFlx.Gadgets/Images/Misc/Clock_0002.png). Only available in 4x4 style.		|
| `Ppos.X.Nm`	<br>`Ppos.Y.Nm`	| Text Position Offset (Horizontal/Vertical)	| Integer	| Any integer												| 0		| If the numbers displayed on the skin are in the wrong position, you can try adjusting these values. Only available in 4x4 style.							|

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Desktop_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Desktop_1.png">
	<img alt="Desktop Icon" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Desktop_0.png" align="right" width="32">
</picture>

# Desktop

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Desktop_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Desktop_1.png">
	<img alt="Desktop Demo" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Desktop_0.png" align="right" width="160">
</picture>

Click to show or hide skins on the desktop.

## Usage

Click to show or hide skins on the desktop.

Only available in "Customizable Size" style: Drag <picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_0.png"><source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_1.png"><img alt="Resize" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_0.png" width="16"></picture> in the lower right corner to resize.

## Skin Settings

| Common Options	| Availability	|
|:----------------------|:-------------:|
| Gradient Background	| 🟢		|
| Combination		| 🟢		|
| Opacity		| 🟢		|

| Variable Name	| Friendly Option Name			| Type		| Possible Values		| Default		| Description																																																																	|
|---------------|---------------------------------------|---------------|-------------------------------|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `SPW`		| Width					| Integer	| [2,16]			| 4			| The custom width of this skin in "Customizable Size" style.																																																											|
| `SPH`		| Height				| Integer	| [2,16]			| 2			| The custom height of this skin in "Customizable Size" style.																																																											|
| `QuickResize`	| Enable "Quick Resizing"		| Integer	| 0/1				| 1			| If turned off, <picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_0.png"><source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_1.png"><img alt="Resize" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_0.png" width="16"></picture> will be hidden in "Customizable Size" style.	|
| `Cstm.Im`	| Custom icon				| String	| The path of a local image	| `#Pk@#Image\Desktop`	| -																																																																		|
| `ASIIOW`	| Always show icon instead of wallpaper	| Integer	| 0/1				| 0			| -																																																																		|

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/FolderViewer_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/FolderViewer_1.png">
	<img alt="FolderViewer Icon" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/FolderViewer_0.png" align="right" width="32">
</picture>

# Folder Viewer

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/FolderViewer_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/FolderViewer_1.png">
	<img alt="FolderViewer Demo" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/FolderViewer_0.png" align="right" width="512">
</picture>

Displays the contents of a folder and can interact with files.

## Usage

It will only work properly if there are files in the folder and the filter settings (such as settings for displaying files/folders, file extension filters, search keywords, etc.) are appropriate.

Left-click the icon or name of the file to open it (always from the outside), and right-click to open the menu for operating the file.

When the quantity of files in the folder exceeds the capacity of this panel, you can use the mouse wheel to browse.

Drag <picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_0.png"><source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_1.png"><img alt="Resize" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_0.png" width="16"></picture> in the lower right corner to resize.

### Explorer Mode

Explorer Mode uses a view like "Details" to view the contents of a folder.

Click Name, Type, Size, Date, or the arrow above to *temporarily* change the sorting order.

Click on the folder to enter it instead of opening Explorer. Click the "Up" arrow in the upper left corner to jump to the parent folder of this folder (when browsing the root directory of the drive, you cannot jump to "the parent folder" (i.e. drive list) through this method).

Click the search box in the upper right part and enter keywords to *temporarily* enter the search state. 

Click the `+` icon in the upper right corner to add an empty file or folder.

## Extra Context Menu

| Option			| Description									|
|-------------------------------|-------------------------------------------------------------------------------|
| Open this Folder via Explorer	| Use Windows Explorer to open the folder displayed by this Folder Viewer.	|

## Skin Settings

| Common Options	| Availability	|
|:----------------------|:-------------:|
| Gradient Background	| 🟢		|
| Combination		| 🟢		|
| Opacity		| 🟢		|

| Variable Name		| Friendly Option Name		| Type			| Possible Values											| Default			| Description																											|
|-----------------------|-------------------------------|-----------------------|-------------------------------------------------------------------------------------------------------|-------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Path`		| Path				| String		| A local path												| `%USERPROFILE%\Desktop`	| Select a folder you want to display.																								|
| `Title`		| Title				| String		| Any text												| `[Ms.DftTte]`			| You can customize the title of this skin.																							|
| `Quantity`		| Quantity			| Integer		| [4,32]												| 6				| Defines the capacity of this skin. This will determine the size of it.																			|
| `AutoQ`		| Dynamic Quantity		| Integer		| 0/1													| 0				| If enabled, this skin will change its size based on the quantity of files in the folder.																	|
| `Sc.Cstm`		| Scaling (for "Icons" styles)	| Floating-Point Number	| [1,4]													| 1				| It's only available in "Icons" styles.																							|
| `IconSize`		| Icon resolution		| Selection		| `Small` - 16\*16	<br>`Medium` - 32\*32	<br>`Large` - 48\*48	<br>`ExtraLarge` - 256\*256	| `Large`			| When this option is adjusted to a too high value, some icons with smaller resolutions will display abnormally.														|
| `ShowFile`		| Show files			| Integer		| 0/1													| 1				| -																												|
| `ShowFolder`		| Show folders			| Integer		| 0/1													| 1				| -																												|
| `ShowHidden`		| Show hidden files and folders	| Integer		| 0/1													| 0				| -																												|
| `ShowSystem`		| Show system files and folders	| Integer		| 0/1													| 0				| "System files" are usually protected and you don't want the user to see them. It is recommended to turn this feature off.													|
| `SortType`		| Sorted by ...			| Selection		| `Name` - Name		<br>`Size` - Size	<br>`Type` - Type	<br>`Date` - Date		| `Name`			| -																												|
| `SortDateType`	| Sorted by ... date		| Selection		| `Modified` - Modified	<br>`Created` - Created	<br>`Accessed` - Accessed				| `Modified`			| This option will only take effect when the previous option is set to `Date`.																			|
| `SortAscending`	| Sort in ascending order	| Integer		| 0/1													| 1				| -																												|
| `Extensions`		| File extension filter		| String		| Blank; One or more suffixes										| (Blank)			| Leave blank to not filter. If you need to filter, fill in the suffix of the specified file type you want to see (e.g. `jpg;png`). [Learn more about it.](https://docs.rainmeter.net/manual/plugins/fileview/#Extensions)	|
| `Search`		| Search			| String		| Blank; Search keyword											| (Blank)			| The value of this option will be used for [wildcard search](https://docs.rainmeter.net/manual/plugins/fileview/#WildcardSearch), equivalent to `*#Search#*`.									|
| `HideExtensions`	| Hide extensions on display	| Integer		| 0/1													| 1				| If turned off, files will show their full name.																						|
| `DragNDropEnable`	| Enable drag and drop function	| Integer		| 0/1													| 1				| You can drag a file or folder into this skin to copy it, move it, or create a shortcut of it to the folders shown in this skin.												|
| `DragNDropAction`	| Action after drag and drop	| Selection		| `Copy` - Copy it to this folder<br>`Move` - Move it to this folder<br>`Shortcut` - Create a shortcut	| `Shortcut`			| -																												|

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Gallery_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Gallery_1.png">
	<img alt="Gallery Icon" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Gallery_0.png" align="right" width="32">
</picture>

# Gallery

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Gallery_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Gallery_1.png">
	<img alt="Gallery Demo" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Gallery_0.png" align="right" width="256">
</picture>

Shuffle images from a folder.

## Usage

When the cursor is placed over it, the action bar will appear.

Move the cursor to the file name in the upper left corner to display its path and image size.

Clicking the "Zoom" icon will use the image viewer to open the image. Clicking the "Next Image" icon will randomly switch to a picture. Clicking the "Open this folder" icon will open the folder where the picture is located. Clicking the "Settings" icon will open the skin settings.

Drag <picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_0.png"><source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_1.png"><img alt="Resize" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_0.png" width="16"></picture> in the lower right corner to resize.

## Skin Settings

| Common Options	| Availability	|
|:----------------------|:-------------:|
| Gradient Background	| 🟢		|
| Combination		| 🟢		|
| Opacity		| 🟢		|

| Variable Name		| Friendly Option Name		| Type		| Possible Values																| Default			| Description									|
|-----------------------|-------------------------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------|-------------------------------------------------------------------------------|
| `PW`			| Width				| Integer	| [2,16]																	| 4				| The custom width of this skin.						|
| `PH`			| Height			| Integer	| [2,16]																	| 4				| The custom height of this skin.						|
| `PathName`		| Referenced Folder		| String	| A local path																	| `%SYSTEMROOT%\Web\Wallpaper`	| Select a folder you want to display.						|
| `Subfolders`		| Including Subfolder(s)	| Integer	| 0/1																		| 1				| If turned off, pictures in its subfolders will not be read.			|
| `UpdateDivider`	| Update Interval		| Integer	| [10,86400]																	| 15				| This option determines how often the image will be changed.			|
| `Animation`		| Animation			| Selection	| `00` - None<br>`01` - Fade in<br>`02` - Slide in<br>`03` - Zoom in<br>`04` - Shutters<br>`05` - Checkerboard<br>`06` - Grid<br>`07` - Brush	| `03`				| Select the transition animation that appears when switching between images.	|

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/MediaControl_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/MediaControl_1.png">
	<img alt="MediaControl Icon" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/MediaControl_0.png" align="right" width="32">
</picture>

# Media Control

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/MediaControl_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/MediaControl_1.png">
	<img alt="MediaControl Demo" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/MediaControl_0.png" align="right" width="264">
</picture>

To control your music player in your fingertips.

## Usage

This skin will only work properly if your music player is playing music and this skin is configured correctly.

When the cursor is moved over it, the skin's appearance will change and some buttons will appear. Below is an explanation of these buttons.

| Icons																																																																																																																									| Description					|
|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|-----------------------------------------------|
|<picture> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/State_0_0.png"> <source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/State_0_1.png"> <img alt="Play" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/State_0_0.png" width="24"></picture> <picture> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/State_1_0.png"> <source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/State_1_1.png"> <img alt="Pause" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/State_1_1.png" width="24"></picture>						| Play or Pause					|
|<picture> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/PreviousTrack_0.png"> <source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/PreviousTrack_1.png"> <img alt="Previous Track" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/PreviousTrack_0.png" width="24"></picture> <picture> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/NextTrack_0.png"> <source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/NextTrack_1.png"> <img alt="Next Track" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/NextTrack_0.png" width="24"></picture>	| Previous / Next Track				|
|<picture> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Info_0.png"> <source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Info_1.png"> <img alt="Infomation" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Info_0.png" width="24"></picture>																																																																| Infomation. Click to copy it			|
|<picture> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Repeat_0_0.png"> <source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Repeat_0_1.png"> <img alt="Repeat" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Repeat_0_0.png" width="24"></picture>																																																															| Repeat. Shows only for supported players	|
|<picture> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Shuffle_0.png"> <source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Shuffle_1.png"> <img alt="Shuffle" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Shuffle_0.png" width="24"></picture>																																																															| Shuffle. Shows only for supported players	|
|<picture> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Open_0.png"> <source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Open_1.png"> <img alt="Open" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Open_0.png" width="24"></picture>																																																																	| Open the player you selected in Skin Settings	|
|<picture> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Settings_0.png"> <source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Settings_1.png"> <img alt="Settings" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Settings_0.png" width="24"></picture>																																																															| Open Skin Settings				|
|<picture> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/LikeOrDislike_0.png"> <source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/LikeOrDislike_1.png"> <img alt="Like or Dislike" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/LikeOrDislike_0.png" width="54"></picture>																																																												| Like or Dislike. Shows only in certain modes	|
|<picture> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Stars_0.png"> <source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Stars_1.png"> <img alt="Stars" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Stars_0.png" width="144"></picture>																																																																| Rating. Shows only in certain modes		|

## Extra Context Menu

| Option	| Description			|
|---------------|-------------------------------|
| Play / Pause	| Play or pause.		|
| Context	| Switch to the next track.	|
| Previous	| Switch to the previous track.	|

## Skin Settings

| Common Options	| Availability	|
|:----------------------|:-------------:|
| Gradient Background	| 🟢		|
| Combination		| 🟢		|
| Opacity		| 🟢		|

| Variable Name	| Friendly Option Name		| Type		| Possible Values												| Default							| Description																	|
|---------------|-------------------------------|---------------|---------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| `Plugin`	| Plugin			| Selection	| `NowPlaying`	<br>`WebNowPlaying`										| `NowPlaying`							| This relates to how this skin works. See "Recommended Settings" below for details.								|
| `PlayerName`	| Player Name			| Selection	| `AIMP`	<br>`CAD`	<br>`iTunes`	<br>`Spotify`	<br>`Winamp`	<br>`WMP`	<br>`WLM`	| `WMP`								| This relates to how this skin works. See "Recommended Settings" below for details. It only works when the "Plugin" is `NowPlaying`.		|
| `PlayerPath`	| Player Path			| String	| A local path													| `%ProgramFiles(x86)%\Windows Media Player\wmplayer.exe`	| This option determines the executable program that opens when "Open" is clicked.								|
| `AutoGdnt`	| Auto gradient background	| Integer	| 0/1														| 0								| When this feature is enabled, when a cover is read, the color scheme of this skin will be overwritten based on the color of the cover.	|
| `AutoGdntTme`	| Preferred color		| Selection	| `0` - Light	<br>`1` - Dark	<br>`2` - Simple Light	<br>`3` - Simple Dark					| `1`								| When the previous option is enabled, this option determines the color scheme used by this skin.						|

### Recommended Settings

#### In what cases I should use `NowPlaying` plugin?

If you are using the following players, please set "Plugin" to `NowPlaying` and follow the following settings:

|	| If you're using ...		| Choose "Player Name" as ...	| Limitation and Additional Operation of this Player						|
|-------|-------------------------------|-------------------------------|-----------------------------------------------------------------------------------------------|
| 🟢	| AIMP				| `AIMP`			| -												|
| 🟢	| iTunes			| `iTunes`			| -												|
| 🟢	| Media Jukebox			| `CAD`				| -												|
| 🟢	| Winamp			| `Winamp`			| -												|
| 🟡	| foobar2000			| `CAD`				| [`foo_cad_plus` plugin](https://github.com/RangerCD/foo-cad-plus/releases/) is required	|
| 🟡	| J. River Media Center		| `CAD`				| Must be 19 or higher version									|
| 🟡	| MusicBee			| `CAD`				| Must be 1.2 or higher version; Built-in "CD Art Display" plugin must be enabled		|
| 🟡	| Windows Media Player (Legacy)	| `WMP`				| Cannot switch the status of "Repeat" and "Shuffle" 						|
| 🔴	| Last.fm Client		| `WLM`				| Most features may not be available								|
| 🔴	| OpenPandora			| `WLM`				| Most features may not be available								|
| 🔴	| TTPlayer (千千静听)		| `WLM`				| Most features may not be available								|
| 🔴	| Zune				| `WLM`				| Most features may not be available								|

Although there is a `Spotify` option, using the `NowPlaying` Plugin to control Spotify Client is *not recommended*. You should use `WebNowPlaying` Plugin instead to control it.

#### In what cases I can use `WebNowPlaying` plugin?

The `WebNowPlaying` Plugin is *only available* if you are using *Windows 10/11*. You can use `WebNowPlaying` Plugin when you are using Windows 10 1507 (Original Release, Build 10240.0) or newer Windows and [a music player that supports System Media Transport Controls (aka SMTC)](/ModernFlyouts-Community/ModernFlyouts/blob/main/docs/GSMTC-Support-And-Popular-Apps.md).

If you are using browser-based players, please install [`WebNowPlaying` Extension](https://wnp.keifufu.dev/extension/getting-started) for your browser and use `WebNowPlaying` Plugin. You can view the list of supported sites [here](https://wnp.keifufu.dev/supported-sites).

When using `WebNowPlaying` Plugin, make sure that *only one player is running*, otherwise conflicts may occur.

#### I use a player not mentioned above.

If your music player is not mentioned here, it is *not supported* by this skin, such as Kugou Music (酷狗音乐), QQ Music (QQ 音乐), etc.

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/RSS_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/RSS_1.png">
	<img alt="RSS Icon" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/RSS_0.png" align="right" width="32">
</picture>

# RSS Feeds

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/RSS_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/RSS_1.png">
	<img alt="RSS Demo" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/RSS_0.png" align="right" width="128">
</picture>

Keep track of the latest news from your RSS feeds.

## Usage

The content will only be displayed if the network conditions are normal, the target website is a normal RSS feed and the skin is configured correctly.

Click a title to open the pointed website. Scroll the wheel to browse the retrieved titles.

Drag <picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_0.png"><source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_1.png"><img alt="Resize" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_0.png" width="16"></picture> in the lower right corner to resize.

## Skin Settings

| Common Options	| Availability	|
|:----------------------|:-------------:|
| Gradient Background	| 🟢		|
| Combination		| 🟢		|
| Opacity		| 🟢		|

| Variable Name	| Friendly Option Name		| Type		| Possible Values												| Default			| Description																|
|---------------|-------------------------------|---------------|---------------------------------------------------------------------------------------------------------------|-------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| `URL`		| URL				| String	| A valid RSS feed URL												| (Non-fixed value)		| This URL must be an RSS feed that complies with RSS standards and displays at least 15 titles at once.				|
| `Title`	| URL Title			| String	| Any text													| (Non-fixed value)		| You can customize the title of this skin.												|
| `MoreHeaders`	| Grab more Titles		| Integer	| 0/1														| (Non-fixed value)		| If this RSS feed can display 30 or more titles at once, you can turn on it.								|
| `Format`	| "Link-at-First" Format	| Integer	| 0/1														| (Non-fixed value)		| If this RSS feed provides entries in a format with links first and titles last, please turn on it, otherwise an exception will occur.	|
| `CodePage`	| Code Page			| String	| Any [valid code page identifier](https://learn.microsoft.com/en-us/windows/win32/intl/code-page-identifiers)	| Usually `65001`		| Normally, you don't need to modify it unless it's garbled.										|
| `ProxyServer`	| Proxy Server			| String	| A [valid proxy server](https://docs.rainmeter.net/manual/measures/webparser/#ProxyServer)			| `/auto`			| Normally, you don't need to modify it unless you have special needs.									|
| `UserAgent`	| User Agent			| String	| A [valid user agent](https://docs.rainmeter.net/manual/measures/webparser/#UserAgent)				| `Rainmeter WebParser plugin`	| Normally, you don't need to modify it unless you have special needs.									|

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Search_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Search_1.png">
	<img alt="Search Icon" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Search_0.png" align="right" width="32">
</picture>

# Search

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Search_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Search_1.png">
	<img alt="Search Demo" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Search_0.png" align="right" width="128">
</picture>

A simple desktop search bar.

## Usage

Click the skin or press the set shortcut key to activate the text box. Enter what you want to search for and press "Enter" key to view the search results through the browser.

Drag <picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_0.png"><source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_1.png"><img alt="Resize" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_0.png" width="16"></picture> in the lower right corner to resize.

## Skin Settings

| Common Options	| Availability	|
|:----------------------|:-------------:|
| Gradient Background	| 🟢		|
| Combination		| 🟢		|
| Opacity		| 🟢		|

| Variable Name	| Friendly Option Name		| Type		| Possible Values																| Default	| Description																																																																	|
|---------------|-------------------------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `PW`		| Width				| Integer	| [2,16]																	| 4		| The custom width of this skin.																																																														|
| `QuickResize`	| Enable "Quick Resizing"	| Integer	| 0/1																		| 1		| If turned off, <picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_0.png"><source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_1.png"><img alt="Resize" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_0.png" width="16"></picture> will be hidden in "Customizable Size" style.	|
| `ScEg`	| Search Engine			| Selection	| `0` - Baidu	<br>`1` - Google	<br>`2` - Microsoft Bing	<br>`3` - Wikipedia	<br>`4` - Yahoo!	<br>`5` - Yandex	| `1`		| Choose a search engine that you commonly use.																																																													|
| `HotKey`	| Hotkey			| String	| A valid key combination															| `Crtl Alt /`	| Separate the two keys with a space. If you do not need to use it, leave it blank.																																																								|
| `Cylindrical`	| Cylindrical			| Integer	| 0/1																		| 0		| If enabled, the skin's appearance will become cylindrical.																																																											|

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Start_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Start_1.png">
	<img alt="Start Icon" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Start_0.png" align="right" width="32">
</picture>

# Start

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Start_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Start_1.png">
	<img alt="Start Demo" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Start_0.png" align="right" width="192">
</picture>

Like the Start button on the taskbar, click to open the Start menu.

## Usage

Like the Start button on the taskbar, click to open the Start menu. 

Only available in "Customizable Size" style: Drag <picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_0.png"><source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_1.png"><img alt="Resize" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_0.png" width="16"></picture> in the lower right corner to resize.

## Skin Settings

| Common Options	| Availability	|
|:----------------------|:-------------:|
| Gradient Background	| 🟢		|
| Combination		| 🟢		|
| Opacity		| 🟢		|

| Variable Name	| Friendly Option Name		| Type		| Possible Values											| Default		| Description																																																																	|
|---------------|-------------------------------|---------------|-------------------------------------------------------------------------------------------------------|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `SPW`		| Width				| Integer	| [2,16]												| 4			| The custom width of this skin in "Customizable Size" style.																																																											|
| `SPH`		| Height			| Integer	| [2,16]												| 2			| The custom height of this skin in "Customizable Size" style.																																																											|
| `QuickResize`	| Enable "Quick Resizing"	| Integer	| 0/1													| 1			| If turned off, <picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_0.png"><source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_1.png"><img alt="Resize" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_0.png" width="16"></picture> will be hidden in "Customizable Size" style.	|
| `IconStyle`	| Icon Style			| Selection	| `11` - Windows 11	<br>`8/10` - Windows 8/10	<br>`7` - Windows 7	<br>`0` - Custom Image	| `#Sy.Vr#`		| The first three icons will be colored according to the Accent Color. If you select "Custom Image", you must select a valid image.																																																		|
| `CstmIm`	| Custom Image			| String	| The path of any image											| `#@#Image\Null.png`	| It only works when the "Icon Style" is "Custom Image".																																																											|
| `FEPWI`	| Fill entire panel with image	| Integer	| 0/1													| 0			| If enabled, the image fills the entire skin. It only works when the "Icon Style" is "Custom Image".																																																						|

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/StickyNotes_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/StickyNotes_1.png">
	<img alt="StickyNotes Icon" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/StickyNotes_0.png" align="right" width="32">
</picture>

# Sticky Notes

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/StickyNotes_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/StickyNotes_1.png">
	<img alt="StickyNotes Demo" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/StickyNotes_0.png" align="right" width="128">
</picture>

A simple tool for documenting something.

## Usage

Double-click its contents to edit it. Since its content is stored in a text file, your text editor will open when you start editing.

> [!IMPORTANT]
> When you are finished editing, please save it as *UTF-8 encoding* and then refresh the skin.

Double-click its title to edit it. When you're done editing, press "Enter" to confirm.

Click the "Add Another" button to add another Sticky Note.

Click the "Settings" button to open Skin Settings.

Drag <picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_0.png"><source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_1.png"><img alt="Resize" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_0.png" width="16"></picture> in the lower right corner to resize.

### Text Formatting

Sticky Notes support Quanto Flx Common Text Formats.

Insert the following code into the two ends of the text to get the corresponding style. Nested style is supported. Insert a "\\" into the code to escape formatting.

| Code		| Description					|
|--------------:|:----------------------------------------------|
| `//`		| Italic text.					|
| `**`		| Bold text.					|
| `__`		| Underline text.				|
| `--`		| Strikethrough text.				|
| ` `` `	| Monospaced text.				|
| `^^`		| Uppercased text.				|
| `@@`		| Tint the text to the accent color.		|
| `@^0`		| Tint the text to the color Black.		|
| `@^1`		| Tint the text to the color Red.		|
| `@^2`		| Tint the text to the color Green.		|
| `@^3`		| Tint the text to the color Yellow.		|
| `@^4`		| Tint the text to the color Blue.		|
| `@^5`		| Tint the text to the color Magenta.		|
| `@^6`		| Tint the text to the color Cyan.		|
| `@^7`		| Tint the text to the color White.		|
| `@^8`		| Tint the text to the color Light Black.	|
| `@^9`		| Tint the text to the color Light Red.		|
| `@^A`		| Tint the text to the color Light Green.	|
| `@^B`		| Tint the text to the color Light Yellow.	|
| `@^C`		| Tint the text to the color Light Blue.	|
| `@^D`		| Tint the text to the color Light Magenta.	|
| `@^E`		| Tint the text to the color Light Cyan.	|
| `@^F`		| Tint the text to the color Light White.	|
| `+-3`		| Smaller text (6.2 pt).			|
| `+-2`		| Smaller text (7.29 pt).			|
| `+-1`		| Smaller text (8.55 pt).			|
| `++1`		| Larger text (11.73 pt).			|
| `++2`		| Larger text (13.7 pt).			|
| `++3`		| Larger text (16 pt).				|

The following is a sample text and its rendering effect:

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/QFCTFPreview_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/QFCTFPreview_1.png">
	<img alt="Quanto Flx Common Text Formats Demo" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/QFCTFPreview_0.png" align="right" width="190">
</picture>

```
Noticed? You can __style your text__! **Double-click here** to learn how it works.
//Italic//		**Bold**
__Underline__	--Strikethrough--
``Monospaced``	^^Uppercased^^
@@Colored@@		__**@@Nested Style!@@**__
+-3TEX+-3+-2TEX+-2+-1TEX+-1TEX++1TEX++1++2TEX++2++3TEXT++3
``@^0██@^0@^1██@^1@^2██@^2@^3██@^3@^4██@^4@^5██@^5@^6██@^6@^7██@^7
@^8██@^8@^9██@^9@^A██@^A@^B██@^B@^C██@^C@^D██@^D@^E██@^E@^F██@^F``
*\*Insert \ to escape formatting*\*
```

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/QFCTFPreview1_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/QFCTFPreview1_1.png">
	<img alt="Quanto Flx Common Text Formats Demo" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/QFCTFPreview1_0.png" align="right" width="190">
</picture>

```
++3**Lorem Ipsum++3**

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.

++2**Ut enim ad Minim++2**

Ut enim ad minim veniam, quis **nostrud exercitation** ullamco laboris nisi ut aliquip ex ea commodo consequat. 

++2**Duis aute Irure++2**

Duis aute **irure dolor** in reprehenderit in voluptate velit esse cillum dolore eu fugiat __@@nulla pariatur__@@. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum. 

++3**Sed ut Perspiciatis++3**

Sed ut perspiciatis unde omnis iste natus **error** sit voluptatem accusantium doloremque laudantium, totam rem aperiam, eaque ipsa quae ab illo inventore veritatis et quasi architecto beatae vitae dicta sunt explicabo. 

Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit, sed quia **consequuntur magni dolores** eos qui ratione voluptatem sequi nesciunt.

++2**Neque Porro++2**

Neque porro quisquam est, qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora incidunt ut labore et dolore magnam aliquam quaerat voluptatem.
```

## Skin Settings

| Common Options	| Availability	|
|:----------------------|:-------------:|
| Gradient Background	| 🟢		|
| Combination		| 🟢		|
| Opacity		| 🟢		|

| Variable Name		| Friendly Option Name	| Type		| Possible Values																	| Default	| Description																|
|-----------------------|-----------------------|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|---------------------------------------------------------------------------------------------------------------------------------------|
| `PW`			| Width			| Integer	| [2,16]																		| 4		| The custom width of this skin.													|
| `PH`			| Height		| Integer	| [2,16]																		| 4		| The custom height of this skin.													|
| `Color`		| Color			| Selection	| `0` - Default	<br>`1` - Yellow	<br>`2` - Green	<br>`3` - Pink	<br>`4` - Purple	<br>`5` - Blue	<br>`6` - Gray	<br>`7` - Charcoal	| `0`		| Comparison chart [here](/stevehsudrawing/quantoflx/blob/main/.github/images/QuantoFlx.Gadgets/Images/Misc/StickyNotes_0001.png).	|
| `Ft.Fc.Cstm_Gn`	| Font			| String	| Any font installed in your device															| `#Ft.Fc.Gn#`	| The set font only affects its content.												|
| `SrAl.Gn`		| String Align		| Selection	| `Left` - Left	<br>`Center` - Center	<br>`Right` - Right												| `Left`	| It's about the way the text is arranged.												|
| `HideTitle`		| Hide Title		| Integer	| 0/1																			| 0		| If enabled, its content will fill the entire skin.											|

## Other Related Configuration Files

| Friendly File Name	| Located in						| Description								|
|-----------------------|-------------------------------------------------------|-----------------------------------------------------------------------|
| Contents		| `#Pk@#Config\SkinSettings\StickyNotes\(Index).txt`	| This text file stores the contents of the corresponding Sticky Note.	|

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/ToDoList_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/ToDoList_1.png">
	<img alt="ToDoList Icon" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/ToDoList_0.png" align="right" width="32">
</picture>

# To-Do List

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/ToDoList_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/ToDoList_1.png">
	<img alt="ToDoList Demo" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/ToDoList_0.png" align="right" width="128">
</picture>

A practical tool for recording matters.

## Usage

Click "Add an event" to add an event.

When the cursor moves over an event, its appearance changes.

Check the checkbox on the left to indicate "Resolved". Light the star on the left to emphasize the importance of this event. Click the "Delete" button on the right to delete this event.

When the quantity of files in the folder exceeds the capacity of this panel, you can use the mouse wheel to browse.

Drag <picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_0.png"><source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_1.png"><img alt="Resize" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Resize_0.png" width="16"></picture> in the lower right corner to resize.

## Skin Settings

| Common Options	| Availability	|
|:----------------------|:-------------:|
| Gradient Background	| 🟢		|
| Combination		| 🟢		|
| Opacity		| 🟢		|

| Variable Name	| Friendly Option Name	| Type		| Possible Values	| Default		| Description									|
|---------------|-----------------------|---------------|-----------------------|-----------------------|-------------------------------------------------------------------------------|
| `Quantity`	| Quantity		| Integer	| [1,8]			| 3			| Defines the capacity of this skin. This will determine the size of it.	|
| `Title`	| Title			| String	| Any text		| `#Tm.To_Do_List#`	| You can customize the title of this skin.					|

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Weather_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Weather_1.png">
	<img alt="Weather Icon" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/Weather_0.png" align="right" width="32">
</picture>

# Weather

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Weather_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Weather_1.png">
	<img alt="Weather Demo" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/Weather_0.png" align="right" width="384">
</picture>

See what the weather looks like around the world.

> Information of weather is provided by [Open-Meteo](https://open-meteo.com/).

## Weather - Current

### Usage

Place the cursor over the weather icon to see detailed weather conditions for now and throughout the day.

> [!IMPORTANT]
> The "Weather - Current" skin *should not be refreshed too frequently* (such as switching its style, applying global settings, changing its skin settings, etc), as it will likely cause your weather API access limit to be reached, preventing you from getting weather information for that day. Therefore, after loading this skin, it is best not to change the settings frequently or refresh this skin manually. It is also best to unload this skin before modifying the global settings.

### Skin Settings

| Common Options	| Availability	|
|:----------------------|:-------------:|
| Gradient Background	| 🟢		|
| Combination		| 🟢		|
| Opacity		| 🟢		|

| Variable Name			| Friendly Option Name	| Type			| Possible Values										| Default				| Description														|
|-------------------------------|-----------------------|-----------------------|-----------------------------------------------------------------------------------------------|---------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| `LocationName`		| Location Name		| String		| Any city or region										| `#Dv.LocationName#`			| When you change the location, you will be prompted whether to automatically obtain the latitude and longitude.	|
| `Latitude`	<br>`Longitude`	| Latitude & Longitude	| Floating-Point Number	| [-90,90] / [-180,180]										| `#Dv.Latitude#` `#Dv.Longitude#`	| You can directly enter the latitude and longitude. [This website](https://www.latlong.net/) may be helpful to you.	|
| `IconPack`			| Icon Pack		| String		| The local path of a vaild "Weather Icon Pack"							| `#Pk@#Image\Weather`			| [Read it](#custom-weather-icon-pack) to learn how to make a custom weather icon pack.					|
| `UpdateRate`			| Update Rate		| Integer		| [3600,7200]											| 3600					| This option determines how often the data will be updated.								|
| `ProxyServer`			| Proxy Server		| String		| A [valid proxy server](https://docs.rainmeter.net/manual/measures/webparser/#ProxyServer)	| `/auto`				| Normally, you don't need to modify it unless you have special needs.							|

## Weather - Daily/Hourly/Today

### Usage

> [!IMPORTANT]
> These skins are not available when the "Weather - Current" skin is not loaded.

The weather service obtains hourly weather information for a 24-hour period and daily weather information for a 7-day period. Use the mouse wheel to navigate through the weather information.

The 8x4 skin can display line graphs for multiple parameters.

### Skin Settings

| Common Options	| Availability	|
|:----------------------|:-------------:|
| Gradient Background	| 🟢		|
| Combination		| 🟢		|
| Opacity		| 🟢		|

| Variable Name	| Friendly Option Name	| Type		| Possible Values				| Default		| Description										|
|---------------|-----------------------|---------------|-----------------------------------------------|-----------------------|---------------------------------------------------------------------------------------|
| `IconPack`	| Icon Pack		| String	| The local path of a vaild "Weather Icon Pack"	| `#Pk@#Image\Weather`	| [Read it](#custom-weather-icon-pack) to learn how to make a custom weather icon pack.	|

## Weather - Current - Air Quality

> [!TIP]
> This skin can exist independently, but the settings for longitude and latitude still need to be controlled by the "Weather - Current" skin.

### Skin Settings

| Variable Name			| Friendly Option Name		| Type		| Possible Values										| Default	| Description													|
|-------------------------------|-------------------------------|---------------|-----------------------------------------------------------------------------------------------|---------------|---------------------------------------------------------------------------------------------------------------|
| `UpdateRate`			| Update Rate			| Integer	| [3600,7200]											| 3600		| This option determines how often the data will be updated.							|
| `ProxyServer`			| Proxy Server			| String	| A [valid proxy server](https://docs.rainmeter.net/manual/measures/webparser/#ProxyServer)	| `/auto`	| Normally, you don't need to modify it unless you have special needs.						|
| `AQI`				| AQI calculation method	| Selection	| `european` `us`										| `Dv.AQI`	| Different regions may use different AQI calculation methods. Please choose according to the actual situation.	|

## Weather - Current - Clothing Advices / Cloud Cover / Daylight Duration / Precipitation

> [!IMPORTANT]
> These skins are not available when the "Weather - Current" skin is not loaded.

## Custom Weather Icon Pack

A weather icon pack is a folder that stores icons representing various weather conditions. This folder contains two folders, `0` and `1`, representing "night" and "day" respectively, and both folders need to contain the following images:

| Night																						| Day																						| File Name	| Description			|
|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|---------------|-------------------------------|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/00.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/00.png">	| `00.png`	| Clear sky			|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/01.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/01.png">	| `01.png`	| Mainly clear			|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/02.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/02.png">	| `02.png`	| Partly cloudy			|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/03.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/03.png">	| `03.png`	| Overcast			|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/45.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/45.png">	| `45.png`	| Fog				|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/48.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/48.png">	| `48.png`	| Depositing rime fog		|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/51.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/51.png">	| `51.png`	| Light drizzle			|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/53.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/53.png">	| `53.png`	| Moderate drizzle		|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/55.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/55.png">	| `55.png`	| Heavy drizzle			|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/56.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/56.png">	| `56.png`	| Freezing drizzle		|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/57.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/57.png">	| `57.png`	| Heavy freezing drizzle	|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/61.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/61.png">	| `61.png`	| Slight rain			|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/63.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/63.png">	| `63.png`	| Moderate rain			|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/65.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/65.png">	| `65.png`	| Heavy rain			|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/66.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/66.png">	| `66.png`	| Freezing rain			|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/67.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/67.png">	| `67.png`	| Heavy freezing rain		|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/71.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/71.png">	| `71.png`	| Slight snow			|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/73.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/73.png">	| `73.png`	| Moderate snow			|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/75.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/75.png">	| `75.png`	| Heavy snow			|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/77.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/77.png">	| `77.png`	| Snow grains			|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/80.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/80.png">	| `80.png`	| Slight rain showers		|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/81.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/81.png">	| `81.png`	| Moderate rain showers		|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/82.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/82.png">	| `82.png`	| Heavy rain showers		|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/85.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/85.png">	| `85.png`	| Moderate snow showers		|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/86.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/86.png">	| `86.png`	| Heavy snow showers		|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/95.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/95.png">	| `95.png`	| Thunderstorm			|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/96.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/96.png">	| `96.png`	| Thunderstorm with slight hail	|
| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/0/99.png">	| <img width="32" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/refs/heads/snapshot/Skins/QuantoFlx/Package/QuantoFlx.Gadgets/%40/Image/Weather/1/99.png">	| `99.png`	| Thunderstorm with heavy hail	|

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/WorldClock_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/WorldClock_1.png">
	<img alt="WorldClock Icon" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Icons/WorldClock_0.png" align="right" width="32">
</picture>

# World Clock

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/WorldClock_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/WorldClock_1.png">
	<img alt="WorldClock Demo" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/QuantoFlx.Gadgets/Images/WorldClock_0.png" align="right" width="256">
</picture>

View time around the world.

## Usage

For 4x2 and 4x4 styles, there are no operations available.

For 8x4 style: Move the cursor over any anchor point on the map to see its local time.

## Skin Settings

| Common Options	| Availability	|
|:----------------------|:-------------:|
| Gradient Background	| 🟢		|
| Combination		| 🟢		|
| Opacity		| 🟢		|