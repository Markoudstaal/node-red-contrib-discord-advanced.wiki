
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

Using discordActivity node, within a function node:
```js
msg = 
{
    type: 1,
    url: "https://www.twitch.tv/ibai",
    text: "Batman",
    status: "dnd"
};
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

## Publish a new message on announcement channel

The channel must be an announcement channel

```js
msg.payload = "Mi new announcement";
msg.channel = "1077588567209017384"; // Your channel ID
msg.crosspost = true;

return msg;
```

## Publish an existing message on announcement channel

The channel must be an announcement channel. The message must exist in this channel and it must not be published

```js
msg.channel = "1077588567209017384"; // Your channel ID
msg.message = "1077605124064682054";
msg.action = "crosspost";
```

## Set Role with discordPermission

```js
msg.action = "set";
msg.user = "759860816857530369";
msg.guild = "830549562909130803";
msg.role = "905806871225565204";
```

## Remove Role with discordPermission

```js
msg.action = "remove";
msg.user = "759860816857530369";
msg.guild = "830549562909130803";
msg.role = "905806871225565204";
```