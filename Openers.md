# Openers
***
Openers are what allow you to actually open up action inventories. There are five things that can trigger an opener: use item, use/attack block, use/attack entity, command, and special signs.

Openers are represented by a json object. All openers have:
#### Type
key = 'type'  
Can be one of 'name', 'tag', 'nbt', 'pos', 'type', 'uuid', 'team', or 'boolean'.
#### ClickType
key = 'clickType'  
Can be one of 'attack' or 'use'.
#### What
key = 'what'  
Can be one of 'block', 'blockentity', 'itemstack', 'entity', 'command', 'inventoryclick', or 'sign'. (Not all types support all whats)

## Type Specific
Depending on the type, there are additional requirements.
### Name
supported whats: 'entity', 'itemstack', and 'block'  
An opener with type 'name' must have:
> #### Name
> key = 'name'  
> This is an object. This is the name that the item/entity/block must have to open. Visit [here](https://minecraft.tools/en/json_text.php) for help creating text.
> #### Only Checks Text
> key = 'onlyChecksText'  
> This is a boolean. This determines whether only the actual string values should be checked (true) or if the styles should also be checked (false).
> #### Use Custom
> key = 'useCustom'  
> This is a boolean. This determines if the custom name is checked (true) or is the default/non-custom name is checked (false).
> Doesn't work with blocks.
### Tag
supported whats: 'entity', and 'block'  
An opener with type 'tag' needs:
> #### Tag
> key = 'tag'  
> This is a string. This is the identifier of the tag to check.
### NBT
supported whats: 'blockentity', 'itemstack', and 'entity'  
An opener with type 'nbt' must have:
> #### Key
> key = 'key'  
> This is a string. This is the name of the nbt key to look for.
> #### Value
> key = 'value'  
> This is a string. It is in snbt format. This is the value to check.
> #### Only Check Presence
> key = 'onlyCheckPresence'  
> This is a boolean. This determines whether the presence of a key is enough (true) or if the value should also be matched (false). 
### Pos
supported whats: 'blockentity', and 'entity'  
An opener with type 'pos' must have:
> #### Pos
> key = 'pos'  
> This is an array. Should contain three ints which are the x, y, and z components of the position.
### Type
supported whats: 'blockentity', and 'entity'  
An opener with type 'type' must have:
> #### Type
> key = 'type'  
> This is a string. This is the identifier of the type to check.
### UUID
supported whats: 'entity'  
An opener of type 'uuid' must have:
> #### UUID
> key = 'uuid'  
> This is a string. This is the UUID to check.
### Team
supported whats: 'entity'  
An opener of type 'team' must have:
> #### Team Name
> key = 'teamName'  
> This a string. This is the name of the team to check.
### Boolean
supported whats: 'command', 'sign', 'inventoryclick'  
('command' and 'inventoryclick' do not use a 'clicktype')  
An opener of type 'boolean' must have:
> #### Is Allowed
> key = 'isAllowed'  
> This is a boolean. This determines whether the action (given by what) is allowed (true) or not (false).