_Feel free to test this with the demo site at demo.blublog.info like this https://demo.blublog.info/blublog/post/Creating-posts_

# Categories

To get a category you need to make a call to **https://example.com/blublog/category/category-slug**

Here is example output:
```
{
    "data": {
        "slug": "blublog",
        "title": "BLUblog",
        "descr": "All about BLUblog",
        "colorcode": "rgb(33,157,252);",
        "img": null
    },
    "posts": [
        {
            "slug": "Creating-posts",
            "url": "https://demo.blublog.info/blog/posts/Creating-posts",
            "title": "Creating posts",
            "content": "<p>Post can be public...",
            "excerpt": null,
            "created_at": "2020-08-08T09:31:52.000000Z",
            "img": "6-post-create.jpg",
            "rating": 5,
            "votes": 1,
            "likes": null,
            "dislikes": null,
            "img_url": "https://demo.blublog.info/blublog-uploads/posts/6-post-create.jpg",
            "thumb_url": "https://demo.blublog.info/blublog-uploads/posts/thumbnail_6-post-create.jpg",
            "author_url": "https://demo.blublog.info/blog/author/Blublog",
            "author_name": "Blublog",
            "date": "08.08.2020",
            "views": 1,
            "comments": 0
        },
        {
            "slug": "Admin-Panel",
            "url": "https://demo.blublog.info/blog/posts/Admin-Panel",
            "title": "Admin Panel",
            "content": "<p>There are...",
            "excerpt": null,
            "created_at": "2020-08-08T09:12:02.000000Z",
            "img": "4-admin-panel-index.jpg",
            "rating": 0,
            "votes": 0,
            "likes": null,
            "dislikes": null,
            "img_url": "https://demo.blublog.info/blublog-uploads/posts/4-admin-panel-index.jpg",
            "thumb_url": "https://demo.blublog.info/blublog-uploads/posts/thumbnail_4-admin-panel-index.jpg",
            "author_url": "https://demo.blublog.info/blog/author/Blublog",
            "author_name": "Blublog",
            "date": "08.08.2020",
            "views": 1,
            "comments": 0
        },
        {
            "slug": "Comments-2003",
            "url": "https://demo.blublog.info/blog/posts/Comments-2003",
            "title": "Comments",
            "content": "To add...",
            "excerpt": null,
            "created_at": "2020-08-08T09:01:31.000000Z",
            "img": "3-comments.jpg",
            "rating": 4,
            "votes": 1,
            "likes": null,
            "dislikes": null,
            "img_url": "https://demo.blublog.info/blublog-uploads/posts/3-comments.jpg",
            "thumb_url": "https://demo.blublog.info/blublog-uploads/posts/thumbnail_3-comments.jpg",
            "author_url": "https://demo.blublog.info/blog/author/Blublog",
            "author_name": "Blublog",
            "date": "08.08.2020",
            "views": 2,
            "comments": 0
        },
        {
            "slug": "User-Permissions-2942",
            "url": "https://demo.blublog.info/blog/posts/User-Permissions-2942",
            "title": "User Permissions",
            "content": "...",
            "excerpt": null,
            "created_at": "2020-08-08T08:48:42.000000Z",
            "img": "2-user-roles-panel.jpg",
            "rating": 0,
            "votes": 0,
            "likes": null,
            "dislikes": null,
            "img_url": "https://demo.blublog.info/blublog-uploads/posts/2-user-roles-panel.jpg",
            "thumb_url": "https://demo.blublog.info/blublog-uploads/posts/thumbnail_2-user-roles-panel.jpg",
            "author_url": "https://demo.blublog.info/blog/author/Blublog",
            "author_name": "Blublog",
            "date": "08.08.2020",
            "views": 1,
            "comments": 0
        },
        {
            "slug": "Welcome-to-BLUblog",
            "url": "https://demo.blublog.info/blog/posts/Welcome-to-BLUblog",
            "title": "Welcome to BLUblog!",
            "content": "Thanks for instaling BLUblog!...",
            "excerpt": null,
            "created_at": "2020-08-08T08:29:15.000000Z",
            "img": "no-img.png",
            "rating": 0,
            "votes": 0,
            "likes": null,
            "dislikes": null,
            "img_url": "https://demo.blublog.info/blublog-uploads/posts/no-img.png",
            "thumb_url": "https://demo.blublog.info/blublog-uploads/posts/thumbnail_no-img.png",
            "author_url": "https://demo.blublog.info/blog/author/Blublog",
            "author_name": "Blublog",
            "date": "08.08.2020",
            "views": 2,
            "comments": 2
        }
    ]
}
```
# Tags
To get a post you need to make a call to **https://example.com/blublog/tag/tag-slug**

