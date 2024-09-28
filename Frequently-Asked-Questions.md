# Content
- [It fails to initialize Quanto Flx, and I can't even launch Rainmeter any more.](https://github.com/SteveHsuDrawing/quantoflx/wiki/Guide-for-New-Users#if-it-fails-to-initialize-the-default-layout)
- [Skins appeared blurry on my computer screen.](https://github.com/SteveHsuDrawing/quantoflx/wiki/Guide-for-New-Users#if-the-rainmeter-skins-appear-blurry-on-your-device)
- [It seems that skins always flicker when Quanto Flx Manager is changing pages or when the skin is refreshed?](#it-seems-that-skins-always-flicker-when-quanto-flx-manager-is-changing-pages-or-when-the-skin-is-refreshed)
- [Rainmeter crashed along with Quanto Flx after I did certain things.](#rainmeter-crashed-along-with-quanto-flx-after-i-did-certain-things)
- [Quanto Flx slowed down my computer.](#quanto-flx-slowed-down-my-computer)
- [I accidentally set a skin to be "click through", now I can't access it.](#i-accidentally-set-a-skin-to-be-click-through-now-i-cant-access-it)
- [I can't control my music player with the "Media Control" skin.](https://github.com/SteveHsuDrawing/quantoflx/wiki/Manual-of-%22Quanto-Flx-Gadgets%22-Package#recommended-settings)
- [Most of the skins of Quanto Flx System show abnormal parameters, they show 0 or just blank.](https://github.com/SteveHsuDrawing/quantoflx/wiki/Manual-of-%22Quanto-Flx-System%22-Package#before-you-use-them)
- [I would like to report a problem to you.](https://github.com/SteveHsuDrawing/quantoflx/issues)

# It seems that skins always flicker when Quanto Flx Manager is changing pages or when the skin is refreshed?

This is caused by the "Blur Mode" being set to "Plugin", which will cause the background blur effect to not be rendered when the skin is loading content, making it look like it is "flickering". This is normal and there is currently no way to improve it.

# Rainmeter crashed along with Quanto Flx after I did certain things.

Most of the time this happens *randomly* when there are no obvious performance issues, so you don't need to worry about it if Rainmeter restarts normally. However, if it crashes every time you perform the same operation, please [file an issue](https://github.com/SteveHsuDrawing/quantoflx/issues).

If this crash prevents you from launching Rainmeter again, find the Rainmeter shortcut or executable program itself and *hold down Ctrl* while trying to open it again to load Safe Layout. Then start Rainmeter Manager, open the "Layouts" page and try to load the `@Backup` layout.

If you can't load the `@Backup` layout, please go to `%AppData%\Rainmeter\Layouts\@Backup` and open `Rainmeter.ini`, then delete the section corresponding to the skin that prevents your Rainmeter from starting, then save and restart Rainmeter with Safe Layout as above.

> The section corresponding to a skin is similar to this:
> ```INI
> [QuantoFlx\Package\~!Settings\Main]
> Active=1
> KeepOnScreen=0
> WindowX=256
> WindowY=256
> ClickThrough=0
> Draggable=1
> SnapEdges=0
> AlwaysOnTop=0
> ```

In addition, you can also restore the skin settings manually. Go to `%UserProfile%\Documents\Rainmeter\Skins\QuantoFlx\Package\(The package to which the skin belongs)\@\Config`, copy the default settings (`INC` flie) of the problematic skin in `Default` folder, then paste and overwrite it to `SkinSettings` folder. Then you can try to restart Rainmeter.

Afterwards, please mention the problem in [Issues](https://github.com/SteveHsuDrawing/quantoflx/issues) and describe what you did to make it stop working properly. This may be due to incorrect operation or defects in the skin itself.

# Quanto Flx slowed down my computer.

Loading too many skins may slow down your computer. You should unload some skins to alleviate this problem.

Some skins take up a lot of system resources, such as "visualizer" and some system performance monitoring skins. You may want to unload these skins first.

# I accidentally set a skin to be "click through", now I can't access it.

Press and hold Ctrl and right-click it, then uncheck that option (Settings -> Click Through).