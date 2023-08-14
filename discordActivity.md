## Introduction

The discordActivity lets you set the full presence of the bot. 
[Discord.js setPresence()](https://discord.js.org/#/docs/discord.js/main/class/ClientUser?scrollTo=setPresence)

<p align="center" width="100%" >
  <img width="80%" style="margin-left:15px;" src="/Markoudstaal/node-red-contrib-discord-advanced/wiki/images/discordActivity.png">
</p>
<p align="center" width="100%" >
  <img width="35%" style="margin-left:15px;" src="/Markoudstaal/node-red-contrib-discord-advanced/wiki/images/discordActivityOnDiscord.png">
</p>


## Inputs
| Input | Type | Options | Description |
| --- | --- | --- | --- |
| `msg.text` | String | | Name of de Activity | 
| `msg.url` | String | | Twitch/YouTube stream URL |
| `msg.type` | Number | Competing = 5, <br> Custom  = 4,<br> Watching  = 3,<br> Listening = 2, <br> Streaming = 1, <br> Playing = 0 | Type of the activity |
| `msg.status` | String  | online, idle, invisible or dnd | User status to be set |
<br/>

## Examples

```js
let msg = 
{
    type: 1,
    url: "https://www.twitch.tv/ibai",
    text: "Batman",
    status: "dnd"
};
```

```js
let msg = 
{
    type: 10,
    text: "Spotify",
    status: "idle"
};
```