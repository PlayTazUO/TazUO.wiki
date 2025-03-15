[API.zip](https://github.com/user-attachments/files/19257713/API.zip) 👈 You can put this API.py into the same directory as your legion `.py` script, add `import API` to the top of your `.py` script and it will give you some intellisense help.

# API  
This was automatically generated on version `v3.28.0.0`.  

## Class Description
This class represents the **API** type.  

## Properties
- **Backpack** (*Item*)
- **Player** (*PlayerMobile*)

## Enums
### Direction
| Name | Value |
| --- | --- |
| North | 0 |
| Right | 1 |
| East | 2 |
| Down | 3 |
| South | 4 |
| Left | 5 |
| West | 6 |
| Up | 7 |
| Running | 128 |
| NONE | 237 |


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

