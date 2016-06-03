### Methods
#### `login({...})`
Requires an object containing either a `token` or both an `email` and a `password`.
- `token` a string representing an Oauth token.
- `email` a string representing an account's email.
- `password` a string representing an account's password.

#### `setStats({...})`
Requires an object containing any of the following attributes.
- `username` a string representing client's display name `or setName(name)`.
- `avatar` a base64 string `or setAvatar(avatar)`.
- `game` a string representing currently playing game `or setGame(game)`.
- `setIdle(idle)` a bool indicating whether client is idle or not.

#### `createServer(name, region[, icon])`
Creates a Guild and returns a `Server` structure representing newly created guild.
- `name` a string representing new guild's name.
- `region` a string representing desired voice region, usually obtained with `getRegions`.
- `icon` a base64 string representing new guild's icon.

#### `getRegions(callback)`
Returns an array containing valid guild voice [regions](https://discordapp.com/developers/docs/resources/voice#voice-region).

#### `acceptInvite(code)`
Accepts a guild invite.
- `code` a string representing an invite's unique code.

***

### Attributes
#### `settings`
An object containing client's settings.
- `force_fetch` whether all guild members should be fetched, ignores `large_threshold`.
- `auto_reconnect` whether socket should automatically reconnect on connection lost, defaults to true.
- `large_threshold` [ref](https://discordapp.com/developers/docs/topics/gateway#gateway-identify), defaults to 250.
- `shard` a guild [sharding](https://discordapp.com/developers/docs/topics/gateway#sharding) array.

#### `rest`
A `rest` object.

#### `socket`
A `Socket` object.

#### `user`
An `User` structure representing logged in client user's object.

#### `users`
A `Cache` object containing loaded users stored as `User` structures.

#### `servers`
A `Cache` object containing servers the client is in stored as `Server` structures.

#### `__channels`
A `Cache` object used as a map for stored `Channel` structures.

