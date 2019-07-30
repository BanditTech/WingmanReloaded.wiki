## Flask settings
This section of the script is all about your character type and the flask durations.

* Flask Profile Quickslots:
  * Load 1-3 are for quickly loading flask profiles you have saved to the first three slots
  * To save your flask settings you will need to go to the **Profiles Tab**

* Choose one of the three character types:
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
* If you need additional help, you can find the listing of all keys by pressing the ? button.
* To apply a modifier to your hotkey, use the symbols on the left of your matching key in the hints.
  * Place the symbol in front of the hotkey **WITHOUT ANY SPACE**.

## Submit Settings
* The save button is only enabled when the Path of Exile program has been detected as running.
* The check button will appear when the program has been launched without PoE being open.
  * Press the Check button to rescan for the PoE program and enable the save button.
* The wiki button links to this Wiki! 💃 