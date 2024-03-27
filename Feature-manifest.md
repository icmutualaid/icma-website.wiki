# Features

## For server administrators

### Command-line interface (CLI)

#### `init-db`: creates (or destroys and recreates) the blog database

Usage: `init-db`

Run once during installation to set up the `blog.sqlite` database. Run again to fuck up your whole day. Hope you took a backup!

**This will destroy all blog posts and blog admins!**

> ##### Technical
> 
> Implemented in `blog/db.py`, covered in `tests/test_db.py`

***

#### `create-user`: creates a blog admin user

Usage: `create-user [username] [password]`

> ##### Technical
> 
> Implemented in `blog/auth.py`, covered in `tests/test_auth.py`
> 
> Blog users are stored in the `instances/blog.sqlite:user` table.
> 
> Passwords are hashed. That's the only part of authentication that we aren't doing wrong.

***

## For blog admins

These features require you to be logged in. You can log in or out with the `Log In` or `Log Out` button on the right side of the page header.

***

### Manage your account (not supported)

You can't. Your blog admin account must be created by someone with access to the server's command-line interface (CLI).

See: [`create-user`](#create-user-creates-a-blog-admin-user)

***

### Create, edit, and delete blog posts

To open the new post interface, click the `New` button on the main page.

To open a post's edit interface, click the `Edit` button next to a post on the main page. You can only update your own posts.

To delete a post, navigate to the edit interface and click the `Delete` button.

The post editor allows you to add images to posts. This works, but there is currently no way to upload images. You must upload them somewhere else and hotlink them. Hotlinking is punk anyway.

> #### Technical
> 
> Implemented in `blog/blog.py`, covered in `tests/test_blog.py`
> 
> Blog posts are stored in the `instances/blog.sqlite:post` table.
> 
> The create and update forms both use CKEditor.
> 
> An allowlist of HTML tags is hardcoded in `blog/blog.py`. If a post draws sanitized HTML, it's because it used a tag that isn't allowlisted.