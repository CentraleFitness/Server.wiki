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
    MODULEIDS: ["moduleId1", "moduleId2", ...]
    COMMAND: [
               {"cmd1": [params]},
               {"cmd2": [params]},
             ]
}
```