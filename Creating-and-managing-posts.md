Post can be public, private or draft.
* Private posts are seen only from post author.
* Drafts are seen by all users with access to the panel.

If you edit blade file you can add other types.

## What’s  Main tag ?
It’s supposed to be used to show posts closely connected to the topic of the post.

When creating/editing post in "Main tag" section you can search for tag and select it to be main. Then you will get latest 4 posts with that tag. You can change posts number in settings page on “Number Main Tag Posts”.

In theme file you can access them like this:

`@foreach ( $post->maintag_posts as $tag_post)`

`<h5><a href="{{$tag_post->slug_url}}">{{$tag_post->title}}</a></h5>`

`@endforeach`

This will just print the title of all posts in the main tag.

## Uploading post thumbnail
If you click on "Upload Post Image", this will show up:

![post create image modal](https://demo.blublog.info/blublog-uploads/posts/5/4812post-create-img-modal.jpg)

You choose image from already uploaded posts images or upload new. **You can only choose images that are uploaded for other post thumbnail.** You can not use image uploaded from File section or with the method below.

## Adding images
You can add images to your post if you click on "upload image" above text editor:
* If user do not have permission to upload files, this will not work and won't be shown when creating posts.

![](https://demo.blublog.info/blublog-uploads/posts/5/7300post-create-upload-img-modal.jpg)

Here you can upload images and get link below to use it in your post. The option for converting image will convert it to the big size image that you can edit in settings page.

## What’s  Headlight?
It’s unused by default. It can be whatever you want. Quote, post notice or something else. You can show it like this:
`{{ $post→headlight }}`

## Changing post date

You can publish post with date you choose.

When creating/editing post you can find today's date in format like this day/month/year. If you click on it, a calendar will pop up.

![](https://demo.blublog.info/blublog-uploads/posts/5/9667post-create-calendar.jpg)

You can choose you date from the calendar or just type the date manually.