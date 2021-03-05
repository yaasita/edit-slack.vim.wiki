# Configuration

get token from [slack app page](https://api.slack.com/apps).

[youtube](https://www.youtube.com/watch?v=z9PD7-UXSbA)

require scope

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

add the token to vimrc

    syntax on
    let g:edit_slack_token = "xoxp-xxxxxxxxxx-xxxxxxxxxx-xxxxxxxxxx-xxxxxx"

if display unicode characters

    set fileencodings+=utf-8
    set encoding=utf-8
