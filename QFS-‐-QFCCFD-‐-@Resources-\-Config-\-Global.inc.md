# Navigation

[QFS](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-Home) ‐ [QFCCFD](https://github.com/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFCCFD-%E2%80%90-Home) ‐ @Resources \ Config \ Global.inc

> This article only introduces what you might need when writing skins.

- [Included Files](#included-files)
- [Variables](#variables)
	- [Constant Variables](#constant-variables)
	- [Variables](#variables-1)
- [Meter Styles](#meter-styles)
	- [More details of `St.Ft.CmTxFm`: Quanto Flx Common Text Formats](#more-details-of-stftcmtxfm-quanto-flx-common-text-formats)
	- [More details of `St.Bt.Gn`: Button Style, in response to one Hover Meter](#more-details-of-stbtgn-button-style-in-response-to-one-hover-meter)
	- [More details of `St.Bt.Mt`: Button Style, in response to multiple Hover Meters in a Group](#more-details-of-stbtmt-button-style-in-response-to-multiple-hover-meters-in-a-group)
	- [More details of `St.Bt.Sp`: Button Style for Shape Meters](#more-details-of-stbtsp-button-style-for-shape-meters)
	- [More details of `St.Rsz`: The entry of "Quick Resizing"](#more-details-of-strsz-the-entry-of-quick-resizing)

# Included Files

- `#@#Config\Settings.inc`
- `#@#Config\Language\en-us\Terms.inc`
- `#@#Config\Language\#Lg#\Terms.inc`
- `#@#Config\ColorScheme\#Cl.Sh#\#Sk.Ty#.inc`

# Variables

## Constant Variables

|	| Variable Name		| Friendly Name															| Description																				|
|-------|-----------------------|-------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 🟨	| `Pk@`			| The location of the package's `@` folder											| Use this variable to access the contents of the `@` folder in your package. You will see this variable in many places.						|
| 🟨	| `Ac.Variants`		| A group of commands that are executed when the "Variants..." option is selected in the skin's context menu or elsewhere	| Executing this command group will change the context menu used by the skin to the "Variants" list menu, changing back to the normal context menu when deselected.	|
| 🟨	| `Ac.Skin_Settings`	| A group of commands that are executed when the "Skin Settings" option is selected in the skin's context menu or elsewhere	| Executing this command group can switch the skin to `SkinSettings.ini` to provide a graphical interface so that users can easily set skin parameters.			|
| 🟨	| `Ac.Manage_Project`	| A group of commands that are executed when the "Manage Quanto Flx" option is selected in the skin's context menu or elsewhere	| Execute this command group to open the Quanto Flx Manager.														|
| 🟨	| `Ac.Unload`		| A group of commands that are executed when the "Unload" option is selected in the skin's context menu or elsewhere		| Even though you can write `[!DeactivateConfig "#CURRENTCONFIG#"]`, it is recommended to use this variable to perform the unloadation of the skin.			|
| 🟩	| `Lorem`		| Test text "Lorem Ipsum"													| Use this variable when you need to test your typography.														|
| 🟩	| `Tf_*`		| The format used to represent the current time when `Tf` is `*`								| Typically, use nested variables (`[#Tf_[#Tf]]`) to use it.														|
| 🟩	| `Tf_*_Ex`		| The format used when `Tf` is `*` to represent the current time, extended with an AM/PM indicator				| Typically, use nested variables (`[#Tf_[#Tf]_Ex]`) to use it.														|
| 🟩	| `Tf_*_AMPM`		| AM/PM indicator used when `Tf` is `*`												| Typically, use nested variables (`[#Tf_[#Tf]_AMPM]`) to use it.													|
| 🟩	| `Da.Sk`		| Disable stroke in `Shape` Meters												| This segment can be inserted in any `Shape` key in the `Shape` Meter to disable the default border of a shape.							|
| 🟩	| `Da.Bg`		| Disable background in `Shape` Meters to make a blank shape									| It's usually used in restricted zone.																	|
| 🟩	| `Fl.Cl.Bd`		| Shape Modifier: Fill in the color of borders			 								| -																					|
| 🟩	| `Fl.Cl.Ob`		| Shape Modifier: Fill in the color of option background			 						| -																					|
| 🟩	| `Fl.Cl.Hv`		| Shape Modifier: Fill in the color of hover background			 							| -																					|
| 🟩	| `Cl.Cb.*`		| The color of the check box when the value is `*` 										| Typically, use nested variables (`[#Cl.Cb.[#AnyVariable]]`) to use it. The value of `AnyVariable` must be `-1`, `0`, or `1`.						|

## Variables

|	| Variable Name	| Friendly Name					| Description																													|
|-------|---------------|-----------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 🟥	| `CM`		| The name of the context menu currently in use | You can use this command group to change the currently used context menu: `[!SetVariable "CM" "#Sk.Nm#.YourCustomContextMenu"][!Delay 16][!Update][!SkinCustomMenu][!Delay 16][!Update][!SetVariable "CM" "#Sk.Nm#.CMCommon"][!Update]`	|

# Meter Styles

| 	| Style Name		| Friendly Name							| Description																							| Suitable Meter Types	| Apply with ... Style	|
|-------|-----------------------|---------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|-----------------------|
| 🟨	| `St.ZnCt`		| Set `Mt.Zn` as `Container`					| In a `Panel` or `Window` type skin, all Meters except the Meters necessary for the panel appearance must have this Style applied.								| (All Meter Type)	| - 			|
| 🟨	| `St.Ft`		| Global Font Style						| All `String` Meters need to apply this Style, otherwise the text will be displayed abnormally.												| `String`		| -			|
| 🟨	| `St.Mi`		| Monochrome Icon Style						| When using a monochrome icon, you must apply this Style so that the icon is tinted with the foreground color.											| `Image`		| -			|
| 🟩	| `St.ZnCt2`		| Set `Mt.Zn2` as `Container`					| -																								| (All Meter Type)	| - 			|
| 🟩	| `St.ZnCt3`		| Set `Mt.Zn3` as `Container`					| -																								| (All Meter Type)	| - 			|
| 🟩	| `St.ZnCt4`		| Set `Mt.Zn4` as `Container`					| -																								| (All Meter Type)	| - 			|
| 🟩	| `St.Hv`		| Hover Style 							| Applying this Style makes the Meter hidden by default.																	| (All Meter Type)	| - 			|
| 🟩	| `St.Rz`		| Restricted Zone Style						| Applying this Style will make it impossible for the skin to be dragged from this Meter.													| (All Meter Type) 	| -	 		|
| 🟩	| `St.Sl`		| Protect text (Global Font) or Monochrome Icons from `Op.Fg`	| -																								| `String` and `Image`	| `St.Ft` or `St.Mi`	|
| 🟩	| `St.Ft.Bd`		| Make the text (Global Font) Bolder				| -																								| `String`		| `St.Ft`		|
| 🟩	| `St.Ft.Ww`		| Word warp							| -																								| `String` 		| `St.Ft` 		|
| 🟩	| `St.Ft.Splk`		| Superlink Style						| -																								| `String` 		| `St.Ft` 		|
| 🟩	| `St.Ft.Splk.Sl`	| Superlink Style, protecting text from `Op.Fg`			| -																								| `String` 		| `St.Ft` 		|
| 🟩	| `St.Ft.CmTxFm`	| Quanto Flx Common Text Formats (QFCTF)			| Apply this Style to enable QFCTF. [Learn more about it](#more-details-of-stftcmtxfm-quanto-flx-common-text-formats).										| `String` 		| `St.Ft` 		|
| 🟩	| `St.Bt.Gn`		| Button Style, in response to one Hover Meter 			| Apply this Style in response to a single hover Meter named `H#CURRENTSECTION#`. [Learn more about it](#more-details-of-stbtgn-button-style-in-response-to-one-hover-meter).			| (All Meter Type)	| - 			|
| 🟩	| `St.Bt.Mt`		| Button Style, in response to multiple Hover Meters in a Group	| Apply this Style in response to a hover Meter group named `H#CURRENTSECTION#`. [Learn more about it](#more-details-of-stbtmt-button-style-in-response-to-multiple-hover-meters-in-a-group).	| (All Meter Type)	| - 			|
| 🟩	| `St.Bt.Sp`		| Button Style for `Shape` Meters 				| Apply this Style in response to a hover Shape in this section. [Learn more about it](#more-details-of-stbtsp-button-style-for-shape-meters).							| `Shape`		| - 			|
| 🟩	| `St.MOAHdCs`		| Makes the cursor conform to the style of the button logic	| Change the shape of the mouse to a hand shape when it passes over the Meter.															| (All Meter Type)	| - 			|
| 🟩	| `St.Rsz`		| The entry of "Quick Resizing"					| Change the properties of the `Image` Meter so that it becomes a Quick Resize portal. [Learn more about it](#more-details-of-strsz-the-entry-of-quick-resizing).				| `Image`		| `St.Mi`		|

## More details of `St.Ft.CmTxFm`: Quanto Flx Common Text Formats

Apply this Style to enable Quanto Flx Common Text Formats (aka QFCTF).

Insert the following code into the two ends of the text you want to modify its style, you can get the corresponding style. Nested style is supported. Insert a "\\" into the code to escape formatting.

| Code		| Description							|
|--------------:|:--------------------------------------------------------------|
| `//`		| Italic text.							| 
| `**`		| Bold text.							|
| `__`		| Underline text.						|
| `--`		| Strikethrough text.						|
| ` `` `	| Monospaced text.						|
| `^^`		| Uppercased text.						|
| `@@`		| Tint the text to the accent color.				|
| `@^0`		| Tint the text to the color Black `rgb(0, 0, 0)`.      	|
| `@^1`		| Tint the text to the color Red `rgb(170, 0, 0)`.    		|
| `@^2`		| Tint the text to the color Yellow `rgb(170, 85, 0)`.   	|
| `@^3`		| Tint the text to the color Green `rgb(0, 170, 0)`.    	|
| `@^4`		| Tint the text to the color Cyan `rgb(0, 170, 170)`.  		|
| `@^5`		| Tint the text to the color Blue `rgb(0, 0, 170)`.    		|
| `@^6`		| Tint the text to the color Magenta `rgb(170, 0, 170)`.  	|
| `@^7`		| Tint the text to the color Light Gray `rgb(170, 170, 170)`.	|
| `@^8`		| Tint the text to the color Gray `rgb(85, 85, 85)`.   		|
| `@^9`		| Tint the text to the color Bright Red `rgb(255, 85, 85)`.  	|
| `@^A`		| Tint the text to the color Bright Yellow`rgb(255, 255, 85)`. 	|
| `@^B`		| Tint the text to the color Bright Green`rgb(85, 255, 85)`.  	|
| `@^C`		| Tint the text to the color Bright Cyan`rgb(85, 255, 255)`. 	|
| `@^D`		| Tint the text to the color Bright Blue`rgb(85, 85, 255)`.  	|
| `@^E`		| Tint the text to the color Bright Magenta`rgb(255, 85, 255)`. |
| `@^F`		| Tint the text to the color White `rgb(255, 255, 255)`.	|
| `+-3`		| Smaller text (6.2 pt).					|
| `+-2`		| Smaller text (7.29 pt).					|
| `+-1`		| Smaller text (8.55 pt).					|
| `++1`		| Larger text (11.73 pt).					|
| `++2`		| Larger text (13.7 pt).					|
| `++3`		| Larger text (16 pt).						|

The following is a sample text and its rendering effect:

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/main/.github/images/Misc/QFCTFPreview_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/main/.github/images/Misc/QFCTFPreview_1.png">
	<img alt="Quanto Flx Common Text Formats Demo #1" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/main/.github/images/Misc/QFCTFPreview_0.png" align="right" width="190">
</picture>

```
Noticed? You can __style your text__! **Double-click here** to learn how it works.
//Italic//    **Bold**
__Underline__ --Strikethrough--
``Monospaced``  ^^Uppercased^^
@@Colored@@   __**@@Nested Style!@@**__
+-3TEX+-3+-2TEX+-2+-1TEX+-1TEX++1TEX++1++2TEX++2++3TEXT++3
@^F█@^F@^7█@^7@^8█@^8@^0█@^0@^1█@^1@^2█@^2@^3█@^3@^4█@^4@^5█@^5@^6█@^6@^9█@^9@^A█@^A@^B█@^B@^C█@^C@^D█@^D@^E█@^E
*\*Insert \ to escape formatting*\*
```

<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/main/.github/images/Misc/QFCTFPreview1_0.png">
	<source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/main/.github/images/Misc/QFCTFPreview1_1.png">
	<img alt="Quanto Flx Common Text Formats Demo #2" src="https://raw.githubusercontent.com/stevehsudrawing/quantoflx/main/.github/images/Misc/QFCTFPreview1_0.png" align="right" width="190">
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

## More details of `St.Bt.Gn`: Button Style, in response to one Hover Meter

Apply this Style in response to a single hover Meter named `H#CURRENTSECTION#`.

Here is an example:

```INI
[Mt.Sample]
Meter=Image
MeterStyle=St.ZnCt|St.Mi|St.Bt.Gn
X=(16*#Sc#)
Y=(16*#Sc#)
ImageName=#Pk@#Image\MonoIcons\16\Sample
W=(16*#Sc#)
H=(16*#Sc#)

[HMt.Sample]
Meter=Shape
MeterStyle=St.ZnCt|St.Hv
X=(-4*#Sc#)r
Y=(-4*#Sc#)r
Shape=Rectangle 0,0,(24*#Sc#),(24*#Sc#),(#Cr#/2),(#Cr#/2) | #Da.Sk# | #Fl.Cl.Hv#
```

The `HMt.Sample` Meter is hidden by default and will only be displayed when the cursor is above the `Mt.Sample` Meter.

## More details of `St.Bt.Mt`: Button Style, in response to multiple Hover Meters in a Group

Apply this Style in response to a hover Meter group named `H#CURRENTSECTION#`.

Here is an example:

```INI
[Mt.Sample]
Meter=Image
MeterStyle=St.ZnCt|St.Mi|St.Bt.Mt
X=(16*#Sc#)
Y=(16*#Sc#)
ImageName=#@#Image\MonoIcons\16\Close
W=(16*#Sc#)
H=(16*#Sc#)

[Mt.Sample.Hover.1]
Meter=Shape
MeterStyle=St.ZnCt|St.Hv
X=(-4*#Sc#)r
Y=(-4*#Sc#)r
Shape=Rectangle 0,0,(24*#Sc#),(24*#Sc#),(#Cr#/2),(#Cr#/2) | #Da.Sk# | Fill Color 196,43,28
Group=HMt.Sample

[Mt.Sample.Hover.2]
Meter=Image
MeterStyle=St.ZnCt|St.Hv
X=(16*#Sc#)
Y=(16*#Sc#)
ImageName=#@#Image\MonoIcons\16\Close
W=(16*#Sc#)
H=(16*#Sc#)
Group=HMt.Sample
```

`Mt.Sample.Hover.1` and `Mt.Sample.Hover.2` Meters are hidden by default and will only be displayed when the cursor is above the `Mt.Sample` Meter.

## More details of `St.Bt.Sp`: Button Style for `Shape` Meters

Apply this Style in response to a hover Shape in this section.

Once this style has been applied, you need to add the modifier `Extend Hover` to the topmost shape in this `Shape` Meter instead of `Fill`.

Here is an example:

```INI
[Mt.SampleButton]
Meter=Shape
MeterStyle=St.ZnCt|St.Bt.Sp
Shape=Rectangle 0,0,(24*#sc#),(24*#sc#),(#Cr#/2),(#Cr#/2) | #da.sk# | #Fl.Cl.Ob#
Shape2=Rectangle (#sc#),(#sc#),(22*#sc#),(22*#sc#),(min((#Cr#/2-#sc#),0)),(min((#Cr#/2-#sc#),0))
Shape3=Combine Shape | Exclude Shape2
Shape4=Rectangle 0,0,(24*#sc#),(24*#sc#),(#Cr#/2),(#Cr#/2) | #da.sk# | #Fl.Cl.Ob#
Shape5=Rectangle 0,0,(24*#sc#),(24*#sc#),(#Cr#/2),(#Cr#/2) | #da.sk# | Extend Hover
```

When the cursor is moved to this Meter, the Meter will change color (depending on the color scheme you are using).

## More details of `St.Rsz`: The entry of "Quick Resizing"

Change the properties of the `Image` Meter so that it becomes a Quick Resize portal.

Specifically, the `Image` Meter with this Style applied will become a Quick Resize portal. By default, when the cursor is placed on this Meter, the cursor will change shape, and holding down the left mouse button will change the skin to `Resizing.ini` Config, and then drag the mouse and release to complete the resize.

This Style changes the position of the Meter to the bottom right corner of the skin, so it is usually not necessary to change the position. To sum up, if you need to use the quick resize feature, you just need to add this section at the end of your Skin Config:

```INI
[Mt.Rsz]
Meter=Image
MeterStyle=St.ZnCt|St.Mi|St.Rsz
```

In general, if you need to modify its behavior, you can add the following two keys and modify them:

```INI
LeftMouseDownAction=[!Delay 500][!ActivateConfig "#CURRENTCONFIG#" "Resizing.ini"]
MouseActionCursorName=SIZE_NWSE
```