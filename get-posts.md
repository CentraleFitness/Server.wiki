URL: POST: /get/posts
````
Request content:
{
    TOKEN: "the token",
    TARGERID: "the target id", //will be usable either for sport center's posts and user's posts
    START: 12, //start from the 12th event
    END: 10 //get 10 events from the START (12->22 here)
}

Response content:
{
    STATUS: "the status code",
    POSTS: ["postid1", "postid2", ...]
}
````