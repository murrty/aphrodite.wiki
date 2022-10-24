aphrodite supports a basic wishlisting system for wishlisting pools, for future download.

All pools added require a valid provider url (which will be checked), and an optional name. If no name is added to the pool wishlist, the default name `empty pool name` will be used.

Additionally, custom providers can have pools wishlisted with them. If a wishlisted pool that has a provider does not have an available provider, the pool will not be downloadable.

## Wishlist control
The wishlist has some options to control the pools within it.

* Add
Adds a pool to the wishlist. The dropdown has available pool providers.

* Update mode
Updates a selected pool in the wishlist. The URL and the Name are available to be updated.

* Find
Looks for a pool with a specified URL or Name, with URL taking priority.

* Download
Downloads the selected pool, if any selected and the provider for the pool is available.

* Remove
Removes a pool.

* Remove pool from wishlist on download
Removes the pool from the wishlist when it gets downloaded. This option is enabled/disabled when the form is created, based on the settings.

Much like the Tag Filter form, this form supports "apply", "save", and "revert/close". Apply and save will be enabled when the wishlist is modified, and if "revert" is used, it will undo any modifications. The wishlist is not actually saved to the file until apply or save are used.

There's not much else information required to understand the wishlist.