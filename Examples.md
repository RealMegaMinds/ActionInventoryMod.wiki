This are just some examples of different parts.
# Action Inventory
This creates an action inventory named "example" which is displayed as "Example Action Inventory" in dark green, with 1 row, no openers, no action items, and be opened by commands and signs but not action items.
<details>
<summary>Example</summary>
<pre>{
  "name": "example",
  "displayName": {
    "text": "Example Action Inventory",
    "color": "dark_green"
  },
  "rows": 1,
  "disableCommand": false,
  "disableSign": false,
  "disableAction": true,
  "openers": [],
  "items": []
}</pre></details>

# Opener
This creates an opener that opens the action inventory when a stick is used.
<details>
<summary>Example</summary>
<pre>{
  "type": "identifier",
  "clickType": "use",
  "what": "itemstack",
  "id": "minecraft:stick"
}</pre></details>

# Action Item
This creates an action item in the seventh slot that is represented by an enchanted diamond sword and has no requirements or actions.
<details>
<summary>Example</summary>
<pre>{
  "slot": 7,
  "representation": {
    "item": "minecraft:diamond_sword",
    "count": 1,
    "nbt": "{Enchantments:[{lvl: 3, id: \"looting\"}, {lvl: 5, id: \"sharpness\"}]}"
  },
  "requirements": [],
  "actions": []
}</pre></details>

# Requirement
This creates a requirement that makes a player have at least 1 xp level to see the action item (doesn't use any levels).
<details>
<summary>Example</summary>
<pre>{
  "type": "xp",
  "when": "view",
  "requiredCost": 1,
  "consumes": false
}</pre></details>

# Action
This creates an action that gives the player an enchanted diamond sword.
<details>
<summary>Example</summary>
<pre>{
  "type": "give",
  "itemStack": {
  "item": "minecraft:diamond_sword",
  "count": 1,
  "nbt": "{Enchantments:[{lvl: 3, id: \"looting\"}, {lvl: 5, id: \"sharpness\"}]}"
}</pre></details>

# Here Is A Complete Example

This creates an action inventory that incorporates all the above examples with some extra.
<details>
<summary>Example</summary>
<pre>{
  "name": "example",
  "displayName": {
    "text": "Example Action Inventory",
    "color": "dark_green"
  },
  "rows": 1,
  "disableCommand": false,
  "disableSign": false,
  "disableAction": true,
  "openers": [
    {
      "type": "identifier",
      "clickType": "use",
      "what": "itemstack",
      "id": "minecraft:stick"
    }
  ],
  "items": [
    {
      "slot": 7,
      "representation": {
        "item": "minecraft:diamond_sword",
        "count": 1,
        "nbt": "{Enchantments:[{lvl: 3, id: \"looting\"}, {lvl: 5, id: \"sharpness\"}]}"
      },
      "requirements": [
        {
          "type": "xp",
          "when": "view",
          "requiredCost": 1,
          "consumes": false
        },
        {
          "type": "xp",
          "when": "click",
          "requiredCost": 2,
          "consumes": true,
          "allowPartial": true,
          "resets": true
        }
      ],
      "actions": [
        {
          "type": "give",
          "itemStack": {
            "item": "minecraft:diamond_sword",
            "count": 1,
            "nbt": "{Enchantments:[{lvl: 3, id: \"looting\"}, {lvl: 5, id: \"sharpness\"}]}"
          }
        },
        {
          "type": "sound",
          "sound": "minecraft:ui.toast.challenge_complete",
          "pitch": 1,
          "volume": 1
        }
      ]
    }
  ]
}</pre></details>
