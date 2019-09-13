## Custom Loot Filter
To access the loot filter, go to the Inventory Tab and click Custom Loot Filter
  * The GUI to scroll around and edit the loot filter will appear
    * Add new Group will scan for an empty group slot to create
    * The dropdownlist provides a way to choose which stash tab is assigned by default
    * Load Loot Filter will reset any changes back to the saved file
    * Save Loot Filter will write all changes to file
    * Import Loot Filter will import JSON strings from the Clipboard
  * In each group there are Affix, Prop or Stats
    * add to each of these subgroups by pressing the corresponding buttons on the left
    * remove each item by pressing the X buttons on the right
  * At the bottom of each group there are:
    * Dropdownlist to choose which tab the filtergroup sends to
    * Export button to make a copy or share the JSON string
    * Rem: button is to remove that group from the filter
      * there are no confirmations to delete
  * To have the script reload the changes just exit the Custom Loot Filter window

## Example Filter Strings
You can import any of these filter strings to test out how it works and get ideas on how to use it.
  * Copy the string inside the box and then go to the Custom Loot Filter menu and hit Import Loot Filter.

Here is an example of filtering for spellpower items:
```
{"Affix":{"Affix1":"IncreasedSpellDamage","Affix1Eval":">","Affix1Min":"50"},"Prop":{},"Stats":{"Stats1":"ItemClass","Stats1Eval":"~","Stats1Min":"dagger | shield | wand | mace"}}
```

Here is an example of filtering for High dps 1h non-unique weapon:
```
{"Affix":{},"Prop":{"Prop1":"RarityUnique","Prop1Eval":"!=","Prop1Min":"1"},"Stats":{"Stats1":"ItemClass","Stats1Eval":"~","Stats1Min":"one hand","Stats2":"Q20Dps","Stats2Eval":">","Stats2Min":"300"}}
```