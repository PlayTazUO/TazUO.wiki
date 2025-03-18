[API.zip](https://github.com/user-attachments/files/19303817/API.zip) 👈 You can put this API.py into the same directory as your legion `.py` script, add `import API` to the top of your `.py` script and it will give you some intelli-sense help.

# API  

## Class Description
*Python scripting access point*

## Properties
- **Backpack** (*Item*)
  - *Get the players backpack*
- **Player** (*PlayerMobile*)

## Methods

### Attack(serial)
*Attack a mobile*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| serial | uint | No |  |
#### Does not return anything

***


### BandageSelf()
*Attempt to bandage yourself. Older clients this will not work, you will need to find a bandage, use it, and target yourself.*

#### Return Type: *bool*

***


### ClearLeftHand()
*If you have an item in your left hand, move it to your backpack*

#### Return Type: *Item*

***


### ClearRightHand()
*If you have an item in your right hand, move it to your backpack*

#### Return Type: *Item*

***


### ClickObject(serial)
*Single click an object*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| serial | uint | No |  |
#### Does not return anything

***


### Contents(serial)
*Get an item count for the contents of a container*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| serial | uint | No |  |
#### Return Type: *int*

***


### ContextMenu(serial, entry)
*Send a context menu(right click menu) response.*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| serial | uint | No |  |
| entry | ushort | No |  |
#### Does not return anything

***


### EquipItem(serial)
*Attempt to equip an item. Layer is automatically detected.*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| serial | uint | No |  |
#### Does not return anything

***


### MoveItem(serial, destination, amt, x, y)
*Move an item to another container*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| serial | uint | No |  |
| destination | uint | No |  |
| amt | int | Yes | Amount to move |
| x | int | Yes | X coordinate inside a container |
| y | int | Yes | Y coordinate inside a container |
#### Does not return anything

***


### MoveItemOffset(serial, amt, x, y, z)
*Move an item to the ground near you*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| serial | uint | No |  |
| amt | int | Yes | 0 to grab entire stack |
| x | int | Yes | Offset from your location |
| y | int | Yes | Offset from your location |
| z | int | Yes | Offset from your location |
#### Does not return anything

***


### UseSkill(skillName)
*Use a skill*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| skillName | string | No |  |
#### Does not return anything

***


### BuffExists(buffName)
*Check if a buff is active*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| buffName | string | No | The name/title of the buff |
#### Return Type: *bool*

***


### SysMsg(message, hue)
*Show a system message(Left side of screen)*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| message | string | No | Message |
| hue | ushort | Yes | Color of the message |
#### Does not return anything

***


### FindItem(serial)
*Try to get an item by its serial*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| serial | uint | No | The serial |
#### Return Type: *Item*

***


### FindType(graphic, container, range, hue, minamount)
*Attempt to find an item by type(graphic)*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| graphic | uint | No | Graphic/Type of item to find |
| container | uint | Yes | Container to search |
| range | ushort | Yes | Max range of item(if on ground) |
| hue | ushort | Yes | Hue of item |
| minamount | ushort | Yes | Only match if item stack is at lease this much |
#### Return Type: *Item*

***


### FindLayer(layer, serial)
*Attempt to find an item on a layer*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| layer | string | No | The layer to check, see https://github.com/bittiez/TazUO/blob/main/src/ClassicUO.Client/Game/Data/Layers.cs |
| serial | uint | Yes | Optional, if not set it will check yourself, otherwise it will check the mobile requested |
#### Return Type: *Item*

***


### UseObject(serial, skipQueue)
*Attempt to use(double click) an object.*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| serial | uint | No | The serial |
| skipQueue | bool | Yes | Defaults true, set to false to use a double click queue |
#### Does not return anything

***


### CreateCooldownBar(seconds, text, hue)
*Create a cooldown bar*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| seconds | double | No | Duration in seconds for the cooldown bar |
| text | string | No | Text on the cooldown bar |
| hue | ushort | No | Hue to color the cooldown bar |
#### Does not return anything

***


### IgnoreObject(serial)
*Adds an item or mobile to your ignore list.*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| serial | uint | No | The item/mobile serial |
#### Does not return anything

***


### ClearIgnoreList()
*Clears the ignore list*

#### Does not return anything

***


### Pathfind(x, y, z, distance)
*Attempt to pathfind to a location*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| x | int | No |  |
| y | int | No |  |
| z | int | No |  |
| distance | int | Yes | Distance away from goal to stop. |
#### Does not return anything

***


### Pathfind(entity, distance)
*Attempt to pathfind to a mobile or item*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| entity | uint | No | The mobile or item |
| distance | int | Yes | Distance to stop from goal |
#### Does not return anything

***


### Pathfinding()
*Check if you are already pathfinding.*

#### Return Type: *bool*

***


### AutoFollow(mobile)
*Automatically follow a mobile*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| mobile | uint | No | The mobile |
#### Does not return anything

***


### CancelPathfinding()
*Cancel pathfinding.*

#### Does not return anything

***


### CancelAutoFollow()
*Cancel auto follow mode*

#### Does not return anything

***


### Rename(serial, name)
*Attempt to rename something like a pet*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| serial | uint | No | Serial of the mobile to rename |
| name | string | No | The new name |
#### Does not return anything

***


### Dismount()
*Attempt to dismount if mounted*

#### Return Type: *uint*

***


### Mount(serial)
*Attempt to mount(double click)*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| serial | uint | No |  |
#### Does not return anything

***


### UseType(graphic, hue, container, skipQueue)
*Attempt to use the first item found by graphic(type)*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| graphic | uint | No | Graphic/Type |
| hue | ushort | Yes | Hue of item |
| container | uint | Yes | Parent container |
| skipQueue | bool | Yes | Defaults to true, set to false to queue the double click |
#### Does not return anything

***


### WaitForTarget(targetType, timeout)
*Wait for a target cursor*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| targetType | string | Yes | Neutral/Harmful/Beneficial |
| timeout | double | Yes | Duration in seconds to wait |
#### Return Type: *bool*

***


### Target(serial)
*Target an item or mobile*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| serial | uint | No | Serial of the item/mobile to target |
#### Does not return anything

***


### RequestTarget(timeout)
*Request the player to target something*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| timeout | double | Yes |  |
#### Return Type: *uint*

***


### TargetSelf()
*Target yourself*

#### Does not return anything

***


### TargetLandRel(xOffset, yOffset)
*Target a land tile*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| xOffset | int | No | X from your position |
| yOffset | int | No | Y from your position |
#### Does not return anything

***


### TargetTileRel(xOffset, yOffset, graphic)
*Target a tile relative to your location*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| xOffset | int | No | X Offset from your position |
| yOffset | int | No | Y Offset from your position |
| graphic | uint | Yes | Optional graphic, will only target if tile matches this |
#### Does not return anything

***


### CancelTarget()
*Cancel targeting*

#### Does not return anything

***


### Stop()
*Stops the current script*

#### Does not return anything

***


### SetSkillLock(skill, up_down_locked)
*Set a skills lock status*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| skill | string | No | The skill name, can be partia; |
| up_down_locked | string | No | up/down/locked |
#### Does not return anything

***


### Logout()
*Logout of the game*

#### Does not return anything

***


### Turn(direction)
*Turn your character a specific direction*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| direction | string | No | north, northeast, etc |
#### Does not return anything

***


### ItemsInContainer(container)
*Get all items in a container*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| container | uint | No |  |
#### Return Type: *Item[]*

***


### ItemNameAndProps(serial)
*Gets item name and properties*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| serial | uint | No |  |
#### Return Type: *string*

***


### HasGump(ID)
*Check if a player has a server gump*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| ID | uint | Yes | Skip to check if player has any gump from server. |
#### Return Type: *uint*

***


### ReplyGump(button, gump)
*Reply to a gump*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| button | int | No | Button ID |
| gump | uint | Yes | Gump ID, leave blank to reply to last gump |
#### Return Type: *bool*

***


### CloseGump(ID)
*Close the last gump open, or a specific gump*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| ID | uint | Yes |  |
#### Does not return anything

***


### ToggleFly()
*Toggle flying if you are a gargoyle*

#### Does not return anything

***


### ToggleAbility(ability)
*Toggle an ability*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| ability | string | No | primary/secondary/stun/disarm |
#### Does not return anything

***


### PrimaryAbilityActive()
*Check if your primary ability is active*

#### Return Type: *bool*

***


### SecondaryAbilityActive()
*Check if your secondary ability is active*

#### Return Type: *bool*

***


### InJournal(msg)
*Check if your journal contains a message*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| msg | string | No | The message to check for |
#### Return Type: *bool*

***


### ClearJournal()
*Clear your journal(This is specific for each script)*

#### Does not return anything

***


### CastSpell(spellName)
*Attempt to cast a spell by its name*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| spellName | string | No | This can be a partial match. Fireba will cast Fireball. |
#### Does not return anything

***


### Run(direction)
*Run in a direction*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| direction | string | No | north/northeast/south/west/etc |
#### Does not return anything

***


### Walk(direction)
*Walk in a direction*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| direction | string | No | north/northeast/south/west/etc |
#### Does not return anything

***


### Pause(seconds)
*Pause the script*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| seconds | double | No |  |
#### Does not return anything

***


### ToggleAutoLoot()
*Toggle autolooting on or off*

#### Does not return anything

***


### Virtue(virtue)
*Use a virtue*

**Parameters**  
| Name | Type | Optional | Description |
| --- | --- | --- | --- |
| virtue | string | No | honor/sacrifice/valor |
#### Does not return anything

***

