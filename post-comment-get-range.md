URL: POST: /post-comment-get-range
````
Request content:
{
    TOKEN: "the token",
    POSTID: "the post id",
    START: 15,
    RANGE: 10
}

Response content:
{
    STATUS: "the status code"
    COMMENTS: [{COMMENTID: "the commen id", COMMENTCONTENT: "the comment content"}, ...]
}
````