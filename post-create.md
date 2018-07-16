URL: POST: /post-create
````
Request content:
{
    TOKEN: "the token",
    POSTTYPE: "the post type",
    POSTICON: "the post icon, base 64",
    POSTCONTENT: "the post content"
}

Response content:
{
    STATUS: "the status code",
    POSTID: "the post id"
}
````