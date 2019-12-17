# Help!
We all have problems getting things to work sometimes, and this script can be no different. Getting the full potential out of the script only takes a short time and is well worth it. I will be providing links to different sections of the Wiki so you can read more information about any of the steps in this guide. Now lets go through some of the common problems people submit bug reports for.

## First Step of Every Fresh Install
Calibration is the most important single thing you can do when first configuring the script. The [Calibration](https://github.com/BanditTech/WingmanReloaded/wiki/Configuration-Tab#calibration) section of the Configuration tab is where you can capture all the colors the script uses to compare from. This is by far the most common issue reported, and it is the easiest to solve.

Once you have done your calibration, you will also want to make sure you Client.txt file is properly located. If you are using any language other than English, you must open your file with Notepad and save with UFT-8-BOM encoding. Then I would suggest going through the settings in [Flasks and Utility](https://github.com/BanditTech/WingmanReloaded/wiki/Flasks-and-Utility) to configure how it will use your flasks. Next you should [Assign stash tabs to loot type](https://github.com/BanditTech/WingmanReloaded/wiki/Inventory-Tab) so it will sort out your inventory at the stash. Optional functions to configure are: [Chat Hotkeys](https://github.com/BanditTech/WingmanReloaded/wiki/Chat-Tab), [Set up Loot Vacuum](https://github.com/BanditTech/WingmanReloaded/wiki/Loot-Vacuum), [Add Custom Loot Filters](https://github.com/BanditTech/WingmanReloaded/wiki/Custom-Loot-Filter), [Configure Controller Support](https://github.com/BanditTech/WingmanReloaded/wiki/Controller-Tab)

## Nothing seems to work even after calibration
This is likely being caused by an old installation of AutoHotkey, go ahead and update to the newest version to resolve these type of issue. You can find the version of autohotkey by pressing the Windows button, type "Autohotkey" then press enter. When the help page opens, go to Quick Reference on the top left and it will display the version number you have installed. As of writing this, the current AHK version is 1.1.30.03

## Mana seems to not fire
Mana is sampled very near to being empty, you can adjust this sampled position in the Mana row of the flask setup.
Click the up or down arrows adjust the triggered amount. 0 is around 15% mana and 100 is around 90% mana.

## Loot does not transfer into stash
This can be caused by incorrect calibration, or you have turned off stash tabs somehow.
  * [Calibration](https://github.com/BanditTech/WingmanReloaded/wiki/Configuration-Tab#calibration)
  * [ID/Vend/Stash Options](https://github.com/BanditTech/WingmanReloaded/wiki/Inventory-Tab#idvendstash-options)

Make sure you have also enabled the category for the Type of item you want to stash, and assign a tab

## Auto-quit kicks me out of game when I go into darkness while delving
Make sure you have OHB for delve turned on, if you do not, darkness will cause you to register as 0% health.
OHB for delve has only been tested and working for resolutions with 1080 height.
I will try making a guide on how to sample that soon.

## The script doesn't register me being in the zone when it loads.
Your Client.txt file is probably too large, or not encoded properly for foreign languages.
If you check Debug messages and C log and see that your current location on loading is "Log too large", or you can look for issues in the log.txt file.

    This means you need to clear the file to fix it, it cannot be over 128mb

If the location says "1k Line Break" you may need to encode your Client.txt file with UTF-8-BOM

    Open the file with notepad, then save as, then select encoding and choose UTF-8 with BOM, save the file and overwrite

