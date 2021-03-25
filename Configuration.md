# get OAuth token

Get the token from the [slack app page](https://api.slack.com/apps)

You need the following scopes.

* identify
* channels:history
* groups:history
* im:history
* mpim:history
* channels:read
* files:read
* groups:read
* im:read
* mpim:read
* search:read
* users:read
* channels:write
* chat:write
* files:write
* groups:write

youtube video  
[![youtube](https://img.youtube.com/vi/z9PD7-UXSbA/0.jpg)](https://www.youtube.com/watch?v=z9PD7-UXSbA)

# add vimrc

Add the following configuration to ~/.vimrc

    syntax on
    let g:edit_slack_token = "xoxp-xxxxxxxxxx-xxxxxxxxxx-xxxxxxxxxx-xxxxxx"

    " if display unicode characters
    set fileencodings+=utf-8
    set encoding=utf-8

You can hide the URI of a thread by enabling syntax

![syntax-on](https://i.imgur.com/HKyCjaV.gif)

# Options

Items that can be set in vimrc

- g:edit_slack_token(required)
    - Set the oauth token
    - e.g.) `et g:edit_slack_token = $MY_SLACK_TOKEN`
- g:edit_slack_debug(optional)
    - Go into debug mode and display the command
    - e.g.) `let g:edit_slack_debug = 1`
- g:edit_slack_cache(optional)
    - Specify the cache file
    - If not specified, a temporary file will be created when vim starts.
    - e.g.) `let g:edit_slack_cache = "/tmp/cache.json"`
- g:edit_slack_search_word(optional)
    - Specifies the search word when opened with `vim slack://search`.
    - If you don't specify it, it will be overridden by the [:EditSlackSearch](Usage#search) command
    - e.g.) `let g:edit_slack_search_word = "on:today"`

---
- Previous: [Installation](Installation)
- Next: [Usage](Usage)
