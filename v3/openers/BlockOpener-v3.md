## Block Opener
Block openers open based on the block a player used or attacked.

They look like:
```
{
  ...common fields...
  "block": "",
  "position": {},
  "entityType": "",
  "tags": [],
  "tagOption": ""
}
```
(common fields are specified in [[Openers v3]])

## Block (optional)
This is the name of the block. This is an identifier. See [[Common Types v3]].

## Position (optional)
This is the position of the block. This is an block pos. See [[Common Types v3]].

## Entity Type (optional)
This is the type of block entity the block must have. This is an identifier. See [[Common Types v3]].

## Tags (optional)
These are the tags to check a block for. This is an array of identifiers. See [[Common Types v3]].

## Tag Option (defaults to `"ANY"`)
This specifies how the tags are checked. This is a string.
<details>
<summary>Options</summary>

* `"ANY"` true if any tags match
* `"NONE"` true if none of the tags match
* `"ALL"` true if all of the tags match
* `"EXACT"` true if all of the tags match and there are no others
</details>