To add build in comments, you need this line in your theme:

`@include('blublog::comments._comments')`

You should check if the post have comments before that. If you need to make custom look for comments, you can find the files in srt/views/_comments in BLUblog package.

* Comments use polymorphic relationship. You can use them for other model in your app or extension.

## Settings
There are these options:

- Approve Comments From Users With Approved Comments

If there is approved comment with the same IP address as the user, the new comment will be auto approved and shown.

- Max Unaproved Comments

If it's set to 5, user can submit 4 comments and with submission of 5th comment will get a warning not to add more.

If try to add 6th comment, there will be a final warning error. On next attempt within a hour or two, BLUblog will ban the IP address from commenting. If the next atempt for adding is later, there will be a final warning error again.

- Disable Comments Modul

If you use other service for comments and do not want to use build in implementation, disable comment functionality of BLUblog from here.

- Harsh Anti Spam Mode

Refuse comments that seems to be from bots. It's too experimental for production.

- Comment Ask Question

If you want users to answer a question (antispam) before submitting comment. **Need to be supported by the theme.** Default BLUblog theme do not have option for that.

- Comment Spam Question

Question. Max. 250 characters.

- Comment Spam Question Answer

Answer to the question. Max. 250 characters.