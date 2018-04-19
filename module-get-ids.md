URL: POST: /module/get/ids
```
Request content:
{
    API_KEY: "the api key",
    UUID: ["uuid1", "uuid1", ...]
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