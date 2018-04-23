URL: POST: /module/get/ids
```
Request content:
{
    APIKEY: "the api key",
    UUID: ["uuid1", "uuid1", ...]
}

Response content:
{
    STATUS: "the status code",
    MODULEIDS: ["moduleId1", "moduleId2", ...],
    COMMAND: [
               ["cmdName1", param1, param2, ...],
               ["cmdName2", param1, param2, ...],
               ...
             ]
}
```