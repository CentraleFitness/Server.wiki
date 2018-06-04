URL: POST: /get/sportsessionstats
````
Request content:
{
    TOKEN: "the token",
    SESSIONID: "the session id"
}

Response content:
{
    STATUS: "the status code",
    TYPE: "the machine type",
    DATE: "the session date",
    DURATION: 15 //minutes
}
````