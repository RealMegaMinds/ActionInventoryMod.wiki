## Requirement Action
Requirement actions execute other actions based on if the player clicking matches the requirements.

They look like:
```
{
  ...common fields...
  "entitySelector": ""
}
```
(common fields are specified in [[Actions v3]])

## Entity Selector (defaults to no requirement)
This is the entity selector that the player is matched against. This is a string.  
See [here](https://minecraft.fandom.com/wiki/Target_selectors#Target_selector_arguments) for information about entity selectors. `"@s"` is stuck on the front of what you provide; so, for example, `"entitySelector": "[name=Bob]"` would go to `"entitySelector": "@s[name=Bob]"`. You can also use [this](https://minecraft.tools/en/selector.php) for creating selectors. Just remove the @whatever from the front.