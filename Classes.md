#### `new(parent)`
Creates a new class object, `parent` is optional and represents a parent class.

#### `EventsBased()`
An event-emitter base class, used by `Client`. Refer to [this](https://github.com/satom99/litcord/wiki/Events) for valid events.

###### Methods
Both `on` and `once` also accept an array containing event names instead of a single event.
- `on(event, callback, once)` adds an event handler for `eventName`. When triggered, `callback` is called.
- `once(event, callback)` calls `on` with `once` set to true, which means this event will only be listened to once.
- `dispatchEvent(name, data)` dispatches an event calling any respective handler's callback with data.

###### Attributes
- `__eventHandlers` a table containing event handlers.

#### `Cache(discriminator)`
A storage class with various object-management functions. `discriminator` is optional and defaults to `id`.

###### Methods
- `add(object)` adds an object if no object with same `discriminator` was found.
- `update(new)` replaces an existing object, with same `discriminator`, with `new`.
- `remove(reference)` removes and object with same `discriminator` as `reference`.
- `getAll(key, value)` returns a table containing all objects where `object[key] == value`.
- `get(key, value)` same as previous one but returning first found object.

###### Attributes
- `__data` a table containing stored objects.
- `discriminator` string defining what key is used for discrimination.

#### `rest(client)`
A REST api management class. `parent` should always be a `Client` object. Requests always include an Authorization header containing socket's `token`. These also are sent again in case of [429](https://discordapp.com/developers/docs/topics/response-codes#responseerror-codes) or [502](https://discordapp.com/developers/docs/topics/response-codes#responseerror-codes) errors, always respecting given delay.

###### Methods
- `request({...})` performs a request based on given configuration attributes, requires an object.
- `method` a string representing what http method to use.
- `path` a string representing what api endpoint to use.
- `data` an object.

###### Attributes
- `client` parent `Client` object.
- `rateLimited` a bool set to true if client is being rate limited.

#### `Socket(client)`
A websocket management class. `parent` should always be a `Client` object.

###### Methods
- `send(opcode, data)` formats and sends a [Discord payload](https://discordapp.com/developers/docs/topics/gateway#gateway-op-codespayloads).
- `disconnect()` closes socket's connection.
- `connect()` retrieves gateway's endpoint, connects and identifies to Discord and calls `__listen`
- `__listen()` begins a while loop and listens for incoming websocket data.
- `__reconnect()` used as an alias for `connect` on disconnection.

###### Attributes
- `status` indicating whether socket is `IDLE(3)`, `CONNECTED(0)`, `CONNECTING(1)` or `RECONNECTING(2)`.
- `__client` parent `Client` object.
- `__sessionID` a string representing current session id.
- `__sequence` an int representing last sequence number received.
- `__gateway` a string representing socket's endpoint.
- `__timer` a [timer](https://luvit.io/api/timer.html) interval used for Discord's heartbeat.
- `__read` websocket's function, used for reading from stream.
- `__write` websocket's function, used for writing to stream.