### http://SERVER_URL/moduleSendProduction/
```
{
	"api_key": api_key,
	"production": {
		session_id1: watt1,
		session_id2: watt2,
		...
	}
}
```

_Request is valid_ 
```
{
	"status": "ok",
	"tasks": {
		"cmd1": ...,
		"cmd2": ...
	}
}
```

_Request in invalid:_
```
{
	"status": "ko",
	"reason": "Invalid param (api_key)" #example
}
```

***
### http://SERVER_URL/moduleGetId/
```
{
	"api_key": api_key,
	"uuid": [uuid1, uuid2, uuid3, ...]
}
```
_Request is valid:_
```
{
	"status": "ok"
	"id": {
		"uuid1": "id1",
		"uuid2": "id2",
		"uuid3": "id3",
		...
	"tasks": {
		"cmd1": ...,
		"cmd2": ...
	}
}
```

_Request in invalid:_
```
{
	"status": "ko",
	"reason": "Invalid param (api_key)" #example
}
```

