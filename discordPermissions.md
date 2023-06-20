## Introduction

This node allows you to check the permissions/roles of a specific user. discordPermissions lets you to set role to an user and to remove role too.

## Inputs
These are all the inputs this node takes. Below are specifc examples for use cases which also shows what variables are required for that action.
| Input | Type | Options | Description |
| --- | --- | --- | --- |
| `msg.action` |  String | get, set or remove | The action you wish to perform. When not set "get" is default. |
| `msg.user` | String | | The user ID for action destination | 
| `msg.guild` | String | | The guild id of the guild that is required to get user permissions |
| `msg.role` | String | | The role ID. Required when setting or removing a role to or from a user. |
<br/>

## Examples

### Getting user permissions/roles

```js
msg.action = "get";
msg.user = "759860816857530369";
msg.guild = "830549562909130803";
```
### Setting role to an user

```js
msg.action = "set";
msg.user = "759860816857530369";
msg.guild = "830549562909130803";
msg.role = "905806871225565204";
```

### Removing role from an user

```js
msg.action = "remove";
msg.user = "759860816857530369";
msg.guild = "830549562909130803";
msg.role = "905806871225565204";
```