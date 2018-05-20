URL: POST: /get/events
````
Request content:
{
    TOKEN: "the token",
    ISREG: false, //if true, will return for each event if the user is registered
    START: 12, //start from the 12th event
    END: 10 //get 10 events from the START (12->22 here)
}

Response content:
{
    STATUS: "the status code",
    EVENTS: [["eventName1", "eventId1", true], ["eventName2", "eventId2", false], ...]
}
````