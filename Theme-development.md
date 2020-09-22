Creating your own desing/theme for BLUblog is easy. 

Basically, put your theme files (blade.php) in here (that’s your Laravel app):

`\resources\views\vendor\blublog\your_theme_name`

and from settings page change theme field from "blublog" to "your_theme_name".

* **If your theme do not have some view, BLUblog will use the default theme. If for some reason default theme is missing or corrupt, BLUblog will throw BlublogViewNotFound Exception with custom error page and info.**

Default theme is in

`\resources\views\vendor\blublog\blublog`

You can edit it.

## Adding code

Your theme need to run some code for some functionality? No problem. Just create file with the name “code.php” in main folder of your theme like this:

`\resources\views\vendor\blublog\your_theme_name\code.php`

This code will run in construct function, so it will be available for all pages and could be a problem with using some things, because there are not loaded yet.

### Example

Want to get content of one specific post in all pages (for sidebar for example).
You need to add this in code.php file:

`<?php`

`use Blublog\Blublog\Models\Post;`

`$post = Post::find(2);`

`View::share('post_content', $post->content );`

`?>`

This will get post content of the post with id=2 and will share it will all pages. You can put “{{$post_content}}” in every file of your theme.

Your site is mainly on javascript and you want to make your BLUblog theme with the help of build in API, but something is missing or broken?
You can extend build in API.  Just create file with the name “api.php” like this:
\resources\views\vendor\blublog\your_theme_name\api.php
You can overwrite current API calls. For more info look at the API section.
