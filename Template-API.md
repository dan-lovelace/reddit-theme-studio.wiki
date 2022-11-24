A number of data are available in the templates themselves and more will be
added as the extension is built out. Refer to the `types` package for more
details.

## `config`

The current page's configuration

- `hostname` - The page's hostname such as `reddit.com` or `old.reddit.com`.
- `mode` - The user's view mode. Can be `legacy` or `redesign`. The HTML root
  element is assigned a class name with the mode so you can split styles between
  each.
- `view` - The page currently displayed. Only supports `comments` and
  `subreddit` for now.

## `data`

Data currently loaded from the JSON API. Varies between view.

### Subreddit

- `after` - Hash to the next page
- `before` - Hash to the previous page
- `children` - A list of post objects
- `children[i].data` - Data associated with the given post
- `children[i].data.author` - Post author
- `children[i].data.created_utc` - Post creation time in UTC format
- `children[i].data.downs` - Number of downvotes
- `children[i].data.media.reddit_video?.fallback_url` - [optional] URL to preview video
- `children[i].data.num_comments` - Number of comments
- `children[i].data.permalink` - Post pathname
- `children[i].data.preview?.images.source.url` - [optional] URL to preview image
- `children[i].data.subreddit` - Post's subreddit name
- `children[i].data.subreddit_name_prefixed` - Post's subreddit name with prefix
- `children[i].data.thumbnail` - Image thumbnail source
- `children[i].data.title` - Post title
- `children[i].data.ups` - Number of upvotes
- `children[i].data.url` - Post URL
- `dist` - The number of posts returned
- `limit` - The number of posts to display
- `nextUrl` - URL to the next page
- `page` - Page number
- `prevUrl` - URL to the previous page

### Comments

#### `post`

_All fields from [Subreddit data](#subreddit) excluding pagination_

#### `comments`

- `after` - Hash to the next page
- `before` - Hash to the previous page
- `children` - A list of comment objects
- `children[i].data` - Data associated with the given comment
- `children[i].data.author` - Comment author
- `children[i].data.body` - Comment body
- `children[i].data.body_html` - Raw body HTML (use `inject` helper to render)
- `children[i].data.created_utc` - Comment creation time in UTC format
- `children[i].data.id` - Comment ID (useful for anchoring between comments)
- `children[i].data.replies` - Comment replies that take the same shape as
  comments
- `children[i].data.ups` - Number of upvotes
- `dist` - The number of comments

## `logo`

Reddit logo variations

- `color` - Default logo
- `white` - Flat white logo

## `subreddits`

A list of subreddit objects with the following properties

- `to` - Subreddit URL
- `text` - Subreddit name

## Handlebars helpers

- `add` - Adds two numbers
  - Usage: `{{add 1 2}}`
- `capitalize` - Capitalizes the first letter of a string
  - Usage: `{{capitalize title}}`
- `ifeq` - Compares two values for equality
  - Usage: `{{#ifeq 1 1}}Is equal{{else}}Is not equal{{/if}}`
- `ifnotend` - Determines whether a given index is at the end of a list. Helpful
  for inserting dividers between elements.
  - Usage: `{{#ifnotend @index subreddits.length}}|{{/ifnotend}}`
- `ifnoteq` - Compares two values for inequality
  - Usage: `{{#ifnoteq 1 2}}Is not equal{{else}}Is equal{{/ifnoteq}}`
- `inject` - Compiles raw HTML using Handlebars
  - Usage: `{{inject data.body_html}}`
- `prettyDate` - Converts a UTC date to humanized form (i.e. `6 hours ago`)
  - Usage: `{{prettyDate created_utc}}`
- `times` - Multiplies two values
  - Usage: `{{times 1 2}}`
- `truncate` - Shortens a given string with ellipsis
  - Usage: `{{truncate url}}`