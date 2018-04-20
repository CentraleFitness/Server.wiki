URL: POST: /user/update/password
````
Request content:
{
    TOKEN: "the token",
    PASSWORD: "the current password",
    NEW_PASSWORD: "the new password"
}

Response content:
{
    STATUS: "the status code",
    TOKEN: "the new token"
}
````