Caller:

```lua
Network.call(g_network, connection, "test", "arg")
```

Callee:

```lua
Network.RPCFunctions = {
	test = function(arg)
		Engine.logError("RPC " .. tostring(arg))
	end
}
```
