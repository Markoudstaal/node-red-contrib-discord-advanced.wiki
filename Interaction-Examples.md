## Creating Slash Commands

Pre-settings: You have to set this flow variables in order to use it
```js
const clientId = flow.get("clientId");
const guildId = flow.get("guildId");
const token = flow.get("botToken");
```
<p align="center" width="100%" >
  <img width="70%" style="margin-left:15px;" src="/Markoudstaal/node-red-contrib-discord-advanced/wiki/images/examples/slashCommands.png">
  <img width="70%" src="/Markoudstaal/node-red-contrib-discord-advanced/wiki/images/examples/discordCreateAccountExample.png">
</p>

[Flow example](./examples/creatingCommands.json)

## Creating components

Adding components to a message creates a interaction between someone and the bot.
All the components are created inside a Row Component.

* Button component
```json
[
    {
        "type": 1,
        "components": [
            {
                "type": 2,
                "label": "Option 1",
                "style": 3,
                "custom_id": "click_opt1"
            },
            {
                "type": 2,
                "label": "Option 2",
                "style": 4,
                "custom_id": "click_opt2"
            }
        ]
    }
]
```
* Flow adding components
<p align="center" width="100%" >
  <img width="70%" style="margin-left:15px;" src="/Markoudstaal/node-red-contrib-discord-advanced/wiki/images/examples/creatingComponents.png">  
</p>
<p align="center" width="100%" >
  <img src="/Markoudstaal/node-red-contrib-discord-advanced/wiki/images/examples/buttonExample.png">
</p>

[Flow example](./examples/creatingComponents.json)

## Responding to button and select menu

<p align="center" >
  [[/images/examples/buttonMenuSelectInteraction.png|Example]]
</p>

[Flow example](./examples/buttonSelectMenuInteraction.json)


## Responding to commands

[[/images/examples/respondingToCommands.png|Flow]]

[Flow example](./examples/respondingToCommands.json)

## Responding to commands with ephemeral response

[[/images/examples/commandWithEphemeral.png|Flow]]
In this example, the node replies the command with ephemeral flag and then edits it.
[[/images/examples/ephemeral.png|EphemeralResponse]]
[[/images/examples/echo2DM.png|DM]]

[Flow example](./examples/commandWithEphemeral.json)

## Responding to autocomplete

[[/images/examples/autocomplete.png|Flow]]

```js
let newMessage = {};
newMessage.action = "respondAutocomplete";
newMessage.autoCompleteChoices = ["Juan", "Javier", "Hernan"];
newMessage.interactionId = msg.payload.id;
return newMessage;
```
[Flow example](./examples/autcomplete.json)