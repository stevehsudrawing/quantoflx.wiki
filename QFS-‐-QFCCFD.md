# Navigation

[QFS](/stevehsudrawing/quantoflx/wiki/QFS) ‐ QFCCFD

- [About Quanto Flx Core Configuration File Description (aka QFCCFD)](#about-quanto-flx-core-configuration-file-description-aka-qfccfd)
- [Contents of `@Resources` Folder](#contents-of-resources-folder)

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
		- 📁 `ColorScheme`
			- 📁 `0`
				- 📝 [`Background.inc`](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFCCFD-%E2%80%90-@Resources-%E2%80%90-Config-%E2%80%90-ColorScheme-%E2%80%90-Any-%E2%80%90-Any.inc)
				- 📝 [`None.inc`](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFCCFD-%E2%80%90-@Resources-%E2%80%90-Config-%E2%80%90-ColorScheme-%E2%80%90-Any-%E2%80%90-Any.inc)
				- 📝 [`OptionWindow.inc`](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFCCFD-%E2%80%90-@Resources-%E2%80%90-Config-%E2%80%90-ColorScheme-%E2%80%90-Any-%E2%80%90-Any.inc)
				- 📝 [`Panel.inc`](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFCCFD-%E2%80%90-@Resources-%E2%80%90-Config-%E2%80%90-ColorScheme-%E2%80%90-Any-%E2%80%90-Any.inc)
				- 📝 [`Resizing.inc`](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFCCFD-%E2%80%90-@Resources-%E2%80%90-Config-%E2%80%90-ColorScheme-%E2%80%90-Any-%E2%80%90-Any.inc)
				- 📝 [`SkinSettings.inc`](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFCCFD-%E2%80%90-@Resources-%E2%80%90-Config-%E2%80%90-ColorScheme-%E2%80%90-Any-%E2%80%90-Any.inc)
				- 📝 [`Window.inc`](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFCCFD-%E2%80%90-@Resources-%E2%80%90-Config-%E2%80%90-ColorScheme-%E2%80%90-Any-%E2%80%90-Any.inc)
				- 📝 [`Wizard.inc`](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFCCFD-%E2%80%90-@Resources-%E2%80%90-Config-%E2%80%90-ColorScheme-%E2%80%90-Any-%E2%80%90-Any.inc)
			- 📁 `1`
				- (As same as above)
			- 📁 `2`
				- (As same as above)
			- 📁 `3`
				- (As same as above)
			- 📁 `4`
				- (As same as above)
		- 📁 `Language`
			- 📁 `en-us`
				- 📝 `CalendarEvents.xml`
				- 📝 `Colors.inc`
				- 🖼️ `Colors.png`
				- 📝 `LanguageCode.inc`
				- 📝 [`SkinSettingsTerms.inc`](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFCCFD-%E2%80%90-@Resources-%E2%80%90-Config-%E2%80%90-Language-%E2%80%90-en%E2%80%90us-%E2%80%90-SkinSettingsTerms.inc)
				- 📝 [`Terms.inc`](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFCCFD-%E2%80%90-@Resources-%E2%80%90-Config-%E2%80%90--Config-%E2%80%90-Language-%E2%80%90-en%E2%80%90us-%E2%80%90-Terms.inc)
				- 📝 [`TimeDatePlacematic.inc`](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFCCFD-%E2%80%90-@Resources-%E2%80%90-Config-%E2%80%90-Language-%E2%80%90-en%E2%80%90us-%E2%80%90-TimeDatePlacematic.inc)
				- 📝 `TimeZoneName.inc`
				- 📝 [`Web.inc`](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFCCFD-%E2%80%90-@Resources-%E2%80%90-Config-%E2%80%90-Language-%E2%80%90-en%E2%80%90us-%E2%80%90-Web.inc)
			- 📁 (Other language code)
				- (As same as above)
		- 📁 `Parameter`
		- 📁 `Style`
			- 📝 `Background.inc`
			- 📝 `None.inc`
			- 📝 `OptionWindow.inc`
			- 📝 [`Panel.inc`](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFCCFD-%E2%80%90-@Resources-%E2%80%90-Config-%E2%80%90-Style-%E2%80%90-Panel.inc)
			- 📝 [`Resizing.inc`](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFCCFD-%E2%80%90-@Resources-%E2%80%90-Config-%E2%80%90-Style-%E2%80%90-Resizing.inc)
			- 📝 [`SkinSettings.inc`](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFCCFD-%E2%80%90-@Resources-%E2%80%90-Config-%E2%80%90-Style-%E2%80%90-SkinSettings.inc)
			- 📝 [`Window.inc`](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFCCFD-%E2%80%90-@Resources-%E2%80%90-Config-%E2%80%90-Style-%E2%80%90-Window.inc)
			- 📝 [`Wizard.inc`](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFCCFD-%E2%80%90-@Resources-%E2%80%90-Config-%E2%80%90-Style-%E2%80%90-Wizard.inc)
		- 📝 [`Global.inc`](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFCCFD-%E2%80%90-@Resources-%E2%80%90-Config-%E2%80%90-Global.inc)
		- 📝 [`GlobalConfig.inc`](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFCCFD-%E2%80%90-@Resources-%E2%80%90-Config-%E2%80%90-GlobalConfig.inc)
		- 📝 `Meta.inc`
		- 📝 [`Settings.inc`](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFCCFD-%E2%80%90-@Resources-%E2%80%90-Config-%E2%80%90-Settings.inc)
	- 📁 `Image`