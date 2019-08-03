# Verify you have an alternate aspect ratio
Use [Aspect Ratio Calculator](https://andrew.hedges.name/experiments/aspect_ratio/) to determine if your ratio is different than what is currently supported.

* Currently Supported Resolutions:
  * Standard: 1920x1080 16:9
    * This will scale to most resolutions.
    * Also supports 16:10
  * UltraWide: 3820x1080 32:9
    * This aspect ratio is experimental
    * In theory should support 32:10


# Gathering Information for a new Resolution
These are the locations of each pixel check that this script performs encircled by a red outline. For the line marking on the Life and ES it is to signify the begining and end of the line of coordinates. There are a total of 8 positions with 7 spaces between them.

The stash size is the measurement of how many pixels are the height of each tab. Stash tab list needs to be positioned exactly one length of StashTabSize from the middle of the first tab slot, the line shows this with the pixel location to be captured encircled.

The item grid locations need to be measured independently as they do not have identical spacing between them. There are the 5 Y locations measured in the first Column. Then 12 X positions which are measured in the fifth Row.

The rest of the locations are simply the point encircled.

![Pixel Locations](https://i.imgur.com/6ctrTjW.png)

To get the locations you can use a number of different methods, the simplest is Window Spy alongside a screenshot of your game opened in paint. Paste your screenshot of the game for the state your adjusting, then make sure you do not have the entire thing selected. (Click the dashed box above Select to return to normal after pasting)

You should be able to see the location on the bottom left corner of which pixel you are moused over.
Use window spy to match the exact color from the sample image, with the location in your screenshot.
If my screenshot does not match your colors exactly, then you will need to just ballpark the values as close as you think its location is. everything except for the item grid has a way to recalibrate those hex values so its not as critical.

# Applying the datapoints

When altering the values, Replace CommonResolutionName with the name that will appear on the GUI menu, then mass replace ReplaceWithWidth with your width and mass replace ReplaceWithHeight with your height.

Now come the harder adjustments for each position. I have gone ahead and changed all the values to reflect which part of the code you will replace in each piece. XPosition will be where you would put the measured X value, and YPosition will be where you put the measured Y values. 

For Life and ES makes sure to pay attention, the values are 20-90% which is bottom to top. Alternately, the Values for the item grid go from top to bottom and left to right. So be aware of which values you are gathering.

> 		Else If (ResolutionScale="CommonResolutionName") {
> 		; Item Inventory Grid
> 		; X positions go left to right, Y positions go top to bottom
> 		Global InventoryGridX := [ Round(A_ScreenWidth / (ReplaceWithWidth / XPosition)), Round(A_ScreenWidth / (ReplaceWithWidth / XPosition)), Round(A_ScreenWidth / (ReplaceWithWidth / XPosition)), Round(A_ScreenWidth / (ReplaceWithWidth / XPosition)), Round(A_ScreenWidth / (ReplaceWithWidth / XPosition)), Round(A_ScreenWidth / (ReplaceWithWidth / XPosition)), Round(A_ScreenWidth / (ReplaceWithWidth / XPosition)), Round(A_ScreenWidth / (ReplaceWithWidth / XPosition)), Round(A_ScreenWidth / (ReplaceWithWidth / XPosition)), Round(A_ScreenWidth / (ReplaceWithWidth / XPosition)), Round(A_ScreenWidth / (ReplaceWithWidth / XPosition)), Round(A_ScreenWidth / (ReplaceWithWidth / XPosition)) ]
> 		Global InventoryGridY := [ Round(A_ScreenHeight / (ReplaceWithHeight / YPosition)), Round(A_ScreenHeight / (ReplaceWithHeight / YPosition)), Round(A_ScreenHeight / (ReplaceWithHeight / YPosition)), Round(A_ScreenHeight / (ReplaceWithHeight / YPosition)), Round(A_ScreenHeight / (ReplaceWithHeight / YPosition)) ]  
>
> 		;Detonate Mines
> 		Global DetonateDelveX:=X + Round(A_ScreenWidth / (ReplaceWithWidth / XPosition))
> 		Global DetonateX:=X + Round(A_ScreenWidth / (ReplaceWithWidth / XPosition))
> 		Global DetonateY:=Y + Round(A_ScreenHeight / (ReplaceWithHeight / YPosition))
>
> 		;Scrolls in currency tab
> 		Global WisdomStockX:=X + Round(A_ScreenWidth / (ReplaceWithWidth / XPosition))
> 		Global PortalStockX:=X + Round(A_ScreenWidth / (ReplaceWithWidth / XPosition))
> 		Global WPStockY:=Y + Round(A_ScreenHeight / (ReplaceWithHeight / YPosition))
>
> 		;Status Check OnHideout
> 		global vX_OnHideout:=X + Round(	A_ScreenWidth / (ReplaceWithWidth / XPosition))
> 		global vY_OnHideout:=Y + Round(A_ScreenHeight / (ReplaceWithHeight / YPosition))
>
> 		;Status Check OnChar
> 		global vX_OnChar:=X + Round(A_ScreenWidth / (ReplaceWithWidth / XPosition))
> 		global vY_OnChar:=Y + Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
>
> 		;Status Check OnChat
> 		global vX_OnChat:=X + Round(A_ScreenWidth / (ReplaceWithWidth / XPosition))
> 		global vY_OnChat:=Y + Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
>
> 		;Status Check OnInventory
> 		global vX_OnInventory:=X + Round(A_ScreenWidth / (ReplaceWithWidth / XPosition))
> 		global vY_OnInventory:=Y + Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
>
> 		;Status Check OnStash
> 		global vX_OnStash:=X + Round(A_ScreenWidth / (ReplaceWithWidth / XPosition))
> 		global vY_OnStash:=Y + Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
>
> 		;Status Check OnVendor
> 		global vX_OnVendor:=X + Round(A_ScreenWidth / (ReplaceWithWidth / XPosition))
> 		global vY_OnVendor:=Y + Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
>
> 		;Life %'s
> 		global vX_Life:=X + Round(A_ScreenWidth / (ReplaceWithWidth / XPosition))
> 		global vY_Life20:=Y + Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
> 		global vY_Life30:=Y + Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
> 		global vY_Life40:=Y + Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
> 		global vY_Life50:=Y + Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
> 		global vY_Life60:=Y + Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
> 		global vY_Life70:=Y + Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
> 		global vY_Life80:=Y + Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
> 		global vY_Life90:=Y + Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
>
> 		;ES %'s
> 		global vX_ES:=X + Round(A_ScreenWidth / (ReplaceWithWidth / XPosition))
> 		global vY_ES20:=Y + Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
> 		global vY_ES30:=Y + Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
> 		global vY_ES40:=Y + Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
> 		global vY_ES50:=Y + Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
> 		global vY_ES60:=Y + Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
> 		global vY_ES70:=Y + Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
> 		global vY_ES80:=Y + Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
> 		global vY_ES90:=Y + Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
>
> 		;Mana
> 		global vX_Mana:=X + Round(A_ScreenWidth / (ReplaceWithWidth / XPosition))
> 		global vY_Mana10:=Y + Round(A_ScreenHeight / (ReplaceWithHeight / YPosition))
>
> 		;GUI overlay
> 		global varX:=X + Round(A_ScreenWidth / (ReplaceWithWidth / XPosition))
> 		global varY:=Y + Round(A_ScreenHeight / (ReplaceWithHeight / YPosition))
>
> 		;Stash tabs menu button
> 		global vX_StashTabMenu := X + Round(A_ScreenWidth / (ReplaceWithWidth / XPosition))
> 		global vY_StashTabMenu := Y + Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
>
> 		;Stash tabs menu list
> 		global vX_StashTabList := X + Round(A_ScreenWidth / (ReplaceWithWidth / XPosition))
> 		global vY_StashTabList := Y + Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
>
> 		;calculate the height of each tab
> 		global vY_StashTabSize := Round(A_ScreenHeight / ( ReplaceWithHeight / YPosition))
> 		} 

# Submiting New Aspect Ratio

To submit the information to me, either:
  * Fork the project and verify that it is working. Then submit a pull request (for those more familiar with git this is best)
  * [Submit a Request Ticket](https://github.com/BanditTech/WingmanReloaded/issues/new?assignees=BanditTech&labels=enhancement&template=feature_request.md&title=%5BREQUEST%5D) in the [Issues](https://github.com/BanditTech/WingmanReloaded/issues) page with the modified values and I will include them into the script if they are valid.
    * Please also provide me with the full set of images you used to assemble your data points in order to verify.