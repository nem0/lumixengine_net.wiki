## Caller

Connection must be initialized with [Low-level API](https://github.com/nem0/lumixengine_net/wiki/Low-level-API) first 

```lua
Network.call(g_network, connection, "function_name", "arg0_value")
```

The third argument is name of the function. It has to be in table ```Network.RPCFunctions```. There can by any number of arguments after the 3rd argument. 

```lua
Network.call(g_network, connection, "function_with_4_args", "arg0_value", 1234, true, "arg4_value")
```

Only strings, numbers and booleans are supported.

## Callee

```lua
Network.RPCFunctions = {
	function_name = function(arg)
		Engine.logError("RPC " .. tostring(arg))
	end
}
```
