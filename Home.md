# Welcome to the WingmanReloaded wiki!
 I will try to gather information on how to setup and run this script

Here are some links for the [Project Page](https://github.com/BanditTech/WingmanReloaded) and the [Latest Release](https://github.com/BanditTech/WingmanReloaded/releases/latest)

## Flask settings
This section of the script is all about your character type and the flask durations.
 * Choose one of the three types:
   * Pure life based
   * Hybrid life and Energy Shield
   * Energy Shield only CI

Once you have selected your character type input the duration of your flasks. 
  * If the duration is 4.8 seconds that translates to 4800 milliseconds
  * Enter the duration of your flasks in the edit boxes.

Now you select any special flasks. 
  * Select mana or quicksilver for any relevant flasks, they do not rely on a health percent.
  * There is no current config for mana flasks. They fire at one position only.

* The radio buttons in each flask column are the triggered %Life/ES amounts.
  * For any flask you wish to have activated on specific health amount, you will need to select either the ES trigger or the Life trigger in that flasks column. (20% to 90%)

Below that there are checkboxes in the flask columns and two edit boxes on the leftmost side.
* These are your primary attack key and secondary attack.
 * Check any of the boxes in each flask column to activate that flask when you are pressing the assigned key. 
   * (Currently have to hold the key for a half second or more)

## Auto-Quit Options
This section is rather simple, select the life percent and method of exit below that.

## QOL Settings
This contains the location of your portal and wisdom scrolls. 
* The option to restock at the stash or not.
* The editboxes are the X and Y location of each scroll.
* To find this location simply use the Coord tool at the very center of each scroll.

Current gem is the starting position of the swap. 

Alternate gem is where it is placed.
* Use the Coord tool to find the X and Y values.

**THESE VALUES DO NOT SCALE**. you must input the new location if you change resolutions.

## Keybinds
This section contains all the functions of the script.
* To assign the keybinding as active, type the key into the editboxes.
* The hotkey modifiers go in front of the key with no spaces.
* If a key is not working, make sure you check the capitalization.

### Function KEYS
* Open this GUI ~~ Opens the main settings window.
* Auto-Flask ~~ Enables the Flask timer
* Auto-Quit ~~ Enables the Quit checks
* Logout ~~ Log out instantly
* Auto-QSilver ~~ Enables the Quicksilver timer
* Coord/Pixel ~~ Get coordinates and pixel color information. Also becomes the debug tool
* Quick-Portal ~~ Opens a portal using the Portal scroll location in the GUI
* Gem-Swap ~~ Swaps the two Gem locations from the GUI
* Pop Flasks ~~ Hits all flasks, depending on settings will respect cooldowns or not.
* ID/Vend/Stash ~~ Use if Inventory open, or if at a Vendor sell window, or at the stash.
    * This can Identify all your items, stash the good stuff and sell the junk.

### Ingame KEYS
* Close UI ~~ Ingame key to close all interface.
* Inventory ~~ Ingame key to open inventory page.
* W-Swap ~~ Ingame key for weapon swap
* Item Pickup ~~ Ingame key for Item Pickup **THIS KEY ACTIVATES LOOT VACUUM IF ENABLED**



# Calibration 
The color of the game may be somewhat different for your computer. 

In these situations we would need to have some way to recalibrate those colors.

This section allows you to grab any individual pixel color for each game condition. 
* If recalibrating Vendor gamestate, open the vendor sell window and then click OnVendor.
* If recalibrating Stash gamestate, open stash and then click OnStash
* Etc...


# Stash Management
This section allows you to choose where the items are sent to in your stash tabs.
* These options are used by the ID/Vend/Stash tool when at the stash window
* you can disable any of the stash types to not send them into stash.
* you can disable the entire stash routine in **Other Functions**

# Other Functions
This is an assortment of the additional logic added to the script.
* Detonate Mines ~~ enable to always detonate mines you place. will sleep for half a second on detonation.
* All-Flasks respects CD ~~ This allows you to spam the button without killing all your flask charges.
  * Disable this to return to previous behavior of pressing everything immediately.
* Loot Vacuum ~~ Press the Item Pickup key to click items under cursor
* Sell at Vendor ~~ Enable vendoring items.
* Leave Map UnId ~~ For those who prefer a spicy map selection
* UltraWide Scaling ~~ Scaling for 21:9 (3840 x 1080)
* Ctrl 1-10 stash tabs ~~ Enable or Disable keys to move to any stash tab 1-10
* Adjust latency ~~ Use value 1 for low latency, 2 for medium to high latency, and 3 for high as fuck latency.