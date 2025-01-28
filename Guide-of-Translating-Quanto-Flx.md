# About translation

Welcome your contributions of translation!

If you are interested in translation, please read the following.

# What and how to translate

First, you ***must*** install **[Git](https://git-scm.com/)** or **[GitHub Desktop](https://desktop.github.com/)** on your computer. This tutorial uses **Git for Windows** for demonstration. The specific steps may be different from those of GitHub Desktop, but the ideas are the same.

To start working on translations, please **create a fork of this repository** at first. Then, create or find a suitable local folder (e.g. `%HOMEPATH%\Documents\Repositories`), and use Git to **clone your fork of this repository into this folder**.

> [!CAUTION]
> Regardless, ***do not*** clone this repository into `%HOMEPATH%\Documents\Rainmeter` and its subfolders.

```Batchfile
cd "%HOMEPATH%\Documents"
mkdir Repositories
cd .\Repositories
git clone https://github.com/(your GitHub user name)/quantoflx.git
cd .\quantoflx
```

Then, switch to the `globalization-ready` branch.

```Batchfile
git switch globalization-ready
```

Follow the instructions in the `README.md` file to manually install the Globalization Ready version of Quanto Flx.

There are files you need to translate or localize:

* `(.\Skins\)QuantoFlx\@Resources\Config\Language\en-us\*`
* `(.\Skins\)QuantoFlx\Package\*\@\Config\Language\en-us\*`
	* `(.\Skins\)QuantoFlx\Package\QuantoFlx.Gadgets\@\Config\Language\en-us\*`
	* `(.\Skins\)QuantoFlx\Package\QuantoFlx.Misc\@\Config\Language\en-us\*`
	* `(.\Skins\)QuantoFlx\Package\QuantoFlx.Shortcuts\@\Config\Language\en-us\*`
	* `(.\Skins\)QuantoFlx\Package\QuantoFlx.System\@\Config\Language\en-us\*`
	* `(.\Skins\)QuantoFlx\Package\~!Settings\@\Config\Language\en-us\*`
	* `(.\Skins\)QuantoFlx\Package\~~About\@\Config\Language\en-us\*`

Duplicate these `en-us` folder in their location and rename it as a language code:

1. Select the `en-us` folder.

<div align="center">
	<img width="645" alt="Before Translation #1" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/main/.github/images/Misc/Wiki/Guide-of-Translating-Quanto-Flx/0000.png">
</div>

2. Just Ctrl+C and then Ctrl+V to duplicate it.

<div align="center">
	<img width="645" alt="Before Translation #2" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/main/.github/images/Misc/Wiki/Guide-of-Translating-Quanto-Flx/0001.png">
</div>

3. Rename to the language code of your target language, such as `fr-fr` represents "français (France)" and `de-de` represents "Deutsch (Deutschland)".

<div align="center">
	<img width="645" alt="Before Translation #3" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/main/.github/images/Misc/Wiki/Guide-of-Translating-Quanto-Flx/0002.png">
</div>

This language code **must be a valid value in Windows**, as this language code will be used for most translations involving times and dates. For details, see [[MS-LCID]: Windows Language Code Identifier (LCID) Reference](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-lcid/a9eac961-e77d-41a6-90a5-ce1a8b0cdb9c).

You can edit these with any text editor. It is recommended to use **[Sublime Text](https://www.sublimetext.com/) with ["Rainmeter" package](https://thatsich.github.io/sublime-rainmeter) installed** or **[Visual Studio Code](https://code.visualstudio.com/) with ["Rainmeter Support" extension](https://github.com/will-shaw/ws-rainmeter) installed** for editing.

> [!IMPORTANT]
> When doing translations, check the files in the subfolders.

> [!CAUTION]
> To avoid garbled characters, you should:
>
> - For `inc` files, save files with **"UTF-16 LE" or "UTF-16 LE with BOM"** encoding.
>
> - For `txt` and `xml` files, if there is no special instruction, save it in **"UTF-8" or "UTF-8 with BOM"** encoding.

When you need to **test your translation**, please modify `Lg` Key Value in `QuantoFlx\@Resources\Config\Settings.inc` as the code of the language what you're translating, then refresh all skins.

## Description of language files

Every key has a name and a value, delimited by an equals sign `=`, and the name appears to the left of it. 

`(Key name) = (Key value)`

When translating, please **modify the key value, not its name**. If the key name and key value have different text, please translate based on the key value.

### About key names

| Key names starting with		| Represent as			|
|---------------------------------------|-------------------------------|
| `Tm.`					| Terms				|
| `St.`					| Sentences			|
| `Dv.`					| Default values		|
| `OpLs.*.Nm`				| The name of skin		|
| `OpLs.*.Dc`				| The description of skin	|
| Other keywords in language file	| Terms or sentences		|

### About key values

`#CRLF#` or `[#CRLF]` means "wrap the text to the next line".

There may be some [QFCTF identifiers](https://github.com/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFSDI-%E2%80%90-current-skin-path-%E2%80%90-skin-config-%E2%80%90-for-all-skin-types#with-quanto-flx-common-text-formats-support) in the text (such as `**`, `//`, `__`, etc). When translating, these identifiers should be added at the corresponding positions in the text.

There are **something you shouldn't translate**, such as names of variable keys (nouns enclosed in brackets `[]` or Tic Tac Letters `#`) , `%x`.

# I want to contribute to the translation, but how should I do?

## Create a Pull Request

1. **Fork** the repository, and **clone** the repository you just forked to your computer, then **switch** to the `globalization-ready` branch.

2. Complete your translation work:
	
	* Do it directly in this folder.

	* Alternatively, you can install manually following the instructions in the `README.md`, and then do the translation work in the installed folder. This helps you test the translations. Then, copy the translated `QuantoFlx` folder back into the `\Skins` folder of the repository folder.

3. Push the changes you make in `globalization-ready` branch of repository to GitHub.

	* Using **Git**:
	```Batchfile
	cd "%HOMEPATH%\Documents\Repositories\quantoflx"
	git add .
	git commit -m "Upload files"
	git push origin globalization-ready
	```

4. Create a pull request. Please provide the localized name of your language.

Your work will be adopted to be an available selection in Global Settings in the next version.

## Send to Our Email Address

1. **Fork** the repository, and **clone** the repository you just forked to your computer, then **switch** to the `globalization-ready` branch.

2. Complete your translation work:
	
	- Do it directly in this folder.

	- Alternatively, you can install manually following the instructions in the `README.md`, and then do the translation work in the installed folder. This helps you test the translations.

3. Pack these files into a zip archive and send it to the [Quanto Series email address](mailto://quantoseries@outlook.com) (either as an attachment or a web file sharing link). Please provide the localized name of your language and your GitHub user name.

Your work will be adopted to be an available selection in Global Settings in the next version.
