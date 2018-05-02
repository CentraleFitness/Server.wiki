URL: POST: /get/postcontent
````
Request content:
{
    TOKEN: "the token",
    POSTID: "the post id"
}

Response content:
{
    STATUS: "the status code",
    POSTTYPE: "the type of the post",
    POSTICON: "the poster's picture", //base 64 image
    POSTDATE: "the post creation date",
    POSTCONTENT: "the post content"
}
````