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

Hard-coded undesired tags are written into the program:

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
The standard booru wildcard includes `*` as a character anywhere within the tag. By the standard, this character is designated as a "anything here", and it is known by aphrodite as a regular expression tag. The `*` character is required (currently) to determine if a tag is a booru wildcard. If you want to specify this kind of regex tag, add `{` to the start and `}` to the end of the tag.

Some extended options for the standard wildcard can be applied:

* `(...)` -> Optionally matches the character or word within the parenthesis.
* `?` -> Wildcard matches one character.
* `#` -> Wildcard matches a number.

You can add the optional quantifier to any other quantifier, for example, `(#_)tree(s)` will match `3_trees`, `1_tree`, and `384539_trees`, but not `tree`.

These tags automatically add the `^` and `$` meta-characters for start and end position for a tag.

You can also escape any quantifiers with a backslash `\` char.

## Custom regex tag
To define your own regular expression, you must start the tag with `@{` and end it with `}`.

An example would be `@{([0-9]+_)?eye(s)?}`, which would be a regular expression to match the following tags: `1_eye`, `2_eyes`, `eye`, and `84734294_eye`.

You must specify your own quantifiers and regular expression meta-characters.

# Conditional tags
These are tags that are conditionally triggered. It can include absolute tags AND wildcard tags. A tag is known by conditional if the tag line has a space ` ` in it. There are 3 types of conditional types, `Filter`, 'Filter-Once', `Unless`, and `Unless-once`. It also contains extended rating filtering for posts `Filter-Rating` and `Allow-Rating`, however, you cannot have filters for ratings only, since the per-download options for ratings would be redundant in that case.

If any tags contain condition keys used by the filter, you can append a '\' backslash before the key to escape it for the tag to be used as it is with the key. Backslashes do not need to be escaped, as it checks for the key after the backslash.

* Filter  
These are tags that have to be included in the tag list for it to be subject to filtering.

* Filter-Once  
These are tags that can appear one-or-more in the tag list for it to be subject to filtering. Tags that are in the `filter-once` condition must include a `~` tilde character before the tag. An example tag would be `~fox`.

* Unless  
These are tags that a tag list must have in order to not be filtered. If there are multiple `unless` tags, then they all must be present in order for the post to not be filtered. Tags that are in the `unless` condition must include the `-` hyphen, subtract, dash, or whatever you call it char before the tag. An example tag would be `-wolf`.

* Unless-Once  
These are tags that a tag list must have ONE instance of in order to not be filtered. If there are multiple `unless-once` tags, then any one of the tags may be present in order for the post to not be filtered. Tags that are in the `unless-once` condition must include both the `~` tilde char and the `-` hyphen char (in any order) before the tag. An example tag would be `-~bear` or `~-bear`.

* Filter-Rating
These are ratings that are not allowed to be present on the post, but the filter cannot only have rating conditions. This is additive, as in, multiple ratings can be filtered out of a single conditional tag. You can use `explicit`, `mature`, `questionable`, `suggestive`, and `safe` as valid keys. An example would be `rating:e`, `rating:explicit`, `rating:q`. This is mutually exclusive with `Allowed-Rating`, as in, you can only have one or the other.

* Allowed-Rating
These are ratings that the post must have to not be filtered, but the filter cannot only have rating conditions. Like `Filter-Rating`, this is additive. You can use `explicit`, `mature`, `questionable`, `suggestive`, and `safe` as valid keys. An example would be `-rating:s`, `-rating:safe`. This is mutually exclusive with `Filter-Rating`, as in, you can only have one or the other.

A few examples are:

* `fox wolf`  
Posts with the `fox` and `wolf` tags will be filtered.  

* `fox wolf -tiger`  
Posts with the tags `fox` and `wolf` will be filtered, unless the post also contains the `tiger` tag.  

* `fox wolf -~tiger ~-bear`  
Posts with the tags `fox` and `wolf` will be filtered, unless the post also contains either `tiger` or `bear` tags.  

* `fox wolf -tiger -bear`  
Posts with the tags `fox` and `wolf` will be filtered, unless the post also contains the `tiger` and `bear` tags.  

* `fox wolf -tiger ~-bear -~deer`  
Posts with the tags `fox` and `wolf` will be filtered, unless the post also contains the `tiger` tag, and contains either `bear` or `deer` tags.  

* `fox wolf ~tiger ~bear`  
Posts with the tags `fox` and `wolf` will be filtered if the post also contains either `tiger` or `bear`.  

* `fox wolf ~tiger ~bear -lion -otter`  
Posts with the tags `fox` and `wolf` and either `tiger` or `bear` will be filtered, unless the post also contains the `lion` tag and `otter` tag.
  
* `fox wolf ~tiger ~bear -lion -otter -~panda -~mouse`  
Posts with the tags `fox` and `wolf` and either `tiger` or `bear` will be filtered, unless the post also contains the `lion` and `otter` tags and contains either the `panda` or `mouse` tags as well.

* `fox wolf rating:s`  
Posts with the tags `fox` and `wolf` will be filtered if the post has a `safe` rating.

* `fox wolf -rating:e`  
Posts with the tags `fox` and `wolf` will be filtered unless the post has an `explicit` rating.

# Global and provider-specific tag filters
The filtering system includes options to filter out tags globally or per-provider.

When you filter out a tag globally, it will apply to any download that makes use of the tag filter.

When you filter out a tag per-provider, only the tag will be filtered when downloading anything using that provider.

All filters are at the mercy of the dynamic tag filter, though.

# Dynamic tag filtering
Dynamic tag filtering allows a download to include additional tags to/exclude tags from the graylist, blacklist, and never download list. This basically allows you to have a dynamic filter for the download(s) you include the dynamic tag filter with.

You can enable dynamic tag filtering for `tag` and `pool` downloads (and other non-booru downloaders included with aphrodite that support tagging). When you enable `dynamic filter` for a download, it will show a simple filter form to allow you to include and exclude tags. After you begin the download, the `dynamic filter` option will revert back to `off`. The dynamic filter will only apply for that download.

When you include tags to a download, it will add those tags to filter scanning.

When you exclude tags from a download, it will ignore the tags if they have been caught by the filter the tag is excluded from. The tag must be present in either the global filter or provider filter for this to take any effect.

(Note: regular expressions and absolute tags may clash in this regard)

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
This function is available for any participating providers that implement a `ITagScannerProvider` instance. The provider is only tasked with returning a tag array with all the tags available on the post, and aphrodite will scan it and display the filtered tags in their respective filter list. It is very useful for people with large filtered tag lists.

For more information about implementing, check the [Providers & Plugins](https://github.com/murrty/aphrodite/wiki/Providers-&-Plugins#itagscannerprovider) page.
***
_The tag filtering system outlined here is information about the system on version 3.0.0 and above._