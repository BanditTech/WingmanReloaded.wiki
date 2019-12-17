## Flask settings
This section of the script is all about your character type and the flask durations.

* Choose one of the three character types:
   * Pure life based
   * Hybrid life and Energy Shield
   * Energy Shield only CI

Once you have selected your character type input the duration of your flasks. 
  * If the duration is 4.8 seconds that translates to 4800 milliseconds
  * Enter the duration of your flasks in the edit boxes.

Now you select any special flasks, they are labeled on the left Quicks. and Mana. 
  * Select mana or quicksilver for any relevant flasks, they do not rely on a health percent.
  * You can adjust the sample location for all mana flask on the right side of the row. 
    * 0 is the location shown in the image, 100 is near the top edge of the globe.
      * ![Mana Location](https://i.imgur.com/mycghe3.png)

* The radio buttons in each flask column are the triggered %Life/ES amounts.
  * For any flask you wish to have activated on specific health amount, you will need to select either the ES trigger or the Life trigger in that flasks column. (20% to 90%)

Below that there are checkboxes in the flask columns and two edit boxes on the leftmost side.
* These are your primary attack key and secondary attack.
 * Check any of the boxes in each flask column to activate that flask when you are pressing the assigned key. 

## Auto-Quit Options
Select the life percent and method of exit below that.
  * Ensure that you configure which type of client you are using
  * Go to Configuration tab and select either Steam client and/or 64 Bit
    * steam x64 is default
  * Normal /exit simply types in /exit to chat
  * Portal uses a portal then clicks on it
  * DC causes your TCP connection to terminate momentarily

## Flask Profile Management
This section contains all the Flask Profiles and their assigned names.
* Use the Save # button to save your current flask settings into that slot
* Use the edit Box to rename your profiles to something more memorable
* Use the Load # button to load from that profile slot
  * If you attempt to load from a profile that does not exist, it will load a default life profile

## Character Name
Type in the exact name of your character for use in the chat hotkeys.
  * Use CharacterName in any of the chat hotkeys to replace with this value

## QS on attack
Activate either of these checkboxes to use the Quicksilver script when you attack.
  * These will respect the Quicksilver flask movement delay
  * To activate instantly, check the button directly in flask settings instead

## Utility Management
This section allows you to use any ability in the game.
  * Check the ON button for the corresponding Utility to enable it
     * If no other option is configured, it will begin to use the ability on cooldown
  * Assign the cooldown you want the ability to be on
    * Just like flask duration, these are in MS so 1 second is 1000 MS
  * Assign the key to fire the ability
    * To get help with keycodes: [Autohotkey KeyList](https://www.autohotkey.com/docs/KeyList.htm)
    * Keys which beyond a-Z are case sensitive, so look up your keys if it not working
       * such as XButton1 or Space
  * Assign the utility to be used on QS instead of on CD
    * This works great for utilities like Phase run
  * Next two columns are the Life and ES %
    * Select from 20-90% health and the utility will fire when reached

## Submit Settings
* The save button will save all settings to the INI file
  * If you are in game, the save button will also resample the colors of Life, ES, and Mana
    * It is important that you do not overwrite your color samples when you are not on character
    * If you want to mess with settings while not on character, exit the game completely.
      * Once you are in game, make sure to open GUI and press save if you need to resample.
* The Load button will reload the saved settings
* The wiki button links to this Wiki! 💃 
