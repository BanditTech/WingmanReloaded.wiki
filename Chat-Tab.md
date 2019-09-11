## Chat Hotkeys
Enable the hotkeys by checking the box

## Hotkey Tabs
The Commands section contains hotkeys that trigger {Enter}HotkeyString{Enter}
  * This section is for slash commands or using the RecipientName variable without capturing a new one.

The Reply Whisper section contains hotkeys that trigger ^{Enter}HotkeyString{Enter}
  * This section is for replying to whispers you receive.
  * Each activation of these hotkeys will capture the name of the person who whispered you
    * Use RecipientName in the string to replace with the name of the person
    * Example would be: /invite RecipientName

For each section there are Modifier, Keys and The String
  * In modifier, either put a blank box or the name of a key from [Autohotkey KeyList](https://www.autohotkey.com/docs/KeyList.htm)
    * These modifiers will activate the hotkeys for that tab, or if both are blank they will be always active in game.
  * In Keys Assign the Hotkey for each specific String
    * if not sure, then reference [Autohotkey KeyList](https://www.autohotkey.com/docs/KeyList.htm)
  * In Reply Whisper or Commands dropdown box you can write any string you want sent to chat
    * Use the dropdown list to choose from some default strings

## Submit Settings
* The save button will save all settings to the INI file
  * If you are in game, the save button will also resample the colors of Life, ES, and Mana
    * It is important that you do not overwrite your color samples when you are not on character
    * If you want to mess with settings while not on character, exit the game completely.
      * Once you are in game, make sure to open GUI and press save if you need to resample.
* The Load button will reload the saved settings
* The wiki button links to this Wiki! 💃