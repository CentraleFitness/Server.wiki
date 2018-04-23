URL: POST: /module/production/send
```
Request content:
{
    APIKEY: "the api key",
    PRODUCTION: {
                    "uuid1": 6.3,
                    "uuid2": 14.2,
                    ...
                }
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