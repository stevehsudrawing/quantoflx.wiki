# Navigation

[QFS](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-Home) ‐ QFCCFD ‐ Home

# About Quanto Flx Core Configuration File Description (aka QFCCFD)

The role of the **core configuration file of Quanto Flx** is to provide the necessary Styles and global variables for all skins in Quanto Flx so that their design remains consistent. These configurations are placed in the `@Resources` folder, and the correct skin writing method is required to successfully call them.

# Contents of `@Resources` Folder

> [!TIP]
> The contents of this folder are partially omitted and only the important parts are marked.

- 📁 `@Resources`
	- 📁 `Applications`
	- 📁 `Cache`
	- 📁 `Config`
		- 📁 `BlurMode`
		- 📁 [`ColorScheme`]()
		- 📁 [`Language`]()
		- 📁 `Parameter`
		- 📁 `Style`
			- 📝 `Background.inc`
			- 📝 `None.inc`
			- 📝 `OptionWindow.inc`
			- 📝 [`Panel.inc`]()
			- 📝 [`Resizing.inc`]()
			- 📝 [`SkinSettings.inc`]()
			- 📝 [`Window.inc`]()
			- 📝 [`Wizard.inc`]()
		- 📝 [`Global.inc`](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFCCFD-%E2%80%90-@Resources-%5C-Config-%5C-Global.inc)
		- 📝 [`GlobalConfig.inc`]()
		- 📝 `Meta.inc`
		- 📝 [`Settings.inc`]()
	- 📁 `Image`