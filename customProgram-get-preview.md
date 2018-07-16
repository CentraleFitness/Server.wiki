URL: POST: /customProgram-get-preview
````
Request content:
{
    TOKEN: "the token",
    CUSTOMPROGRAMID: "the custom program id"
}

Response content:
{
    STATUS: "the status code",
    LOGO: "the base64 logo",
    NOTE: 15,
    DURATION: 17,
    CREATOR: "the creator name",
    NBSTEPS: 10
}
````