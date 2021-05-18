Minecraft is a lot more fun to play when you're sitting at more than 1-8 FPS, which is common for older devices. This page will show you how you can improve your gameplay performance and experience.

## Method 1: Controlling memory

This option doesn't improve performance much, but it does help with stability. If you're using an older 1GB iDevice (so any iDevice running iOS 12 as the *newest* compatible), you'll run into issues where you're constrained by the system's memory limits. Not only hardware-based, as you only really have 400MB free, but also software-based, as the jetsam memory management framework is present in iOS 12. Without the following workaround, you'd see PojavLauncher crash when trying to load a world or join a server, or when launching. The issue is present on 2GB devices, although the crash usually occurs in the middle of a game. It can happen to anyone though, so don't think you're in the clear from jetsam at all (even if it doesn't affect PojavLauncher).

To work around this, you'll need to grab overb0ard from Doregon's Repo. This package can also help with other applications, but we're going to use it for PojavLauncher. overb0ard helps control the software-based side of things as best it can, but it can't allocate more memory than the system has so you may need to see what you can do to free up more RAM (such as disabling certain tweaks).

To run the command, find out how much memory your device has. A good place to find out is [Blake's iOS Device Specification Grid](https://blakespot.com/ios_device_specifications_grid.html). Once you find your device's total memory, convert it to megabytes (1GB = 1024MB) and remember this value.

Before running the command, make sure you open PojavLauncher and keep it running in the background (as long as it's on the login screen you're fine). The command syntax, in our case, is `jetsamctl -l <memory> PojavLauncher`, where `memory` is that value you grabbed earlier. This tells the jetsam framework that it's okay for PojavLauncher to use as much memory as it wants, although PojavLauncher will continue to keep way below that number. 


## Method 2: Messing around with Java arguments

See the [Custom Java arguments](Custom-Java-arguments) page for more information.

## Method 3: PojavOptimize

Originally made to help his OnePlus 6T, PojavLauncher Discord moderator Chuck_Norris_ has made PojavOptimize, a collection of Fabric mods to boost performance. With slight modifications, it is now hosted on Doregon's Cydia Repository. Same of the mods included are:

* Sodium, a new rendering engine.
* Starlight, a rework of the light engine.
* FerriteCore, to reduce memory usage.
* Smoothboot, to reduce the load times for lower-end devices.
* OKZoomer, for OptiFine zoom controls.
* NotEnoughCrashes, to report more details on crash logs and allow you to keep playing.

You can find it in the "Games" section of Doregon's Cydia Repository. It will be periodically updated with new mod and game versions. **Note that PojavFabric, an installer for Fabric, will also be included as a dependency.** This will overwrite the loader mentioned in PojavFabric's changelog. **Forge will also not work with PojavOptimize's /mods and /config folders, because Fabric.** To get around this, you can either uninstall PojavOptimize or rename each folder to /mods.bak and /config.bak.