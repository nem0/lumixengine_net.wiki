Caller:

```lua
Network.call(g_network, connection, "test", "arg")
```

Callee:
```
Network.RPCFunctions = {
	test = function(arg)
		Engine.logError("RPC " .. tostring(arg))
	end
}
```
