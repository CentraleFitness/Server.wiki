URL: POST: /customProgram-get-range
````
Request content:
{
    TOKEN: "the token",
    SPORTCENTERID: "",
    START:
    END:
    FILTERS: { 
                  FAVORITES="favorites"
                  NAME="name"
                  NOTE="note"
                  CREATOR="creator"
                  NBSTEPS="nbsteps"
                  DURATION="duration"
             } // ALL FILTERS ARE OPTIONAL
}

Response content:
{
    STATUS: "the status code",
    CUSTOMPROGRAMS: [["id", "name", isFavoriteBool], ...]
}
````