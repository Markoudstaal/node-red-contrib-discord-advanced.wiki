## Introduction
With Scheduled events, you will now be able to schedule "events" in your server ahead of time so that your community can learn about and be notified of when they're occurring and be notified when you're live.

[Scheduled events](https://support.discord.com/hc/en-us/articles/4409494125719-Scheduled-Events)

[Discord api guild scheduled events](https://discord.com/developers/docs/resources/guild-scheduled-event)

## Flow

<p align="center" width="100%" >
  <img width="80%" style="margin-left:15px;" src="/Markoudstaal/node-red-contrib-discord-advanced/wiki/images/scheduled_event_discord.png">  
</p>

## Examples

```js
msg.action = "create";
msg.guild = "830549562909130803";
msg.eventName = "Test";
msg.eventType = "external";
msg.channel = "830549563457798159";
msg.description = "My event";
msg.eventLocation = "BsAs Argentina";
msg.scheduledStartTime = new Date('2024-10-01 10:00:00');
msg.scheduledEndTime = new Date('2024-10-01 11:00:00');

return msg;
```

<p align="center" width="100%" >
  <img width="80%" style="margin-left:15px;" src="/Markoudstaal/node-red-contrib-discord-advanced/wiki/images/scheduled_event_node-red.png.png">  
</p>