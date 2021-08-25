## Introduction
Welcome to the node-red-contrib-discord-advanced wiki!

This package is based on node-red-contrib-discord by Joris vd Donk which can be found [here](https://github.com/jorisvddonk/node-red-contrib-discord). That package hasn't been updated in a while and is lacking in a few features. Therefore this advanced package has been created to provide a more up-to-date and feature packed node library.

This package allows you to interact with Discord in Node-RED. It works by using [DiscordJS](https://discord.js.org/#/) and has the following actions build in:
* Receive messages from any Discord servers your BOT is in.
* Send messages in a specific channel.
* Send private messages to users.
* Add attachments to messages.
* Edit messages in a channel.
* Delete messages in a channel.
* Allow full control over the BOT by access of the DiscordJS client.

All these features are packed into 3 nodes:
* [discordMessage](https://github.com/Markoudstaal/node-red-contrib-discord-advanced/wiki/discordMessage)
* [discordMessageManager](https://github.com/Markoudstaal/node-red-contrib-discord-advanced/wiki/discordMessageManager)
* [discordPermissions](https://github.com/Markoudstaal/node-red-contrib-discord-advanced/wiki/discordPermissions)
* [discordClient](https://github.com/Markoudstaal/node-red-contrib-discord-advanced/wiki/discordClient)

To find out how to setup the nodes in Node-RED you can head over to the [installation and setup](https://github.com/Markoudstaal/node-red-contrib-discord-advanced/wiki/Installation-and-setup) page.
## Support
This WIKI will provide most of the documentation needed to setup and use the nodes. If after reading the WIKI you still need support you can find me on [this Discord server](https://discord.gg/HPva4sjezt).

## Issues
Issues can also be reported via the [Discord server](https://discord.gg/HPva4sjezt) but it's preferably done via the GitHub Issues which can be found [here](https://github.com/Markoudstaal/node-red-contrib-discord-advanced/issues).

## Feature requests
Feature requests are very welcome and they can be submitted via the [Discord server](https://discord.gg/HPva4sjezt) too.

## Example bot
There is an example bot in the [Discord server](https://discord.gg/HPva4sjezt) that shows some basic usage of this node-red package. You can try out the bot in the discord while seeing how it works by adding it to your own flow. To download the JSON to import click [here](https://github.com/Markoudstaal/node-red-contrib-discord-advanced/wiki/nodeBot.json).

[[/images/flow/flow.PNG|Example bot flow]]
