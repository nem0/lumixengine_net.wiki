Caller:

```lua
Network.call(g_network, connection, "function_name", "arg0_value")
```

Callee:

```lua
Network.RPCFunctions = {
	function_name = function(arg)
		Engine.logError("RPC " .. tostring(arg))
	end
}
```
