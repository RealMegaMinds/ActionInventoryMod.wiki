# Items
***
Action items are what actually do things in an action inventory. Action items are displayed as itemstacks. Action items can have requirements for viewing/using and actions that occur when clicked.

Action items are represented by a json object. All action items have:
#### Slot
key = 'slot'  
This is an int. This determines where the action item is placed in the inventory. Must be between 0 and the inventory rows * 9 (includes 0).
#### Representation
key = 'representation'  
This is a string. This is an itemstack in snbt format. This is what the action item is displayed as in the inventory.
#### Requirements
key = 'requirements'  
This is an array of objects. See [[Requirements]] page for more information.
#### Actions
key = 'actions'  
This is an array of objects. See [[Actions]] page for more information.












MOVE TO ACTIONS PAGE
#### Type
key = 'type'  
Can be one of 'command', 'give', 'open', 'sound', 'allmessage', 'multimessage', 'playermessage', 'servermessage', and 'singlemessage'.