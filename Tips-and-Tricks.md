# Content

- Overview
- Use "Combination" function to organize your layout
- Use "Gradient Background" function to colorize your panels
- [Create a special shortcut](#create-a-special-shortcut)
	- [Create a shortcut to a website](#create-a-shortcut-to-a-website)
	- [Create a shortcut to a Modern/UWP/Windows 11 program](#create-a-shortcut-to-a-modernuwpwindows-11-program)
- Use "Shortcut Group" function to conformity your shortcuts

# Create a special shortcut

Quanto Flx can quickly add a shortcut to a local file/executable program, but a shortcut to a website or Metro/Modern/UWP/Windows 11 program cannot be added via this method. The following tutorial shows you how to add them.

## Create a shortcut to a website

First of all, you need to prepare an image as an icon for this shortcut. You should be able to find the image you need from some icon set websites.

Then, go to Quanto Flx Manager -> "Quanto Flx Shortcuts" package -> "Customization" page, and click "+" button in the page -> choose "I want to completely customize a shortcut" in the Shortcut Wizard. Then: 

- Enter the name of the website as its "Name".

- Enter the URL of the website as its "Target".

- Select the image that you have been downloaded just now as its "Icon".

You can also click "Show advanced settings" to make further settings of this shortcut. When you're done, click "Next" -> "Apply" to make a shortcut.

## Create a shortcut to a Modern/UWP/Windows 11 program

> It is recommended to install [Everything](https://www.voidtools.com/) before doing the following. This will help find the required files or folders faster.

First, you need to be clear about which app you want to add a shortcut. This tutorial uses "Microsoft Copilot" as an example. The necessary information for a shortcut is a name, a target, and an icon. This tutorial will explain how to find the latter two.

Then, use File Explorer to one of the following folders:

- `C:\Users\(Your User Name)\AppData\Local\Microsoft\Windows\Application Shortcuts`

- `C:\Users\(Your User Name)\AppData\Local\Packages`

You should be able to see the list of apps from one of the folders. Search `Copilot` in this folder and you'll see a sub-folder named `Microsoft.Copilot_8wekyb3d8bbwe`, which is the "internal name" of this app.

You need to know how to open it via a Shell command. The command format to open it is:

- `Shell:AppsFolder\(App internal name)!App`

Now that we know the internal name of this application, we can write a Shell command as follows:

- `Shell:AppsFolder\Microsoft.Copilot_8wekyb3d8bbwe!App`

This will serve as **the target** of the shortcut. At this time, you can open Notepad and jot it down.

With [Everything](https://www.voidtools.com/), you can quickly find the app's icon from your device instead of having to look for it online. Open Everything and then select "Search" menu -> check "Match Path" and "Enable Regex" -> search `Microsoft.Copilot.*_8wekyb3d8bbwe` (Note `.*` in the middle of the search keyword), and you should be able to see the app's icon image from it.

In general, images with a file name with `targetsize-256` are best used as shortcut icons. Right-click the **icon image** -> click "Open Path" -> copy the path. At this time, you can jot it down to the Notepad too.

Now we've got everything in place. Go to Quanto Flx Manager -> "Quanto Flx Shortcuts" package -> "Customization" page, and click "+" button in the page -> choose "I want to completely customize a shortcut" in the Shortcut Wizard. Then: 

- Enter the name of this app as its "Name".

- Enter `Shell:AppsFolder\(App internal name)!App` (the Shell command mentioned above) as its "Target".

- Set the icon:

	- Click "Select" button next to the text box of "Icon".

	- In a new window, go to the directory where the icon image just mentioned is located.

	- Select the biggest icon image in the folder. In general, images with a file name with `targetsize-256` are best used as shortcut icons.

You can also click "Show advanced settings" to make further settings of this shortcut. When you're done, click "Next" -> "Apply" to make a shortcut.