Here is example output:
```
{
    "data": {
        "slug": "posts",
        "title": "posts",
        "descr": null,
        "number_of_posts": 1
    },
    "posts": [
        {
            "slug": "Creating-posts",
            "url": "https://demo.blublog.info/blog/posts/Creating-posts",
            "title": "Creating posts",
            "content": "<p>Post can be...",
            "excerpt": null,
            "created_at": "22-08-2020 07:49",
            "img": "6-post-create.jpg",
            "rating": 5,
            "votes": 1,
            "likes": null,
            "dislikes": null,
            "img_url": "https://demo.blublog.info/blublog-uploads/posts/6-post-create.jpg",
            "thumb_url": "https://demo.blublog.info/blublog-uploads/posts/thumbnail_6-post-create.jpg",
            "author_url": "https://demo.blublog.info/blog/author/Blublog",
            "author_name": "Blublog",
            "date": "08.08.2020",
            "views": 1,
            "comments": 0
        }
    ]
}
```

# Posts

To get a post you need to make a call to **https://example.com/blublog/post/post-slug**

Here is example output:

```
{
    "data": {
        "slug": "Creating-posts",
        "url": "https://demo.blublog.info/blog/posts/Creating-posts",
        "title": "Creating posts",
        "content": "<p>Post can be public, private or draft...</p>",
        "excerpt": null,
        "created_at": "22-08-2020 07:49",
        "img": "6-post-create.jpg",
        "rating": 5,
        "votes": 1,
        "likes": 1,
        "dislikes": 0,
        "img_url": "https://demo.blublog.info/blublog-uploads/posts/6-post-create.jpg",
        "thumb_url": "https://demo.blublog.info/blublog-uploads/posts/thumbnail_6-post-create.jpg",
        "author_url": "https://demo.blublog.info/blog/author/Blublog",
        "author_name": "Blublog",
        "date": "08.08.2020",
        "views": 91,
        "comments": 0
    },
    "on_this_topic": [
        {
            "slug": "Creating-posts-for-second",
            "url": "https://demo.blublog.info/blog/posts/Creating-posts-for-second",
            "title": "Creating-posts-for-second",
            "descr": "Creating-posts-for-second",
            "created_at": "22-08-2020 07:49",
            "img": "6-post-create.jpg",
            "rating": 0,
            "votes": 0,
            "img_url": "https://demo.blublog.info/blublog-uploads/posts/6-post-create.jpg",
            "author_url": "https://demo.blublog.info/blog/author/Blublog",
            "author_name": "Blublog",
            "date": "27.02.2020",
            "views": 83,
            "comments": 0
        }
    ],
    "categories": [
        {
            "slug": "blublog",
            "title": "BLUblog",
            "descr": "All about BLUblog",
            "colorcode": "rgb(33,157,252);",
            "img": null
        }
    ],
    "tags": [
        {
            "slug": "posts",
            "title": "posts",
            "descr": null,
            "number_of_posts": 1
        }
    ]
}
```
If the address is wrong you will get 404 with no message.

## Similar posts
To get a post you need to make a call to **https://example.com/blublog/post/post-slug/similar-posts**

Here is example output:
```
{
    "data": [
        {
       "slug": "Creating-posts",
        "url": "https://demo.blublog.info/blog/posts/Creating-posts",
        "title": "Creating posts",
        "content": "<p>Post can be public, private or draft...</p>",
        "excerpt": null,
        "created_at": "22-08-2020 07:49",
        "img": "6-post-create.jpg",
        "rating": 5,
        "votes": 1,
        "likes": 1,
        "dislikes": 0,
        "img_url": "https://demo.blublog.info/blublog-uploads/posts/6-post-create.jpg",
        "thumb_url": "https://demo.blublog.info/blublog-uploads/posts/thumbnail_6-post-create.jpg",
        "author_url": "https://demo.blublog.info/blog/author/Blublog",
        "author_name": "Blublog",
        "date": "08.08.2020",
        "views": 91,
        "comments": 0
        },
        {
       "slug": "Creating-posts",
        "url": "https://demo.blublog.info/blog/posts/Creating-posts",
        "title": "Creating posts",
        "content": "<p>Post can be public, private or draft...</p>",
        "excerpt": null,
        "created_at": "22-08-2020 07:49",
        "img": "6-post-create.jpg",
        "rating": 5,
        "votes": 1,
        "likes": 1,
        "dislikes": 0,
        "img_url": "https://demo.blublog.info/blublog-uploads/posts/6-post-create.jpg",
        "thumb_url": "https://demo.blublog.info/blublog-uploads/posts/thumbnail_6-post-create.jpg",
        "author_url": "https://demo.blublog.info/blog/author/Blublog",
        "author_name": "Blublog",
        "date": "08.08.2020",
        "views": 91,
        "comments": 0
        }
    ]
}
```
## Post comments

To get comments for a post you need to make a call to **https://example.com/blublog/post/post-slug/comments**

Here is example output:
```
{
    "data": [
        {
            "name": "Testov",
            "body": "This is test comment",
            "pinned": 0,
            "author": 0,
            "id": null,
            "replies": [
                {
                    "name": "Author",
                    "body": "Lol this is test reply then!",
                    "pinned": 0,
                    "author": 1,
                    "id": null,
                    "replies": []
                }
            ]
        }
    ]
}
```