## Debug
Enable the debug messages to have tooltips for specific components of the script
  * C log allows for information related to the client.txt parser
  * Flask MS lets you see information about the Flasks timer

## Gamestate Calibration 
The color of the game may be somewhat different for your computer. 
Or maybe you have adjusted the resolution of the game, or sometimes the pixels change colors after a patch.
In these situations we would need to have some way to recalibrate those colors.

### Run the wizard
This will let you sample all of the calibrations quickly in sequence, just check the samples you want to adjust and then start. Follow the instructions from each tooltip.

### Show Gamestates
Check if everything is working by checking your gamestates. This will confirm what the script is able to detect. This also allows you to confirm if the inventory grid is working properly as well.

### Individual Samples section allows you to grab any individual pixel color for each game condition. 
  * If recalibrating on character gamestate, simply be on a character and then click OnChar Color
  * If recalibrating Chat gamestate, open Chat panel and then click OnChat Color
    * Make sure no other panels are open moving the chat.
  * If recalibrating Inventory gamestate, open Inventory panel and then click OnInventory Color
  * If recalibrating Stash gamestate, open Stash panel and then click OnStash Color
  * If recalibrating Vendor gamestate, open the Vendor sell panel and then click OnVendor Color
  * If recalibrating Divination gamestate, open the Divination Trade panel and then click OnDiv Color
  * If recalibrating Menu gamestate, open the Passives Tree or Atlas menu
  * Empty Inventory Calibration
    * This calibration requires an empty inventory to perform, make sure all slots are empty 
  * Detonate Mines Calibration - Place a mine and then click Detonate Color
    * If you are inside the Delve area you will need to use Detonate in Delve instead
    * Only one is necessary, they both use the same color

### Sample OHB
This will let you confirm if the script is able to detect the OHB. If you are not using a resolution with 1080 height then it will likely not work. If it detects your OHB it will resample the health color for use in the Azurite Mines.

## Additional Interface Options
* Show GUI on Startup? ~~ Returns the script to its old function of popping up with the GUI when the script starts
  * To quickly reload the script without needing to open the interface, press Alt+Escape and it will reload.
* Are you using Steam ~~ Choose between steam client or Standalone launcher
* Are you running 64 bit ~~ Choose between x86 or x64
* Turn off Auto-Update ~~ Do not notify when a new version is released
* Persistant Auto-Toggles ~~ Resume the state of Auto-Flask, Auto-Quit, or Auto-Quicksilver on Load
* Aspect ratio ~~ lets you choose between Standard and UltraWide
   * Classic is adjusted to 1440x1080 12:9 aka 4:3
   * Standard is adjusted to 1920x1080 16:9
   * Cinematic is adjusted to 2560x1080 21:9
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
