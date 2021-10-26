# Actions
***
Actions determine what actually happens when an action item is clicked.

Actions are represented by a json object. All actions have:
#### Type
key = 'type'  
Can be one of 'command', 'give', 'open', 'sound', 'allmessage', 'multimessage', 'playermessage', 'servermessage', and 'singlemessage'.

## Type Specific
Depending on the type, there are additional requirements.
### Command
A requirement with type 'command' must have:
> #### Command
> key = 'command'  
> This is a string. This is the command to execute.
>#### From Server
> key = 'fromServer'  
> This is a boolean. This determines whether the command is executed by the server (true) or by the player (false).
> #### Make Temp OP
> key = 'makeTempOp'  
> This is a boolean. This determines whether the player should be temporarily given op to execute the command (true) or if the command should throw an 
> error if the player is not an op and the command requires it (false). If true, when the command is finished the player will be deopped (if they weren't previously opped).
