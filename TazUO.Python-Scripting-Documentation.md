[API.zip](https://github.com/user-attachments/files/19279448/API.zip) 👈 You can put this API.py into the same directory as your legion `.py` script, add `import API` to the top of your `.py` script and it will give you some intelli-sense help.

# API  
This was automatically generated on version `v3.28.0.0`.  

## Class Description
This class represents the **API** type.  

## Properties
- **Backpack** (*Item*)
- **Player** (*PlayerMobile*)

## Enums
_No enums found._

## Methods

### Attack(serial)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| serial | UInt32 | No |
#### Does not return anything

***


### BandageSelf()
#### Return Type: *Boolean*

***


### ClearLeftHand()
#### Return Type: *Item*

***


### ClearRightHand()
#### Return Type: *Item*

***


### ClickObject(serial)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| serial | UInt32 | No |
#### Does not return anything

***


### Contents(serial)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| serial | UInt32 | No |
#### Return Type: *Int32*

***


### ContextMenu(serial, entry)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| serial | UInt32 | No |
| entry | UInt16 | No |
#### Does not return anything

***


### EquipItem(serial)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| serial | UInt32 | No |
#### Does not return anything

***


### MoveItem(serial, destination, *amt*, *x*, *y*)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| serial | UInt32 | No |
| destination | UInt32 | No |
| *amt* | *Int32* | YES |
| *x* | *Int32* | YES |
| *y* | *Int32* | YES |
#### Does not return anything

***


### UseSkill(skillName)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| skillName | String | No |
#### Does not return anything

***


### BuffExists(buffName)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| buffName | String | No |
#### Return Type: *Boolean*

***


### SysMsg(message, *hue*)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| message | String | No |
| *hue* | *UInt16* | YES |
#### Does not return anything

***


### FindItem(serial)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| serial | UInt32 | No |
#### Return Type: *Item*

***


### FindType(graphic, *container*, *range*, *hue*, *minamount*)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| graphic | UInt32 | No |
| *container* | *UInt32* | YES |
| *range* | *UInt16* | YES |
| *hue* | *UInt16* | YES |
| *minamount* | *UInt16* | YES |
#### Return Type: *Item*

***


### FindLayer(layer, *serial*)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| layer | String | No |
| *serial* | *UInt32* | YES |
#### Return Type: *Item*

***


### UseObject(serial, *skipQueue*)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| serial | UInt32 | No |
| *skipQueue* | *Boolean* | YES |
#### Does not return anything

***


### CreateCooldownBar(seconds, text, hue)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| seconds | Double | No |
| text | String | No |
| hue | UInt16 | No |
#### Does not return anything

***


### IgnoreObject(serial)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| serial | UInt32 | No |
#### Does not return anything

***


### ClearIgnoreList()
#### Does not return anything

***


### Pathfind(x, y, z, *distance*)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| x | Int32 | No |
| y | Int32 | No |
| z | Int32 | No |
| *distance* | *Int32* | YES |
#### Does not return anything

***


### Pathfind(entity, *distance*)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| entity | UInt32 | No |
| *distance* | *Int32* | YES |
#### Does not return anything

***


### Pathfinding()
#### Return Type: *Boolean*

***


### AutoFollow(mobile)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| mobile | UInt32 | No |
#### Does not return anything

***


### CancelPathfinding()
#### Does not return anything

***


### CancelAutoFollow()
#### Does not return anything

***


### Rename(serial, name)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| serial | UInt32 | No |
| name | String | No |
#### Does not return anything

***


### Dismount()
#### Return Type: *UInt32*

***


### Mount(serial)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| serial | UInt32 | No |
#### Does not return anything

***


### UseType(graphic, *hue*, *container*, *skipQueue*)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| graphic | UInt32 | No |
| *hue* | *UInt16* | YES |
| *container* | *UInt32* | YES |
| *skipQueue* | *Boolean* | YES |
#### Does not return anything

***


### WaitForTarget(*targetType*, *timeout*)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| *targetType* | *String* | YES |
| *timeout* | *Double* | YES |
#### Return Type: *Boolean*

***


### Target(serial)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| serial | UInt32 | No |
#### Does not return anything

***


### RequestTarget(*timeout*)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| *timeout* | *Double* | YES |
#### Return Type: *UInt32*

***


### TargetSelf()
#### Does not return anything

***


### TargetLandRel(xOffset, yOffset)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| xOffset | Int32 | No |
| yOffset | Int32 | No |
#### Does not return anything

***


### Stop()
#### Does not return anything

***


### SetSkillLock(skill, up_down_locked)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| skill | String | No |
| up_down_locked | String | No |
#### Does not return anything

***


### Logout()
#### Does not return anything

***


### Turn(direction)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| direction | String | No |
#### Does not return anything

***


### ItemsInContainer(container)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| container | UInt32 | No |
#### Return Type: *Item[]*

***


### ItemNameAndProps(serial)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| serial | UInt32 | No |
#### Return Type: *String*

***


### HasGump(*ID*)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| *ID* | *UInt32* | YES |
#### Return Type: *UInt32*

***


### ReplyGump(button, *gump*)
**Parameters**  
| Name | Type | Optional |
| --- | --- | --- |
| button | Int32 | No |
| *gump* | *UInt32* | YES |
#### Return Type: *Boolean*

***

