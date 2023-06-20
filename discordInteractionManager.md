## Introduction

The discordInteraction node listens for interactions inside discord. 
The current features are:
* Listen only a specified type of interaction (button, select menu, slash command, message context menu) or all.
* Listen for a specified `command_name` or `custom_id` on a interaction, or a set of them.
* Set a message for reply a command and continue a flow
* Obtain slash commands selected options.
* Obtain select menu selected options.

## Configuration
[[/images/discordInteractionDialog.png|Dialog]]

## Interactions flow
In order to not show errors on commands executions on discord by exceeding the default time to respond to them, the node defers the update and the reply. In the case of buttons and select menu, the node defers the update. In the case of commands, the node replies automatically with a custom message and captures the original message. After that, the node sends it to the flow, in order to edit it in a later moment in a flow.

[[/images/discordInteraction_flow.png|Flow]]

## Outputs
These are the ouputs for each created interaction that this node captures
| Output | Type | Options | Description |
| --- | --- | --- | --- |
| `msg.payload` | Object | | General information of the interaction | 
| `msg.payload.user` | Object | | Information of discord interaction user |
| `msg.payload.member` | Object | | Information of the guild member, user related |
| `msg.payload.message` | String  | | Information of the original message where the interaction occurs |
| `msg.payload.options` | Array | | Array with selected options in the command |
| `msg.payload.replyMessage` | Object | | Message data for the replied message (Only commands and MessageContextMenu) |
| `msg.interactionObject` | Object |  | (Optional) Original Interaction Object |
<br/>

For more information about interactions and event `interactionCreate`, please see original documentation [Receiving and Responding to an Interaction](https://discord.com/developers/docs/interactions/receiving-and-responding). 


