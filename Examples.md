## Responding to button and select menu

[[/images/examples/buttonMenuSelectInteraction.png|Example]]

[Full example flow](./examples/buttonSelectMenuInteraction.json)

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
[[/images/examples/creatingComponents.png|Example]]
[[/images/examples/buttonExample.png|Example]]

[Full example flow](./examples/creatingComponents.json)

## Creating Slash Commands

Pre-settings: You have to set this flow variables in order to use it
```js
const clientId = flow.get("clientId");
const guildId = flow.get("guildId");
const token = flow.get("botToken");
```
[[/images/examples/slashCommands.png|Flow]]
[[/images/examples/discordCreateAccountExample.png|Discord]]

[Full example flow](./examples/creatingCommands.json)

## Responding to commands

[[/images/examples/respondingToCommands.png|Flow]]

[Full example flow](./examples/respondingToCommands.json)

## Responding to commands with ephemeral response

[[/images/examples/commandWithEphemeral.png|Flow]]
In this example, the node replies the command with ephemeral flag and then sends a DM for de confirmation
[[/images/examples/ephemeral.png|EphemeralResponse]]
[[/images/examples/echo2DM.png|DM]]

[Full example flow](./examples/commandWithEphemeral.json)

## Creating a thread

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

## Setting a bot status

Using discordClient node, within a function node:
```js
msg.discord.user.setActivity('your status', {
 type: 'STREAMING',
 url: 'https://www.twitch.tv/ibai',
});

msg.status = "success";
return msg;
```

## Reacting to a message
Input for discordMessageManager

```js
msg.action = 'react';
msg.payload = '😄';
msg.message = msg.data.id; // if the messages comes from discordMessage
msg.channel = msg.channel.id // msg.channel or msg.channel.id works
```

## Attach an image from disk on an embed
```js
msg.embed = {
    "title": `Toyota Etios`,
      "description": `Compact Car`,
      "color": 0x00FFFF,
      "fields": [
        {
          "name": `Type`,
          "value": `Hatch`
        }
      ],
      "image": {
        "url": "attachment://etios.jpg"
      }
};
msg.attachments = '/usr/src/node-red/etios.jpg';
```
[Full example flow](./examples/embedWithImageFromFile.json)

## Attach an image from buffer on an embed
```js
msg.embed = {
    "title": `Toyota Etios`,
      "description": `Compact Car`,
      "color": 0x00FFFF,
      "fields": [
        {
          "name": `Type`,
          "value": `Hatch`
        }
      ],
      "image": {
        "url": "attachment://etios2.jpg"
      }
};
msg.attachments = { buffer: msg.payload, name: "etios2.jpg"};
```
[Full example flow](./examples/embedWithBufferAttachment.json)


## Attach an array of attachments
```js
msg.embed = {
    "title": `Toyota Etios`,
      "description": `Compact Car`,
      "color": 0x00FFFF,
      "fields": [
        {
          "name": `Type`,
          "value": `Hatch`
        }
      ],
      "image": {
        "url": "attachment://etios2.jpg"
      }
};
msg.attachments = [{ buffer: msg.payload, name: "etios2.jpg"}, "https://upload.wikimedia.org/wikipedia/commons/thumb/6/68/Orange_tabby_cat_sitting_on_fallen_leaves-Hisashi-01A.jpg/800px-Orange_tabby_cat_sitting_on_fallen_leaves-Hisashi-01A.jpg"];
```
[Full example flow](./examples/arrayOfAttachments.json)

## Publish a new message on announcent channel

The channel must be an announcement channel

```js
msg.payload = "Mi new announcement";
msg.channel = "1077588567209017384"; // Your channel ID
msg.crosspost = true;

return msg;
```

## Publish an existing message on announcent channel

The channel must be an announcement channel. The message must exist in this channel and it must not be published

```js
msg.channel = "1077588567209017384"; // Your channel ID
msg.message = "1077605124064682054";
msg.action = "crosspost";
```

## discordReaction: set Role

```js
msg.action = "set";
msg.user = "759860816857530369";
msg.guild = "830549562909130803";
msg.role = "905806871225565204";
```

## discordReaction: remove Role

```js
msg.action = "remove";
msg.user = "759860816857530369";
msg.guild = "830549562909130803";
msg.role = "905806871225565204";
```