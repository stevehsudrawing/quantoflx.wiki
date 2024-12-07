# Navigation

[QFS](/stevehsudrawing/quantoflx/wiki/QFS---Home) ‐ QFCCFD ‐ Home

# About Quanto Flx Core Configuration File Description (aka QFCCFD)

The role of the **core configuration file of Quanto Flx** is to provide the necessary Styles and global variables for all skins in Quanto Flx so that their design remains consistent. These configurations are placed in the `@Resources` folder, and the correct skin writing method is required to successfully call them.

The different colored blocks represent:

| 	| Description										|
|-------|:--------------------------------------------------------------------------------------|
| 🟨	| This is important and will be used frequently.					|
| 🟩	| This item is optional.								|
| 🟥	| This item needs to be used with caution, improper use may cause serious consequences.	|

# Contents of `@Resources` Folder

> [!TIP]
> The contents of this folder are partially omitted and only the important parts are marked.

- 📁 `@Resources`
	- 📁 `Applications`
	- 📁 `Cache`
	- 📁 `Config`
		- 📁 `BlurMode`
		- 📁 [`ColorScheme`](/stevehsudrawing/quantoflx/wiki/QFS---QFCCFD---@Resources---Config---ColorScheme)
			- 📁 `0`
				- 📝 `Background.inc`
				- 📝 `None.inc`
				- 📝 `OptionWindow.inc`
				- 📝 `Panel.inc`
				- 📝 `Resizing.inc`
				- 📝 `SkinSettings.inc`
				- 📝 `Window.inc`
				- 📝 `Wizard.inc`
			- 📁 `1`
			- 📁 `2`
			- 📁 `3`
			- 📁 `4`
		- 📁 `Language`
			- 📁 `en-us`
				- 📝 `CalendarEvents.xml`
				- 📝 `Colors.inc`
				- 🖼️ `Colors.png`
				- 📝 `LanguageCode.inc`
				- 📝 [`SkinSettingsTerms.inc`](/stevehsudrawing/quantoflx/wiki/QFS---QFCCFD---@Resources---Config---Language-en-us-SkinSettingsTerms.inc)
				- 📝 [`Terms.inc`](/stevehsudrawing/quantoflx/wiki/QFS---QFCCFD---@Resources---Config----Config---Language-en-us-Terms.inc)
				- 📝 [`TimeDatePlacematic.inc`](/stevehsudrawing/quantoflx/wiki/QFS---QFCCFD---@Resources---Config---Language-en-us-TimeDatePlacematic.inc)
				- 📝 `TimeZoneName.inc`
				- 📝 `Web.inc`
			- 📁 ...
		- 📁 `Parameter`
		- 📁 `Style`
			- 📝 `Background.inc`
			- 📝 `None.inc`
			- 📝 `OptionWindow.inc`
			- 📝 [`Panel.inc`](/stevehsudrawing/quantoflx/wiki/QFS---QFCCFD---@Resources---Config---Style---Panel.inc)
			- 📝 [`Resizing.inc`](/stevehsudrawing/quantoflx/wiki/QFS---QFCCFD---@Resources---Config---Style---Resizing.inc)
			- 📝 [`SkinSettings.inc`](/stevehsudrawing/quantoflx/wiki/QFS---QFCCFD---@Resources---Config---Style---SkinSettings.inc)
			- 📝 [`Window.inc`](/stevehsudrawing/quantoflx/wiki/QFS---QFCCFD---@Resources---Config---Style---Window.inc)
			- 📝 [`Wizard.inc`](/stevehsudrawing/quantoflx/wiki/QFS---QFCCFD---@Resources---Config---Style---Wizard.inc)
		- 📝 [`Global.inc`](/stevehsudrawing/quantoflx/wiki/QFS---QFCCFD---@Resources---Config---Global.inc)
		- 📝 [`GlobalConfig.inc`](/stevehsudrawing/quantoflx/wiki/QFS---QFCCFD---@Resources---Config---GlobalConfig.inc)
		- 📝 `Meta.inc`
		- 📝 [`Settings.inc`](/stevehsudrawing/quantoflx/wiki/QFS---QFCCFD---@Resources---Config---Settings.inc)
	- 📁 `Image`