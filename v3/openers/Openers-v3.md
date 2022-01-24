## Openers
Openers are how action inventories are able to be used. Openers open action inventories for players when they do something. These are the types of openers:
<details>
<summary>Types</summary>

* [[ItemOpener v3]]
* [[EntityOpener v3]]
* [[BlockOpener v3]]
</details>

Openers look like:

```
{
  "type": "",
  "guiName": "",
  ...other fields...
}
```

## Type (required)
This is the type of the opener. This is a string.
<details>
<summary>Types</summary>

* `"Item"`
* `"Entity"`
* `"Block"`
</details>

## Gui Name (required)
This is the name of the action inventory builder to use. This is an identifier. See [[Common Types v3]].