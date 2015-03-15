#Player interaction
At some point the plugin use special Items or blocks to realize a function. There are no custom items used. Only standard items with modified reaction to settlements.  

_Remember: So the most interaction only work in a area of a settlement !_

=== RealmStick ===
{{http://dev.bukkit.org/media/images/80/141/Grid_Blaze_Rod.png|Realmstick}}
The realmstick is a blazerod. When you <RightClick> anywhere, the chat show the HeroStronghold region.id , region.type , building.id, building.owner. in Addition the superregion.name and superegion.typ and the settlement.id.

When you sneaking while  <RightClick> , the region will be added as building to the settlement. Is the region always in the settlement, then nothing happens like the command `/settle ADD  [settleID] [regionID]`. You must be the owner or a OP to add the region as building.


=== Build with sign ===
When you place a sign with [BUILD] in the first line and a legal name of a [[Buildings|buildplantype]] in the second line, you can instruct the manager to build at this position the building.

{{http://dev.bukkit.org/media/images/70/606/RealmsSignBuild.png|Build Sign}}

**Operation 1 : **  on <right_click> and empty hand on the sign, the manager will start the build process.

**Operation 2 : ** on <right_click> and and a Book in your hand , the manager will make a check for the required blocks in warehouse.  If some blocks not available he send a list to your chat.

**_Hint : Be careful with the position, there is no overlapping check for regions and buildings  in the Beta version !_**

=== Signs with commands ===
There are are some commands that can be executed with sings. Mostly this are info commands for managing the settlement.

The keyword shown on the first line of the sign, embedded in <[>KEYWORD<]>.

{{http://dev.bukkit.org/media/images/70/607/RealmsSign.png|Sign for show the settlement info }}

====== Sign INFO ======
The sign hang in the Hall of the Settlement. When <RightClick> the settlement INFO written into the chat (only the first page)

====== Sign PRODUCTION ======
The sign hang in the Hall of the Settlement. When <RightClick> the production overview  written into the chat (only the first page)

====== Sign BUILDINGS ======
The sign hang in the Hall of the Settlement. When <RightClick> the buildinglist  written into the chat (only the first page)

====== Sign WAREHOUSE ======
The sign hang in the Hall of the Settlement. When <RightClick> the itemlist with stock value   written into the chat (the page will toggle due to multiple clicks)

====== Sign TRADER ======
The sign hang in the Hall of the Settlement. When <RightClick> the  trade orders  written into the chat (only the first page)

//**Hint : the sign can be placed from the owner of the settlement anywhere in the settlement. preferred in the HALL building.**//


====== Sign HUNTER ======
The sign hang anywhere in your hunter building. When <RightClick> one monster will be hunted. You get the resources.

Timeout of 1 hour ingame.


====== Sign TRAP ======
The sign hang anywhere in your tamer shed. When <RightClick> one nearby animal will be moved into the shed.

Timeout of 1 hour ingame.


====== Sign TRAINING ======
The sign hang anywhere in the training building. GUARDHOUSE; ARCHERY; BARRACK;  When <RightClick> the building will starrtup a training for the appropriate unit (MILITIA or ARCHER or LIGHT_INFANTRY). The porocess wait for the resources like weapon and armour and get one settler.


====== Sign MARKET ======
The sign hang in the HALL and show the list of items in the global marketlist.


====== Sign NOSELL ======
The sign hang in the HALL and show the list of items in the NOSELL list of the trader.


====== Sign REQUIRE ======
The sign hang in the HALL and show the list of items are required for production.

====== Sign BOOK ======
The sign hang in the anywhere and show the list of Books in the Realms Library.

====== Sign DONATE ======
The sign hang in the HALL and above the single chest. All items/blocks you give to the chest will set to the warehouse and give reputation points to your player for this settlement. The reputation point are different for normal and required items.
* normal items/blocks are only count at the first donation
* required items/blocks count anytime you donate but only once a day

