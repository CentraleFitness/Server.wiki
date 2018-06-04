URL: POST: /get/sportsessions
````
Request content:
{
    TOKEN: "the token",
    START: 12, //start from the 12th sessions
    END: 10 //get 10 sessions from the START (12->22 here)
}

Response content:
{
    STATUS: "the status code",
    SESSIONID: [sessionsid1, sessionid2, ...]
}
````