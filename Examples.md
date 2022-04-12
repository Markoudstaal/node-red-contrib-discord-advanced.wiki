## Some basic examples of using nodes
### Responding to button and select menu
[[/images/examples/buttonMenuSelectInteraction.png|Example]]

[Full example flow](./examples/buttonSelectMenuInteraction.json)

### Creating components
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
[[/images/examples/creatingComponents.png|Example]]
[[/images/examples/buttonExample.png|Example]]

[Full example flow](./examples/creatingComponents.json)

### Creating Slash Commands

Pre-settings: You have to set this flow variables in order to use it
```js
const clientId = flow.get("clientId");
const guildId = flow.get("guildId");
const token = flow.get("botToken");
```
[[/images/examples/slashCommands.png|Flow]]
[[/images/examples/discordCreateAccountExample.png|Discord]]

[Full example flow](./examples/creatingCommands.json)

### Responding to commands
[[/images/examples/respondingToCommands.png|Flow]]

[Full example flow](./examples/respondingToCommands.json)

### Creating a thread
Using discordClient node, within a function node:
```js
const channelData = msg.discord.channels.cache.get("00000000000"); //Set discord channel id
const thread = await channelData.threads.create({
	name: 'food-talk',
	autoArchiveDuration: 60,
	reason: 'Needed a separate thread for food',
});
msg.channelData = channelData;
return msg
```

### Setting a bot status
Using discordClient node, within a function node:
```js
msg.discord.user.setActivity('your status', {
 type: 'STREAMING',
 url: 'https://www.twitch.tv/ibai',
});

msg.status = "success";
return msg;
```