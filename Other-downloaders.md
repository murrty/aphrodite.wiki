Aphrodite supports a few extra downloaders. If extra details are available, they'll be provided.

# InkBunny
GUID `00000000-0000-0000-0000000000000001`

Supports downloading for:

* Search (Keywords, Artists gallery, Users favorites)
* Pool
* Single submission

# Imgur
Supports downloading for:

* Albums

# Kemono / Coomer
Dual provider for kemono and coomer.

Supports downloading for:

* User
* User post

# Mastodon
Catch-all provider for mastodon instances.

When downloading from a mastodon instance, you will need to specify a user AND an instance, formatted similar to an email (such as `user@example.com`, where `user` is the username and `example.com` is the mastodon instance.`). If multiple accounts are found with that username, it will prompt you to select an account.

You can also specify an 'absolute' account (in which the username given is as-is, and no prompt may occur) by prefixing the username with the at-sign `@` (such as, `@user@example.com` -- it will only look for an account with the username `user` on the mastodon instance `example.com`). If the account username is wrong, it will not prompt you for an account and it will display an error.

You may be required to supply an authentication key. You can generate one from that instance using your own account. Authentication keys will be encrypted and saved to the ini file so they may be re-used with the same instance if downloading is done on that instance once again.

Supports downloading for:

* User
* User post

# Pixiv
GUID `00000000-0000-0000-0000000000000002`

When using the pixiv provider, you will be required to login before you may access the provider. You will be able to follow the onscreen prompt to login, since it is a bit long winded I won't go through how to login here, but it is [very similar to this](https://gist.github.com/ZipFile/c9ebedb224406f4f11845ab700124362) (it's just ran through aphrodite instead of python). The access token, refresh token, and expires time is very well ingrained within aphrodite, so it will refresh the access token if it expires within 1 minute or already expired. The tokens are encrypted and saved to the ini file so they may be re-used.

This program supports downloading (but not compiling) ugoira posts. The ugoira frames will be saved in a `zip` file, and the frame data will be saved in a `json` file alongside the `zip` file.

When downloading a users' gallery, you may be a little conflicted on how to approach it. You can either search for a username or a user id. If multiple accounts are found (and the username is not an absolute username), it will prompt you to select an account. If you wish to download using a users' id, you need to append an pound `#` character to the front of the user id.

You can also specify an 'absolute' account (in which the username given is as-is, and no prompt may occur) by prefixing the username with the at-sign `@` (such as, `@user` -- it will only look for an account with the username `user`). If the account username is wrong, it will not prompt you for an account and it will display an error.

Supports downloading for:

* Tag(s)
* Username / User ID
* Post