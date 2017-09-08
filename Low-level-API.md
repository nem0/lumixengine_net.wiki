
Create server

```lua
local port = 1234
local max_clients = 1
Network.createServer(g_network, port, max_clients)
```

Set callback

```lua
Network.setCallback(g_network, function(type, id, event)
	Engine.logError(Network.eventPacketToString(g_network, event))
end)
```

Connect to server

```lua
local port = 1234
connection = Network.connect(g_network, "localhost", port)
```

Send string message

```lua
local reliable = true
Network.sendString(g_network, connection, "test", reliable)
```
