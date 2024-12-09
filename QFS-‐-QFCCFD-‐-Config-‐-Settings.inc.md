# Navigation

[QFS](/stevehsudrawing/quantoflx/wiki/QFS) ‐ [QFCCFD](/stevehsudrawing/quantoflx/wiki/QFS-%E2%80%90-QFCCFD) ‐ `@Resources` - `Config` - `Settings.inc`

> This article only introduces what you might need when writing skins.

- [Variables](#variables)
	- [Constant Variables](#constant-variables)

# Variables

## Constant Variables

|	| Variable Name	| Friendly Name					| Description																											|
|-------|---------------|-----------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 🟩	| `Sy.Vr`	| System Version				| `11` - Windows 11 or newer	<br>`10` - Windows 10	<br>`8` - Windows 8 or other	<br>`7` - Windows 7 or older	<br>This variable is usually used with additionally including `#@#\Config\Parameter\SystemDefault.inc`.	|
| 🟩	| `Sy.Dpi`	| System DPI					| This variable is commonly used to counteract the scaling of text in text boxes generated using the Measure of the `InputText` Plugin.												|
| 🟩	| `Sy.Drv`	| System Drive					| The typical value for this variable is a letter, representing the system drive letter.																	|
| 🟩	| `Us.Nm`	| Username					| -																												|
| 🟩	| `Us.Im`	| User Image Path				| -																												|
| 🟩	| `Lg`		| Language					| This variable is usually used with additionally including `#@#\Config\Language\#Lg#\TimeDatePlacematic.inc`. To use a language file inside a Package, you should use the `Lg.Pk` variable.					|
| 🟩	| `Un`		| Units						| `0` - Metric	<br>`1` - Imperial																								|
| 🟩	| `Tf`		| Time Format					| `0` - 12-hour	<br>`1` - 24-hour																								|
| 🟩	| `Ft.Fc.Gn`	| General Font					| -																												|
| 🟩	| `Ft.Fc.Cl`	| Clock Font					| -																												|
| 🟩	| `Ft.Wt.Gn`	| Weight of General Font			| -																												|
| 🟩	| `Ft.Wt.Cl`	| Weight of Clock Font				| -																												|
| 🟩	| `Ft.Sc.Gn`	| Scaling of General Font			| -																												|
| 🟩	| `Cr`		| Corner radius					| -																												|
| 🟩	| `Op.Fg`	| Opacity of Foreground				| -																												|
| 🟩	| `Ppos.X`	| Panel Position Offset (px) (Horizontal)	| -																												|
| 🟩	| `Ppos.Y`	| Panel Position Offset (px) (Vertical)		| -																												|
| 🟨	| `Sc`		| Scaling					| All key values related to SIZE and POSITION in ALL Meters MUST be multiplied by `#Sc#` to adapt to scaling.															|
| 🟩	| `Em`		| Energy-Saving Mode				| `0` - OFF	<br>`1` - ON																									|
| 🟩	| `TcMd`	| Touch Screen Mode				| `0` - OFF	<br>`1` - ON																									|
