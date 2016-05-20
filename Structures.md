Note all structures include their original Discord object's attributes if not overwritten.

#### `base(parent)`
A base class for structures.

###### Methods
- `update(data)` loops over `data` and sets all keys and their respective values to `self`. Triggers `onUpdate`.
- `onUpdate()` used by children to know when their data is updated.

#### `User(client)`
Represents a Discord user.
###### Attributes
- `channel` a `Channel` structure representing a [DM](https://discordapp.com/developers/docs/resources/channel#dm-channel-object) channel with the user, if cached.

#### `Server(client)`
Represents a Discord guild. Refer to [this](https://github.com/satom99/litcord/wiki/Client#createservername-region-icon) for creation.
###### Methods
- `delete()` permanently deletes this guild from Discord. Note this is not reversible.
- `unbanUser(user)` requires either an user ID or an `User` structure.
- `getInvites()` returns a `Cache` object containing `Invite` structures.
- `createChannel({...})` requires a table containing [these](https://discordapp.com/developers/docs/resources/guild#create-guild-channel) parametters.
- `createTextChannel(name)` creates a text channel.
- `createVoiceChannel(name[, bitrate])` creates a voice channel. `bitrate` defaults to 96000.
- `modify({...})` requires a table with any [parameter](https://discordapp.com/developers/docs/resources/guild#modify-guild) to modify.
- `setOwner(owner)` alias of `modify`, requires either an user ID or an `User` structure.
- `setName(name)` alias of `modify`, sets guild's name to `name`.
- `setRegion(region)` alias of `modify`, sets guild's voice region to `region`.
- `setIcon(icon)` alias of `modify`, sets guild's icon to `icon`.
- `setSplash(splash)` alias of `modify`, sets guild's splash to `splash`.
- `setAFKchannel(channel)` alias of `modify`, requires either a channel ID or a `Channel` structure.
- `setAFKtimeout(timeout)` alias of `modify`, requires an int in miliseconds.

###### Attributes
- `invites` a `Cache` object containing invites as `Invite` structures. Usage of `getInvites` is advised as it retrieves invites in case these are not cached.
- `bans` a `Cache` object containing banned users as `User` structures.
- `roles` a `Cache` object containing `Role` structures.
- `members` a `Cache` object containing `User` structures.
- `channels` a `Cache` object containing `Channel` structures.
- `owner` an `User` structure representing guild's owner.
- `afk_channel` a `Channel` structure representing guild's AFK channel, if set.
- `embed_channel` a `Channel` structure representing guild's embed channel, if set.

##### `Role(server)`
Represents a guild role.

##### `ServerMember(server)`
Represents a guild member.
###### Methods
- `kick()` kicks the member.
- `ban(days)` bans the member, days represents _the number of days to delete messages for_. Refer to server's `unbanUser` method for removing bans.

###### Attributes
- `user` an `User` object representing member's data.
- `roles` an array containing `Role` structures.

#### `Channel(parent)`
Represents a Discord channel/DM. `parent` can be an `User` or a `Server`.

###### Methods
- `sendMessage(content[, options])` sends a message and returns a `Message` structure.
- `getInvites()` equivalent to server's but channel-level.

###### Attributes
- `invites` a `Cache` object containing invites as `Invite` structures. Usage of `getInvites` is advised as it retrieves invites in case these are not cached.
- `history` a `Cache` object of sent messages as `Message` structures.
- `isVoice` a bool set to true in case it is a voice channel.

##### `Message(channel)`
Represents a Discord message.

###### Methods
- `reply(...)` calls message's parent channel's `sendMessage` method, prepends a mention to `content` if sent in a guild channel.
- `edit(content)` changes the message's `content`.
- `delete()` deletes the message.

###### Attributes
- `author` an `User` structure representing message's author.
- `channel` a `Channel` structure representing message's origin channel.

#### `Invite(parent)`
Represents a Discord guild/channel invite.

###### Methods
- `acept()` accepts the invite.
- `delete()` deletes the invite.