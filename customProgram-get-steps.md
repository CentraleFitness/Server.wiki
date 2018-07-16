URL: POST: /customProgram-get-steps
````
Request content:
{
    TOKEN: "the token",
    CUSTOMPROGRAMID: "the custom program id"
}

Response content:
{
    STATUS: "the status code",
    STEPS: [{LOGO: "the base64 logo", NAME: "the name", DURATION: 120, NEEDAUTH: true/false}, ...]
}
````