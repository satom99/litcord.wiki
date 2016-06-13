Note all structures include their original Discord object's attributes if not overwritten. Most methods' descriptions may not include all valid attributes - and thus only those with a custom method.

#### `base(parent)`
A base class for structures.

###### Methods
- `update(data)` loops over `data` and sets all keys and their respective values to `self`. Triggers `__onUpdate`.
- `__onUpdate()` used by children to know when their data is updated.

#### `User(client)`
Represents a Discord user.
###### Methods
- `sendMessage(...)` creates a DM channel if not existent and calls its `Channel` structure `sendMessage` method.

###### Attributes
- `channel` a `Channel` structure representing a [DM](https://discordapp.com/developers/docs/resources/channel#dm-channel-object) channel with the user, if cached.

#### `Server(client)`
Represents a Discord guild. Refer to [this](https://github.com/satom99/litcord/wiki/Client#createservername-region-icon) for creation.
###### Methods
- `delete()` permanently deletes this guild from Discord. Note this is not reversible.
- `unbanUser(user)` requires either an user ID or an `User` structure.
- `getInvites()` returns a `Cache` object containing `Invite` structures.
- `getBans()` returns a `Cache` object containing banned users as `User` structures.
- `createRole({...})` creates a new guild role and returns a `Role` structure, calls role's `edit` method with given object.
- `createChannel({...})` requires an object containing [these](https://discordapp.com/developers/docs/resources/guild#create-guild-channel) parametters.
	- `createTextChannel(name)` creates a text channel.
	- `createVoiceChannel(name[, bitrate])` creates a voice channel. `bitrate` defaults to 96000.
- `modify({...})` requires an object with any [parameter](https://discordapp.com/developers/docs/resources/guild#modify-guild) to modify.
	- `owner` either an int representing an user ID or an `User` structure `or setOwner(owner)`.
	- `name` a string representing new guild's name `or setName(name)`.
	- `region` a string representing new guild's region `or setRegion(region)`.
	- `icon` a string representing new guild's icon `or setIcon(icon)`.
	- `splash` a string representing new guild's splash `or setSplash(splash)`.
	- `setAFKchannel(channel)` requires either a channel ID or a `Channel` structure.
	- `setAFKtimeout(timeout)` requires an int in miliseconds.

###### Attributes
- `invites` a `Cache` object containing invites as `Invite` structures. Usage of `getInvites` is advised as it retrieves all invites in case these are not cached.
- `bans` a `Cache` object containing banned users as `User` structures. Usage of `getBans` is advised as it retrieves bans in case these are not cached.
- `roles` a `Cache` object containing `Role` structures.
- `members` a `Cache` object containing `User` structures.
- `channels` a `Cache` object containing `Channel` structures.
- `owner` an `User` structure representing guild's owner.
- `afk_channel` a `Channel` structure representing guild's AFK channel, if set.
- `embed_channel` a `Channel` structure representing guild's embed channel, if set.
- `__voiceConnection` a `voiceConnection` structure, only present if ever joined a voice channel on this guild.

##### `Role(server)`
Represents a guild role.
###### Methods
- `edit({...})` requires an object containing attributes to change.
	- `name` a string representing desired new name `or setName(name)`.
	- `position` an int representing desired new display position `or setPosition(position)`.
	- `color` an int representing desired rgb color `or setColor(color)`.
	- `hoist` a bool representing whether _should this role be displayed separately in the sidebar_ `or setHoist(hoist)`.

###### Attributes
- `permissions` a `Permissions` object.


##### `ServerMember(server)`
Represents a guild member.
###### Methods
- `kick()` kicks the member.
- `ban(days)` bans the member, days represents _the number of days to delete messages for_. Refer to server's `unbanUser` method for removing bans.
- `edit({...})` requires an object containing [attributes](https://discordapp.com/developers/docs/resources/guild#modify-guild-member) to change.
	- `nick` a string representing member's nickname to set `or setNickName(nick)`.
	- `mute` a bool representing whether member is muted `or setMuted(mute)`.
	- `deaf` a bool representing whether member is deafened `or setDeaf(deaf)`.
	- `move(channel)` with either an id or a `Channel` structure, representing a voice channel to move the user to.
	- `roles` an array of roles this member is assigned to `or addRole/revokeRole(role)`.

###### Attributes
- `user` an `User` object representing member's data.
- `roles` an array containing `Role` structures.

#### `Channel(parent)`
Represents a Discord channel/DM. `parent` can be an `User` or a `Server`.

###### Methods
- `sendFile(data[, ...])` calls `sendMessage` with options attribute `file` set to data, which should be raw content.
- `sendMessage(content[, options])` sends a message and returns a `Message` structure.
- `getInvites()` equivalent to server's but channel-level.
- `createInvite([{...}])` optionally accepts an object with any [valid parameter](https://discordapp.com/developers/docs/resources/channel#create-channel-invite) set, returns an `Invite` structure.
- `modify({...})` requires an object containing attributes to change.
	- `name` a string `or setName(name)`.
	- `topic` a string `or setTopic(topic)`.
	- `bitrate` an int `or setBitrate(bitrate)`.
	- `setSlots` an int `or setSlots(slots)`.

###### Attributes
- `invites` a `Cache` object containing invites as `Invite` structures. Usage of `getInvites` is advised as it retrieves all invites in case these are not cached.
- `history` a `Cache` object of sent messages as `Message` structures.
- `isVoice` a bool set to true in case it is a voice channel.
- `permission_overwrites` a `Cache` object containing `Overwrite` objects.

##### `Overwrite(channel)`
Represents a Discord channel permission overwrite.

###### Methods
- `delete()` deletes the overwrite.

###### Attributes
- `permissions` a `Permissions` object.

##### `Message(channel)`
Represents a Discord message.

###### Methods
- `reply(...)` calls message's parent channel's `sendMessage` method, prepends a mention to `content` if sent in a guild channel.
- `edit(content)` changes the message's `content`.
- `delete()` deletes the message.

###### Attributes
- `author` an `User` structure representing message's author.
- `mentions` an array containing mentioned users as `User` structures.
- `channel` a `Channel` structure representing message's origin channel.
- `cleanContent` a string with all mentions fixed, i.e. if an user is mentioned their name is shown instead.
- `client_mentioned` a bool representing whether logged in client is mentioned.


#### `Permissions(parent)`
A management class for permissions. `parent` should always be an `Overwrite` or a `Role` object.

###### Methods
- `has(name)` returns a bool representing whether input permission is added.
- `add(name)` adds a permission from [valid permissions](https://github.com/satom99/litcord/blob/master/litcord/constants/permissions.lua), i.e. `create_instant_invite`.
- `remove(name)` removes a permission from valid permissions.

#### `Invite(parent)`
Represents a Discord channel invite.

###### Methods
- `accept()` accepts the invite. Refer to client's `acceptInvite` method for direct acceptance.
- `delete()` deletes the invite.

###### Attributes
- `server` a `Server` structure representing the guild this invite is for.
- `channel` a `Channel` structure representing the channel this invite is for.