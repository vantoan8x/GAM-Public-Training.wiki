Syntax for Route Pipe.
<lable>[CARMPUSHVK].functionName > SaveToKey: Param1: Param2.1, Param2.2, Param2.3: ...
```
`<pos1>A.findOne(pipeInput) > pipeOutputKeyA: model1:
	({"key1", "value1", "key2": "@import.value"}):
	({"keyB": ["string 1", "@import.string", 1, 100]}):
	(["@key.a.b", 1, "10", stringWithoutQuote]):
	(
		a.b = x.y,
		newKey = oldkey,
		anotherKey = fn?a?b,
		respData = "OK baby"
	)
`,
```