# NeosXS Full Setup Guide

## Installing

### NeosXSPlugin

**NOTE: The NeosXS Plugin for Neos is Experimental and is very unstable.** *Use at your own risk; You have been Warned*

1) Download `NeosXSPlugin.dll` from the [Releases Page](https://github.com/200Tigersbloxed/NeosXS/releases).
2) Relocate the Plugin to `[Neos Directory]\Libraries`
3) Add `-LoadAssembly "Libraries\NeosXSPlugin.dll"` to your Launch options. Alternatively, you can use the Official Neos Launcher or [BetterNeosLauncher](https://github.com/200Tigersbloxed/BetterNeosLauncher) to load the plugins.

### NeosXS_Headless

Note: The Neos Headless App's StatusLabel is slow to update (10s) Spamming buttons will not make the process go faster.

1) Download `NeosXS_Headless.exe` from the [Releases Page](https://github.com/200Tigersbloxed/NeosXS/releases).
2) Move the exe file anywhere (A directory is not required, you can drop it on your desktop if you want to)
3) Run NeosXS_Headless.exe

Note: If you get a smart screen filter, it only says this because the application is unsigned (So no, it is not a virus)

4) Configure settings to your liking (only change them if you 1. need to 2. know what you're doing)
5) Start the Websocket

## Setting up in-game

### Getting the Public Folder

Copy the text below

`neosrec:///U-200Tigersbloxed/R-a0b4c47e-5048-4cfc-a0be-f520c5d55b59`

and paste it into Neos. You should now see a folder called `200Tigersbloxed's Public` appear in front of you. Save that folder somewhere into your inventory, then navigate into it.

### Getting the NeosXSAPI

Once you're inside the folder, open the sub-folder called `NeosXSAPI` and spawn in the only object into the world (should be a text object).

### Attaching the NeosXSAPI to your Avatar

***

#### If you're using the NeosXSPlugin

In the Root of the NeosXSAPI (the object you just spawned in) (not the text, but it's child) click on Attach Component, then attach `NeosXS > NeosXSAPI`. From there, you can then enable the Websocket and change any other settings that need to be changed.

***

Select your avatar with the DevToolTip and go to the Root of your avatar. 

Open the text (the NeosXSAPI) with your DevToolTip and open the child, and you should see 1 child. Move that child into your Avatar root (or anywhere in your avatar), then look through it's children, and you should see a child named `Config`. Select that slot, and input your username in the `TargetUser` value (caps shouldn't matter).

Be sure to save your avatar again and set it as favorite if you want to.