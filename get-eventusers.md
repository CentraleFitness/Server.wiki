URL: POST: /get/eventusers
````
Request content:
{
    TOKEN: "the token",
    EVENTID: "the event id"
}

Response content:
{
    STATUS: "the status code",
    EVENTUSERS: ["user1", "user2", ...]
}
````