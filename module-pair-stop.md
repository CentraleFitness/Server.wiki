URL: POST: /module/pair/stop
```
Request content:
{
    APIKEY: "the api key",
    UUID: ["uuid1", "uuid2", ...]
}

Response content:
{
    STATUS: "the status code",
    COMMAND: [
               ["cmdName1", param1, param2, ...],
               ["cmdName2", param1, param2, ...],
               ...
             ]
}
```