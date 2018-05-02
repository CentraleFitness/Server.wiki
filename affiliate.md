URL: POST: /affiliate
```
Request content:
{
    TOKEN: "the token",
    AFFILIATIONTOKEN: "the temporary affiliation token" // !! currently, send fitness_center_id !!
}

Response content:
{
    STATUS: "the status code",
    SPORTCENTERID: "the sport center's id"
}
```