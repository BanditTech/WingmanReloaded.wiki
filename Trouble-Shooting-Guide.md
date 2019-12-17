# Help!
We all have problems getting things to work sometimes, and this script can be no different. Getting the full potential out of the script only takes a short time and is well worth it. I will be providing links to different sections of the Wiki so you can read more information about any of the steps in this guide. Now lets go through some of the common problems people submit bug reports for.

## First Step of Every Fresh Install
Calibration is the most important single thing you can do when first configuring the script. The [Calibration](https://github.com/BanditTech/WingmanReloaded/wiki/Configuration-Tab#calibration) section of the Configuration tab is where you can capture all the colors the script uses to compare from. This is by far the most common issue reported, and it is the easiest to solve.

Once you have done your calibration, you will also want to make sure you Client.txt file is properly located. If you are using any language other than English, you must open your file with Notepad and save with UFT-8-BOM encoding. Then I would suggest going through the settings in [Flasks and Utility](https://github.com/BanditTech/WingmanReloaded/wiki/Flasks-and-Utility) to configure how it will use your flasks. Next you should [Assign stash tabs to loot type](https://github.com/BanditTech/WingmanReloaded/wiki/Inventory-Tab) so it will sort out your inventory at the stash. Optional functions to configure are: [Chat Hotkeys](https://github.com/BanditTech/WingmanReloaded/wiki/Chat-Tab), [Set up Loot Vacuum](https://github.com/BanditTech/WingmanReloaded/wiki/Loot-Vacuum), [Add Custom Loot Filters](https://github.com/BanditTech/WingmanReloaded/wiki/Custom-Loot-Filter), [Configure Controller Support](https://github.com/BanditTech/WingmanReloaded/wiki/Controller-Tab)

## Nothing seems to work even after calibration
This is likely being caused by an old installation of AutoHotkey, go ahead and update to the newest version to resolve these type of issue. You can find the version of autohotkey by pressing the Windows button, type "Autohotkey" then press enter. When the help page opens, go to Quick Reference on the top left and it will display the version number you have installed. As of writing this, the current AHK version is 1.1.30.03

## Mana seems to not fire
The way the script is designed, there is only [one mana location](https://github.com/BanditTech/WingmanReloaded/wiki/Flasks-and-Utility#flask-settings) being checked for. You can see an image illustrating this point on the Flasks and Utility wiki page. Mana only fires once it reaches that point.

## Loot does not transfer into stash
This is cause by incorrect calibration, or you have turned off stash tabs somehow.
  * [Calibration](https://github.com/BanditTech/WingmanReloaded/wiki/Configuration-Tab#calibration)
  * [ID/Vend/Stash Options](https://github.com/BanditTech/WingmanReloaded/wiki/Inventory-Tab#idvendstash-options)

## Auto-quit kicks me out of game when I go into darkness while delving
This is a limitation in how the script samples the health globe. Unfortunately, there is no way to get around this limitation and all Life or Hybrid characters are advised to turn off Auto-Quit when delving the mines.



