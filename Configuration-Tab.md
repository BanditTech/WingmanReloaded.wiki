## Debug
Enable the debug functions to perform functions with the Coord/Pixel tool
  * When Debug is checked Coord/Pixel changes to Coord/Debug and is the "Debug tool"
  * You will notice two new checkboxes
    * Parse Item provides a series of messageboxes with information from the clipboard parser
    * Pixel Grid provides a messagebox with information regarding the pixel grid locations and colors

## Calibration 
The color of the game may be somewhat different for your computer. 
Or maybe you have adjusted the resolution of the game.
In these situations we would need to have some way to recalibrate those colors.

This section allows you to grab any individual pixel color for each game condition. 
  * If recalibrating Hideout gamestate, enter your hideout and then 
    * Make sure your Hideout menu is displayed then click OnHideout Color
    * Make sure your Hideout menu is Minimized then click OnHideoutMin Color
  * If recalibrating on character gamestate, simply be on a character and then click OnChar Color
  * If recalibrating Chat gamestate, open Chat panel and then click OnChat Color
    * Make sure no other panels are open moving the chat.
  * If recalibrating Inventory gamestate, open Inventory panel and then click OnInventory Color
  * If recalibrating Stash gamestate, open Stash panel and then click OnStash Color
  * If recalibrating Vendor gamestate, open the Vendor sell panel and then click OnVendor Color
  * If recalibrating Divination gamestate, open the Divination Trade panel and then click OnDiv Color

### Inventory Calibration
These calibrations require a single item to perform. When calibrating Identified or Empty colors you need a single slot (1x1) item which has a blue background. Items that work well for this are currency items since you can gain them as soon as reaching town. When calibrating Unidentified or Mouseover colors you need a single slot item which has a red background such as un-usable gems or unidentified rings or amulets. These can be attained fairly quickly, but may require you to go into standard for calibration if you cannot wait.

  * If recalibrating Identified / Empty Inventory Slot colors
    * Place all items in stash, then put one currency or 1x1 identified item in the top left corner
    * Once the inventory panel is open with a single identified item in the top left, click Id / Empty
  * If recalibrating UnId / Mouseover Inventory Slot colors
    * Place all items in stash, then place a single red background 1x1 item in top left 
    * Any Unidentified or Unusable item will have a red background
    * Once the inventory panel is open with a single Red Background item in the top left, click UnId / Mouseover

These calibrations move the item from slot 1 to 60. Input is blocked to prevent closing panels or moving the mouse.

### Detonate Mines Calibration
  * If recalibrating Detonate Mine gamestate, Place a mine and then click Detonate Color
    * If you are inside the Delve area you will need to use Detonate in Delve instead
    * Only one is necessary, they both use the same color

## Additional Interface Options
* Show GUI on Startup? ~~ Returns the script to its old function of popping up with the GUI when the script starts
  * To quickly reload the script without needing to open the interface, press Alt+Escape and it will reload.
* Are you using Steam ~~ Choose between steam client or Standalone launcher
* Are you running 64 bit ~~ Choose between x86 or x64
* Turn off Auto-Update ~~ Do not notify when a new version is released
* Persistant Auto-Toggles ~~ Resume the state of Auto-Flask, Auto-Quit, or Auto-Quicksilver on Load
* Aspect ratio ~~ lets you choose between Standard and UltraWide
   * Standard is adjusted to 1920x1080 16:9
   * UltraWide is adjusted to 3840x1080 32:9
   * The script also attempts to adjust for height for standard 16:10 or UltraWide 16:5
     * if you find that your resolution is not working, try using one of the above.
* Adjust Latency ~~ This allows people with high latency to use the script. 
  * 1 is default, 2 is 1/2 speed, 3 is 1/3 speed.

## QOL Settings
This contains the location of your portal and wisdom scrolls. 
* The option to restock at the stash or not.
* The editboxes are the X and Y location of each scroll.
* To find this location simply use the Coord tool at the very center of each scroll.

Current gem is the starting position of the swap. 

Alternate gem is where it is placed.
* Use the Coord tool to find the X and Y values.

**THESE VALUES DO NOT SCALE**. you must input the new location if you change resolutions.

Other function checkboxes:
* Detonate Mines ~~ enable to always detonate mines you place. will sleep for half a second on detonation.
* Ctrl 1-10 stash tabs ~~ Enable or Disable keys to move to any stash tab 1-10

## Hotkey Management
This section contains all the functions of the script.
* To assign the keybinding as active, type the key into the editboxes.
* The hotkey modifiers go in front of the key with no spaces.
* If a key is not working, make sure you check the capitalization.

### Keybinds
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
* Item Pickup ~~ Ingame key for Item Pickup

Other Settings:
* Loot Vacuum? ~~ Enables clicking loot under the cursor, uses the Item Pickup key as its hotkey.
* Pop Flasks Respect CD? ~~ When Disabled the script presses every flask, when Enabled only flasks not on Cooldown will trigger.
  * This setting modifies the Pop Flasks hotkey in the Keybinds section.

### Hotkey Modifiers
* this contains hints for setting up your hotkeys
* If you need additional help, you can find the [Autohotkey KeyList](https://www.autohotkey.com/docs/KeyList.htm) by pressing the ? button.
* To apply a modifier to your hotkey, use the symbols on the left of your matching key in the hints.
  * Place the symbol in front of the hotkey **WITHOUT ANY SPACE**.

## Submit Settings
* The save button will save all settings to the INI file
  * If you are in game, the save button will also resample the colors of Life, ES, and Mana
    * It is important that you do not overwrite your color samples when you are not on character
    * If you want to mess with settings while not on character, exit the game completely.
      * Once you are in game, make sure to open GUI and press save if you need to resample.
* The Load button will reload the saved settings
* The wiki button links to this Wiki! 💃 
