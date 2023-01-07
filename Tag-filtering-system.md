The TFS (tag filtering system, aka not an actual acronym I'm going to use) is one of the more desired features of the program (in my opinion), which contains massive control over what can and can't get saved. The tag filtering system uses the `DanBooru` style of tagging, so all tags that have spaces will require `underscores_between_words`. All providers that allow tags with spaces must conform to this style, by replacing spaces with underscores.

# File Designation
The file designation is a term used by aphrodite to determine if a file has been filtered out by a specific filter. The following are known file designations:

Clean (Not filtered)  
Graylisted (Light filter)  
Blacklisted (Moderate filter)  
BlackGraylisted (Heavy filter)  
Never Download (Extreme filter)  
Undesired (Not filtered, see below)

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

* `avoid_posting`
* `conditional_dnp`
* `sound_warning`
* `unknown_artist_signature`

Additionally, see the *schemas* page for information about the artist schema key.

# Tagging style
As noted above, the tag filter system uses the `DanBooru` style of tagging, which `use_underscores` instead of spaces between words. Philomena boorus support having spaces, with individual tagging having a comma between words. It is up to the provider developer to account for this, by replacing underscores with spaces.

# Absolute tags
`absolute` tags are tags that are "as_is", and only need a basic comparer for determining if the tag is filtered. They are hash-based to speed up tag matching considerably. Large tag filter lists _may_ impact performance, but I have not found evidence of that yet.

# Regex tags
`regex` tags are tag that are special built for comparing a tag that may match a pattern that the quantifiers of that tag represent. They are more flexible than absolute tags and uses Regular Expression (hence "regex") to scan tags. Due to the slower nature of Regular Expression, the parsing time will likely be impacted when `regex` tags are being checked.

Each tags will be tested before being enabled to ensure that they work. If they do not pass a basic regex test, they will not be loaded and you'll be presented with an exception window.

|quantifier|effect|
|-|-|
`*`|Matches any character(s) of any length or nothing at all (0 - ∞)|
|`?`|Matches any character one time or nothing at all.|
|`(...)` \*|Optionally matches any string within the parenthesis. If no characters are in the parenthesis, this will not be included with the tag.|

_\*Regex tags with only the `()` quantifier will NOT automatically load into the wildcard list, due to danbooru tags supporting parenthesis.  
To mark wildcard tags with only that quantifier, add the only-parenthesis quantifier `!()` to the front of the tag._

If any characters that denote a regex are legitimate for the tag and NOT a wildcard, you can escape the quantifier by adding a backslash before the character `\*`.

## Using your own regex strings
You can use your own regular expression strings instead of using program-generated regular expression strings by adding a tilde `~` at the start of the tag. The program will not generate a regular expression string to generate and the program will use the data after the tilde as the regular expression.

## Example quantifiers
|example tag|status|
|-|-|
|`wildcard*`|valid regex tag, loaded as regex tag|
|`-wildcard*`|valid regex tag, not loaded|
|`tag*(_here)`|valid regex tag, loaded as regex tag|
|`tag_(here)`|invalid regex tag, loaded as absolute tag - the parenthesis quantifier doesn't have the flag|
|`!()tag_(here)`|valid regex tag, loaded as regex tag|
|`tag*_(here`|invalid regex tag, not loaded - the parenthesis quantifier is broken|
|`tag*_\(here`|valid regex tag, loaded as wildcard - the broken parenthesis quantifier is escaped|
|`!()tag_(here`|invalid regex tag, not loaded - the parenthesis quantifier is broken|
|`~tag.?here|valid regex tag, loaded as regex tag|
|`-~tag.?here|valid regex tag, not loaded|

Any broken regex tags will display a `InvalidRegexTagException` error due to the loading process checking each wildcard tag before being added to the generated filter.

# Disabling tags
Disabling tags is as simple as adding a hyphen `-` character to the start of the tag. The tag will still be within the main control hash set, but it will not be loaded; if it is a wildcard it will not be generated.

|tag|status|
|-|-|
|`this_tag_is_enabled`|The tag will be loaded.|
|`-this_tag_is_disabled`|The tag will not be loaded.|

This functionality is added for people who wish to download certain tags but contains a tag within one of the filter lists, that can then be re-enabled after that specific download finishes.

If a regex requires a specific prefix for the tag, the hyphen must still be at the front of the tag to disable it. It cannot be after the prefix, it has to be the first character of the tag. This applies to user-created regex strings as well, the hyphen must be before the tilde to disable that regex tag.

|regex tag|status|
|-|-|
|`(this)_regex_tag_is_enabled*`|The tag will be loaded and generated.|
|`-(this)_regex_tag_is_disabled*`|The tag will not be loaded nor generated.|
|`(-this)_regex_tag_is_enabled*`|The tag will be loaded and generated, notice the parenthesis quantifier before the hyphen.|
|`-!()(this)_regex_tag_is_disabled`|The tag will not be loaded and generated, notice the only-parenthesis quantifier after the hyphen.|
|`!()-(this)_regex_tag_is_enabled`|The tag will be loaded and generated, notice the only-parenthesis quantifier before the hyphen.|
|`~this.?regex_tag(?!-)_is_enabled|The tag will be loaded.|
|`-~this.?regex_tag(?!-)_is_disabled)`|The tag will not be loaded.|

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