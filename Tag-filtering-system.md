The TFS (tag filtering system, aka not an actual acronym I'm going to use) is one of the more desired features of the program (in my opinion), which contains massive control over what can and can't get saved. The tag filtering system uses the `DanBooru` style of tagging, so all tags that have spaces will require `underscores_between_words`. All providers that allow tags with spaces must conform to this style, by replacing spaces with underscores.

# File Designation
The file designation is a term used by aphrodite to determine if a file has been filtered out by a specific filter. The following are known file designations:

Clean  
Graylisted  
Blacklisted  
BlackGraylisted  
Never Download  
Undesired

## Clean
The files with this designation are not filtered out of the main download path the user selects.

## Graylist
The files with this designation are filtered out of the main download path. Enabling or disabling downloading graylisted files is globally controlled.

If a pool download has `merge graylisted pages` enabled, any files with the graylisted designation will not be filtered out into the designation folder.

If the download is an image download, it will always be filtered out into the graylisted folder.

## Blacklist
The files with this designation are filtered out of the main download path. Enabling or disabling downloading blacklisted files is individually enabled via the `tags` and `pools` settings.

If a pool download has `merge blacklisted pages` enabled, any files with the blacklisted designation will not be filtered out into the designation folder.

If the download is an image download, it will always be filtered out into the blacklisted folder.

## BlackGraylisted
The files with this designation are caught by both the graylist and the blacklist, and are therefore filtered out of the blacklist download path.

If a pool has both `merge graylisted pages` and `merge blacklisted pages` enabled, any files with the blackgraylisted designation will not be filtered out into the designation folder.

If the download is an image download, it will always be filtered out into the blackgraylisted folder.

## Never Download
The files with this designation are never downloaded.

Pools have an option to download never download pages, but they will always be separated out into the never-download folder.

Images will always download any files that are designated as never-download, and will always be separated out into the never-download folder.

## Undesired tags
The undesired tags list was added as a makeshift filter for scanning `artist` tags. Currently, e621 has tags that are not artist tags, such as `sound_warning`, that will appear in the `artists` tag list when it could be its own category, or even in the meta list. This list does not do any filtering for the file itself, unless an option to separate the file into the artists folder is an enabled option.

Hardcoded undesired tags are written into the program:

* `ai_generated`
* `ai_generated_audio`
* `avoid_posting`
* `conditional_dnp`
* `sound_warning`
* `third-party_edit`
* `unknown_artist_signature`

Additionally, see the *schemas* page for information about the artist schema key.

## Default filtered tags
The following tags are automatically added to the `NeverDownload` filter upon first startup so people won't complain:

`gore`, `guro`, `scat`, `poop`, `watersports`, `peeing`, `young`, `shota`, `loli`, `toddler`, `baby`, `diaper`, `vore`

# Tagging style
As noted above, the tag filter system uses the `DanBooru` style of tagging, which `use_underscores` instead of spaces between words. Philomena boorus support having spaces, with individual tagging having a comma between words. It is up to the provider developer to account for this, by replacing underscores with spaces.

# Absolute tags
`absolute` tags are tags that are "as_is", and only need a basic comparer for determining if the tag is filtered. They are hash-based to speed up tag matching considerably. Large tag filter lists _may_ impact performance, but I have not found evidence of that yet.

# Regex tags
`Regex` tags are tags that support regular expression scanning. There are 2 ways to mark a tag as a regex tag:

## Standard booru wildcard
The standard booru wildcard includes `*` as a character anywhere within the tag. By the standard, this character is designated as a "anything here", and it is known by aphrodite as a regular expression tag.

Some extended options for the standard wildcard can be applied:

* `(...)` -> Optionally matches the character or word within the parenthesis.
* `?` -> Wildcard matches one character.
* `#` -> Wildcard matches a number.

You can add the optional quantifier to any other quantifier, for example, `(#_)tree(s)` will match `3_trees`, `1_tree`, and `384539_trees`, but not `tree`.

These tags automatically add the `^` and `$` metacharacters for start and end position for a tag.

You can also escape any quantifiers with a backslash `\` char.

## Absolute regex tag
To define a regular expression tag, you must start the tag with `@{` and end it with `}`.

An example would be `@{([0-9]+_)?eye(s)?}`, which would be a regular expression to match the following tags: `1_eye`, `2_eyes`, `eye`, and `84734294_eye`.

You must specify your own quantifiers and regular expression metacharacters.

# Tag filtering form
The tag filtering form is quite straight forward. Each filter has an option to sort,  with a drop-down showing a menu with extra options.

Near the top of each list is a label of lines with the forms' tags. When hovering over the label, it will show a pop-up with active filter information (not the forms tags, if they have been modified).

Below each list is the `sort` button, which will sort the tags list alphabetically.

The drop-down for the sort button includes more options for that specific list:
## Import  
Imports tags into the list, with two distinct options for importing:

### Insert
Appends tags from an existing tag filter file or text file.

### Overwrite
Overwrites the entire tag filter with data from an existing tag filter file or text file.

## Export  
Exports the tag filter as a tag filter file (formatted for this application) or a standard text file with each tag separated with a new line.

## Reset  
Resets the tag filter list, by removing all tags.

# Arguments
Tag filters that get modified through an argument while a instance of aphrodite is running will **not** update the filter used by that instance. Be sure to restart the application to re-apply the tags.

# Tag scanner (posts filtered tags checker)
This function is available for any participating providers that implement a ITagScannerProvider instance. The provider is only tasked with returning a tag array with all the tags available on the post, and aphrodite will scan it and display the filtered tags in their respective filter list. It is very useful for people with large filtered tag lists.

For more information about implementing, check the [Providers & Plugins](https://github.com/murrty/aphrodite/wiki/Providers-&-Plugins#itagscannerprovider) page.
***
_The tag filtering system outlined here is information about the system on version 3.0.0 and above._