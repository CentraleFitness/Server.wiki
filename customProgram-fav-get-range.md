URL: POST: /customProgram-fav-get-range
````
Request content:
{
    TOKEN: "the token"
}

Response content:
{
    STATUS: "the status code",
    CUSTOMPROGRAMS: [{CUSTOMPROGRAMID: "the id", NAME: "the name", FAVORITE: true/false}, ...]
}
````