# About translation

Welcome your contributions of translation!

If you are interested in translation, please read the following.

# How to translate

## Translate on Crowdin (Recommended)

<a title="Crowdin" target="_blank" href="https://crowdin.com/project/quanto-flx"><img src="https://badges.crowdin.net/quanto-flx/localized.svg"></a>

Quanto Flx has [a corresponding translation project on Crowdin](https://crowdin.com/project/quanto-flx). It is **recommended** to go to Crowdin for translation.

The languages currently taking over on Crowdin are:

|														| Code		| Localized Name	|
|---------------------------------------------------------------------------------------------------------------|---------------|-----------------------|
| <img src="https://raw.githubusercontent.com/yammadev/flag-icons/refs/heads/master/png/DE.png" width="21">	| `de-de`	| Deutsch (Deutschland)	|
| <img src="https://raw.githubusercontent.com/yammadev/flag-icons/refs/heads/master/png/ES.png" width="21">	| `es-es`	| Español (España)	|
| <img src="https://raw.githubusercontent.com/yammadev/flag-icons/refs/heads/master/png/FR.png" width="21">	| `fr-fr`	| Français (France)	|
| <img src="https://raw.githubusercontent.com/yammadev/flag-icons/refs/heads/master/png/IT.png" width="21">	| `it-it`	| Italiano (Italia)	|
| <img src="https://raw.githubusercontent.com/yammadev/flag-icons/refs/heads/master/png/JP.png" width="21">	| `ja-jp`	| 日本語 (日本)		|
| <img src="https://raw.githubusercontent.com/yammadev/flag-icons/refs/heads/master/png/BR.png" width="21">	| `pt-br`	| Português (Brasil)	|
| <img src="https://raw.githubusercontent.com/yammadev/flag-icons/refs/heads/master/png/RU.png" width="21">	| `ru-ru`	| Русский (Россия)	|

Because some strings carry special instructions, please pay attention to the "context" and "file context" of the string when translating.

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Wiki/Guide-of-Translating-Quanto-Flx/0003.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Wiki/Guide-of-Translating-Quanto-Flx/0004.png">
	<img alt="Rainmeter Icon" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Wiki/Guide-of-Translating-Quanto-Flx/0003.png" width="2560">
</picture>

To maintain text consistency, be sure to use the given terminology for translation. If the terminology is different, the project administrator will attempt to correct your translation (if there are any mistakes, please vote or add a comment). In addition, there may be imperfections in the termbase, so please help us improve it.

There may be some [QFCTF identifiers](https://github.com/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFSDI-%E2%80%90-current-skin-path-%E2%80%90-skin-config-%E2%80%90-for-all-skin-types#with-quanto-flx-common-text-formats-support) in the text (such as `**`, `//`, `__`, etc). When translating, these identifiers should be added at the corresponding positions in the text.

There are **something you shouldn't translate**, such as names of variable keys (nouns enclosed in brackets `[]` or Tic Tac Letters `#`) , `%x`.

Key names starting with `Dv.` represent as "Default values". When you encounter a string of this type, pay attention to the "file context".

## Translate file by file

If the language you wish to submit is not listed above, you will need to translate each document individually and submit it to us.

Releases and pre-releases that are part of the same **"Globalization Ready" phase** have the same text files. The differences between the different phases of "Globalization Ready" will be mentioned in [the Patreon community](https://www.patreon.com/c/quantoseries) when the pre-release is released.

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
	<img width="645" alt="Before Translation #1" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Wiki/Guide-of-Translating-Quanto-Flx/0000.png">
</div>

2. Just Ctrl+C and then Ctrl+V to duplicate it.

<div align="center">
	<img width="645" alt="Before Translation #2" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Wiki/Guide-of-Translating-Quanto-Flx/0001.png">
</div>

3. Rename to the language code of your target language, such as `fr-fr` represents "Français (France)" and `de-de` represents "Deutsch (Deutschland)".

<div align="center">
	<img width="645" alt="Before Translation #3" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/snapshot/.github/images/Misc/Wiki/Guide-of-Translating-Quanto-Flx/0002.png">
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
>
> Third-party text editing software (such as those mentioned above) can often correctly identify the encoding and save in the original encoding, but there may be exceptions. The file encoding is often displayed in the lower right corner, so always pay attention to it when editing (if you can't see it, find a way to make it display the file encoding).

If you install it in Rainmeter, when you need to **test your translation**, modify `Lg` Key Value in `QuantoFlx\@Resources\Config\Settings.inc` as the code of the language what you're translating, then refresh all skins.

### Description of language files

Most language files are stored using `INI`/`INC` format files.

Every key has a name and a value, delimited by an equals sign `=`, and the name appears to the left of it. 

`(Key name) = (Key value)`

When translating, please **modify the key value, not its name**. If the key name and key value have different text, please translate based on the key value.

#### About key names

| Key names starting with		| Represent as			|
|---------------------------------------|-------------------------------|
| `Tm.`					| Terms				|
| `St.`					| Sentences			|
| `Dv.`					| Default values		|
| `OpLs.*.Nm`				| The name of skin		|
| `OpLs.*.Dc`				| The description of skin	|
| Other keywords in language file	| Terms or sentences		|

#### About key values

`#CRLF#` or `[#CRLF]` means "wrap the text to the next line".

There may be some [QFCTF identifiers](https://github.com/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFSDI-%E2%80%90-current-skin-path-%E2%80%90-skin-config-%E2%80%90-for-all-skin-types#with-quanto-flx-common-text-formats-support) in the text (such as `**`, `//`, `__`, etc). When translating, these identifiers should be added at the corresponding positions in the text.

There are **something you shouldn't translate**, such as names of variable keys (nouns enclosed in brackets `[]` or Tic Tac Letters `#`) , `%x`.

### How to submit

To submit, you can use one of two methods.

#### Fork, then create a pull request after translation

1. **Fork** the repository, and **clone** the repository you just forked to your computer.

2. Complete your translation work:
	
	* Do it directly in this folder.

	* Alternatively, you can install manually following the instructions in the `README.md`, and then do the translation work in the installed folder. This helps you test the translations. Then, copy the translated `QuantoFlx` folder back into the `\Skins` folder of the repository folder.

3. **Commit and push** the changes you make to GitHub.

4. **Create a pull request**. Please provide the localized name of your language.

Your work will be adopted to be an available selection in Global Settings in the next version.

#### Download and install the installation package, then send to our email address after translation

For the completeness of the text, you should select the **latest "Globalization Ready" pre-release** or the **latest release** for translation on [the releases page](https://github.com/stevehsudrawing/quantoflx/releases).

1. Download **the latest release marked "Globalization Ready"** and install it as normal.

2. Complete your translation work:
	
	* Do it directly in this folder.

3. **Pack the `QuantoFlx` folder** into a zip archive.

4. Send it to the [Quanto Series email address](mailto://quantoseries@outlook.com) (either as an attachment or a web file sharing link). Please provide the localized name of your language and your GitHub user name.

Your work will be adopted to be an available selection in Global Settings in the next version.
