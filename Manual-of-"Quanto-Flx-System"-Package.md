> [!NOTE]
> This manual still has some imperfections (in ["Parameters & Variables" section](#Parameters--Variables)). If you have suggestions, you can [create an issue](/SteveHsuDrawing/quantoflx/issues).

> [!TIP]
> Use a widescreen device such as a computer or tablet for better readability.

# Content

* [Before you use them](#Before-you-use-them)

| Item | Item | Item | Item |
|:-:|:-:|:-:|:-:|
| [Generic System Monitoring Skins](#Generic-System-Monitoring-Skins) | [CPU Processors](#CPU-Processors) | [Network](#Network) | [Recycle Bin](#Recycle-Bin) |
| [Screen Brightness](#Screen-Brightness)| [Top Process](#Top-Process) | [Volume](#Volume)| |

# Before you use them

Most of the features of these skins rely on third-party system monitoring software to provide information. If such software is not installed on your device, or has not been configured, you will **only be able to use limited functionality**.

You will need to set up your system monitoring software and skin configurations accordingly for your device.

Currently, **AIDA64** and **HWiNFO** are supported.

## Install & Configure your System Monitoring Software

If your device does not have a system monitoring software installed, please click the link below to download it:

* **[AIDA64](https://www.aida64.com/)**

> The advantage of AIDA64 is that **its configuration is relatively simple**. However, it should be noted that AIDA64 is a **paid software** with a trial period of 30 days.

* **[HWiNFO](https://www.hwinfo.com/)**

> HWiNFO is **free software**, and its authors work closely with the Rainmeter community to keep it as free as possible. Although Quanto Flx does not require its Pro version to be installed on your device, I personally recommend that you at least purchase a copy to show your appreciation.

> [!IMPORTANT]
> If you are using a 64-bit system, please **download the 64-bit version** instead of the 32-bit version.

<details>

<summary>For AIDA64 Users</summary>

### For AIDA64 Users

1. Open AIDA64, cilck "File" at menu and select "Preferences".

2. Down "Hardware Monitoring" category at the left menu, select "External Applications" page, check "Enable writing sensor values to Registry" at right. Check the [required entries](#Parameters--Variables) in the list.

3. Confirm all the dialog, and refresh these skins. Ensure that AIDA64 is running in the background.

</details>

<details>

<summary>For HWiNFO Users</summary>

### For HWiNFO Users

1. When you launch it for the first time, check "Sensors-only", then click "Start".

<div align="center">
	<img width="500" alt="19" src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/4eee3a8f-4363-406d-8475-412d89fb0b20">
</div>

2. You will open Sensors Status. Click "Configure Sensors" below.

<div align="center">
	<img width="750" alt="19" src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/703dc479-8328-447d-b88b-fbace386ed1a">
</div>

3. Click "Main Settings", and set up as shown below.

<div align="center">
	<img width="750" alt="19" src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/adac1eeb-4603-458c-bb44-72cd06536f4d">
</div>

4. Click "OK" to go back to Sensor Settings, then select "HWiNFO Gadget" at the top, and check "Enable reporting to Gadget" below.

<div align="center">
	<img width="750" alt="19" src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/b102bbfa-f975-4b0f-b2f3-51d719bf6569">
</div>

5. Enable the [required entries](#Parameters--Variables) in the list. If you need to make an entry available:
   
   1. Click this entry in the window.
   
   2. Check "Report value in Gadget". 
   
   3. **Once you've made all the entries you need available, you'll need to look at the list from the beginning and record the index of the enabled entries. This will facilitate subsequent setups.**

6. When you're done, click OK and let HWiNFO keep running in the background.

</details>

## Additional Configuration Files

### Overview

Some skins require additional settings in addition to their own skin settings in order to obtain information from system monitoring software.

You can view them by clicking the "Browse Files" button next to "Edit Additional Configurations" option in the Package's "Settings" page, or by opening the skin settings for these skins and selecting "Edit Configurations".

For an entry, there are four variables that can be set:

> `IN` refers to the internal name.

| Variable Name | Description | Possible Value |
|-|-|-|
| `SMLs.(IN).Show` | It determines whether this entry is displayed in the skin. | 0 - Hide<br>1 - Show |
| `SMLs.(IN).RSKN` | It determines which value in the registry this entry reads. | **AIDA64** - The full name of the value<br>**HWiNFO** - Index displayed in HWiNFO, just numbers |
| `SMLs.(IN).Sbtt` | It determines which keywords will be replaced in the displayed text. [Regular expressions](https://perldoc.perl.org/perlre) are supported. | Format: `"pattern1":"replacement1","pattern2":"replacement2"`<br>[Rainmeter Manual](https://docs.rainmeter.net/manual/measures/general-options/substitute/#Substitute) |
| `SMLs.(IN).Sufx` | It determines its suffix and usually its unit. | Its unit |

It can be seen that these skins read the information of system monitoring software through the *Registry*. Once you have followed [the instructions above](#Install--Configure-your-System-Monitoring-Software), you should be able to find the values under the following keys:

> For 32-bit systems, `64` below needs to be replaced with `32`.

| Software | Key |
|-|-|
| AIDA64 | `Computer\HKEY_CURRENT_USER\Software\FinalWire\AIDA64\SensorValues` |
| HWiNFO | `Computer\HKEY_CURRENT_USER\Software\HWiNFO64\VSB` |

<details>

<summary>For AIDA64 Users</summary>

In AIDA64, an entry in the registry is divided into two values:

> `A` represents the abbreviation of the hardware type in AIDA64, and `T` represents the type of this value, including:
> 
> | Type | Description | Possible Unit |
> |-|-|-|
> | `F` | Fan speed | `RPM` / `%` |
> | `P` | Power | `W` |
> | `S` | Speed, Clock or Description | (Depends on the situation) |
> | `T` | Temperature | `°C` / `°F` |
> | `V` | Voltage | `V` |

| Value | Description |
|-|-|
| `Label.(T)(A)` | The label of this sensor. | 
| `Value.(T)(A)` | The raw value reported by this sensor. | 

</details>

<details>

<summary>For HWiNFO Users</summary>

In HWiNFO, an entry in the registry is divided into five values:

> `I` represents the index of this sensor in HWiNFO.

| Value | Description |
|-|-|
| `Color(I)` | This refers to the color of the entries displayed in Windows 7 Gadgets. **This has nothing to do with Quanto Flx.** | 
| `Label(I)` | The label of this sensor. | 
| `Sensor(I)` | The hardware name corresponding to this sensor. | 
| `Value(I)` | The **value** reported by this sensor. It **comes with units**, but Quanto Flx uses **raw values**, so this has nothing to do with Quanto Flx. | 
| `ValueRaw(I)` | The **raw value** reported by this sensor. | 

</details>

### Parameters & Variables

> `IN` refers to the internal name. `*` refers to the coatings, which represents any number or letters.

Your device may not have all of the below parameters, or some of the parameters may use different names. Please configure **as many of them as possible** according to your device. If you want to hide some parameters because they do not exist, please set `SMLs.(IN).Show` variable as `0`.

For HWiNFO users, please try to find the following entries **ALL AT ONCE**, because in HWiNFO, the index of the sensors may change as the order changes, making the previously set index list unusable.

#### Battery

Find these in your system monitoring software:

| Internal Name | Friendly Name | Possible Unit | Possible Name in AIDA64 | Possible Name in HWiNFO |
|-|-|-|-|-|
| `CurrentCharge` | Current Charge | `Wh` | - | 🕒 Remaining Capacity [Battery] |
| `MaxCharge` | Max Charge | `Wh` | - | - |
| `WearLevel` | Wear Level | `%` | Battery Wear Level `Value.SBATTWEARLVL` | 🕒 Wear Level [Battery] |
| `Voltage` | Voltage | `V` | Battery `Value.VBATT` | ⚡ Battery Voltage [Battery] |
| `ChargeRate` | Charge Rate | `W` / `%` | Battery Charge Rate `Value.PBATTCHR` | - |

#### Cooling Fans

Find these in your system monitoring software:

| Internal Name | Friendly Name | Possible Unit | Possible Name in AIDA64 | Possible Name in HWiNFO |
|-|-|-|-|-|
| `CoolingFanSpeed` | Cooling Fan Speed | `RPM` / `%` | Chassis #\* `Value.FCHA*` | - |
| `MaxCoolingFanSpeed` | Maximum Cooling Fan Speed | `RPM` | - | - |

Then, you need to pay attention to how this entry expresses the fan speed so you can set the `Expression` variable:

| Value | Description |
|-|-|
| `0` | Percentage, in "%" as its unit |
| `1` | Specific value, fixed maximum value, in "RPM" as its unit |
| `2` | Specific value, dynamic maximum value, in "RPM" as its unit |

If you set `Expression` to `1`, you also need to set `MaxValue` (in `RPM`).

#### CPU

Find these in your system monitoring software:

| Internal Name | Friendly Name | Possible Unit | Possible Name in AIDA64 | Possible Name in HWiNFO |
|-|-|-|-|-|
| `CPUClock` | CPU Clock | `MHz` | CPU Clock `Value.SCPUCLK` | 🕒 Core Clocks [CPU] |
| `Temperature` | Temperature | `°C` / `°F` | CPU Package `Value.TCPUPKG` | 🌡️ Core Max [CPU: DTS] / 🌡️ CPU(Tdie) [-] / 🌡️ CPU (Tctl/Tdie) [-] |
| `CoolingFanSpeed` | Cooling Fan Speed | `RPM` | CPU `Value.FCPU` | - |
| `Voltage` | Voltage | `V` | CPU `Value.VCPU` | ⚡ Core VIDs [CPU] |
| `Power` | Power | `W` | CPU Package `Value.PCPUPKG` | ⚡ CPU Package Power [CPU: Enhanced] |

#### CPU Processors

Find these in your system monitoring software:

| Internal Name | Friendly Name | Possible Unit | Possible Name in AIDA64 | Possible Name in HWiNFO |
|-|-|-|-|-|
| `Temperature` | Temperature | `°C` / `°F` | CPU Core #* `Value.TCC-*-*` | 🌡️ \*-core \* [CPU: DTS] |
| `CPUClock` | CPU Clock | `MHz` | CPU Core #* Clock `Value.SCC-*-*` | 🕒 \*-core \* Clocks [CPU] |

> These system monitoring software monitors *physical* CPU cores, not *logical* CPU cores. Most computers today are *hyperthreaded*, which means that one *physical* CPU core can run two threads, and therefore, will be seen as two *logical* CPU cores in Windows. Some newer CPUs have hybrid CPU cores, which will be distinguished as hyperthreaded performance cores (P-core) and low-power efficiency cores (E-core) in these system monitoring software. In this skin, one *physical* core is seen as two *logical* cores.

#### GPU

Find these in your system monitoring software:

| Internal Name | Friendly Name | Possible Unit | Possible Name in AIDA64 | Possible Name in HWiNFO |
|-|-|-|-|-|
| `Utilization` | Utilization | `%` | GPU\* Utilization `Value.SGPU*UTI` | 🕒 GPU Core Load [GPU] |
| `Temperature` | Temperature | `°C` / `°F` | GPU\* `Value.TGPU*` | 🌡️ GPU Temperature [GPU] |
| `Clock` | Clock | `MHz` | GPU\* Clock `Value.SGPU*CLK` | 🕒 GPU Clock [GPU] |
| `CoolingFanSpeed` | Cooling Fan Speed | `RPM` | GPU\* `Value.FGPU*` | - |
| `Voltage` | Voltage | `V` | GPU\* `Value.VGPU*` | ⚡ GPU Core Voltage [GPU] |
| `Power` | Power | `W` | GPU\* `Value.PGPU*` | ⚡ GPU Power [GPU] |

#### Physical Drives

Find these in your system monitoring software:

| Internal Name | Friendly Name | Possible Unit | Possible Name in AIDA64 | Possible Name in HWiNFO |
|-|-|-|-|-|
| `Name` | Name | - | (The Hardware Name of Hard Disk) `Label.THDD*` | (Not required) |
| `Temperature` | Temperature | `°C` / `°F` | (The Hardware Name of Hard Disk) `Value.THDD*` | 🌡️ Drive Temperature [S.M.A.R.T.] |
| `Voltage` | Voltage | `V` | (The Hardware Name of Hard Disk) `Value.VHDD*` | - |
| `RemainingLife` | Remaining Life | `%` | - | 🕒 Drive Remaing Life [S.M.A.R.T.] |

Then, you need to determine which *logical* hard disks this *physical* hard disk corresponds to. Set the `Partition.*` variable to `1` to indicate that this *logical* hard disk belongs to this *physical* hard disk, otherwise set it to `0`.

> *Logical* hard disk refers to the partition of *physical* hard disk by Windows, such as `C:`, `D:`, etc.

#### RAM

Find these in your system monitoring software:

| Internal Name | Friendly Name | Possible Unit | Possible Name in AIDA64 | Possible Name in HWiNFO |
|-|-|-|-|-|
| `Clock` | Clock | `MHz` | Memory Clock `Value.SMEMCLK` | 🕒 Memory Clock [Memory Timings] |
| `Speed` | Speed | - | Memory Speed `Value.SMEMSPEED` | - |
| `Timings` | Timings | - | Memory Timings `Value.SMEMTIM` | - |

#### Video Memory

Find these in your system monitoring software:

| Internal Name | Friendly Name | Possible Unit | Possible Name in AIDA64 | Possible Name in HWiNFO |
|-|-|-|-|-|
| `FreeVideoMemory` | Free Video Memory | (Determined by `Unit` variable) | Free Video Memory `Value.SFREEVMEM` | 🕒 GPU Memory Available [GPU] |
| `UsedVideoMemory` | Used Video Memory | (Determined by `Unit` variable) | Used Video Memory `Value.SUSEDVMEM` | 🕒 GPU Memory Allocated [GPU] |
| `TotalVideoMemory` | Total Video Memory | (Determined by `Unit` variable) | - | - |

Then, you need to determine how the **total video memory** is calculated using the `OperationMethod` variable:

| Value | Description |
|-|-|
| `0` | Total Video Memory is already known |
| `1` | Free Video Memory + Used Video Memory |

# Generic System Monitoring Skins

"Generic System Monitoring Skins" is a collective name for the following 11 skins:

| Item | Item | Item | Item |
|-|-|-|-|
| Battery | Cooling Fans (8) | Customizable Skins (16) | CPU |
| Drives (26) | GPU (8) | Network | Physical Drives (8) |
| RAM | System | Video Memory | |

## Usage

## Skin Settings

## "Skin Settings" Configuration File (Advanced)

Generally, you don't need to understand this section unless you want to create a system monitor yourself.

<details>

<summary>Click to view content</summary>

WRITE HERE

</details>

# CPU Processors

Displays the current CPU usage for each processor.

## Usage

## Skin Settings

| Option | Type | Possible Values | Default | Description |
|-|-|-|-|-|
| A | B | C | D | E |

# Network

Displays the traffic and the current network conditions.

## Usage

## Skin Settings

| Option | Type | Possible Values | Default | Description |
|-|-|-|-|-|
| A | B | C | D | E |

# Recycle Bin

Same as the "Recycle Bin" icon on the desktop.

## Usage

## Skin Settings

| Option | Type | Possible Values | Default | Description |
|-|-|-|-|-|
| A | B | C | D | E |

# Screen Brightness

Option to adjust the brightness of the screen.

## Usage

## Skin Settings

| Option | Type | Possible Values | Default | Description |
|-|-|-|-|-|
| A | B | C | D | E |

# Top Process

Displays the processes that use the highest resources.

## Usage

## Skin Settings

| Option | Type | Possible Values | Default | Description |
|-|-|-|-|-|
| A | B | C | D | E |

# Volume

Options to adjust the global volume or the volume of each app.

## Usage

## Skin Settings

| Option | Type | Possible Values | Default | Description |
|-|-|-|-|-|
| A | B | C | D | E |