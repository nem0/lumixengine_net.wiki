
Create server

```lua
local port = 1234
local max_clients = 1
Network.createServer(port, max_clients)
```

Set callback

```lua
Network.setCallback(function(type, id, event)
	Engine.logError(Network.eventPacketToString(event))
end)
```

Connect to server

```lua
local port = 1234
connection = Network.connect("localhost", port)
```

Send string message

```lua
local reliable = true
Network.sendString(connection, "test", reliable)
```
