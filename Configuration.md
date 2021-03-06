# Configuration

## get OAuth token

[slack app page](https://api.slack.com/apps) からトークンを取得します

以下のスコープが必要です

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


[youtube解説](https://www.youtube.com/watch?v=z9PD7-UXSbA)

## add vimrc


以下の設定を~/.vimrcに追加します

    syntax on
    let g:edit_slack_token = "xoxp-xxxxxxxxxx-xxxxxxxxxx-xxxxxxxxxx-xxxxxx"

    " if display unicode characters
    set fileencodings+=utf-8
    set encoding=utf-8

syntax を有効にすることでスレッドのURIを隠す事が出来ます

![syntax-on](https://i.imgur.com/HKyCjaV.gif)

## 設定

vimrcに設定できる項目

- g:edit_slack_token(required)
    - oauth tokenを設定します
    - 例) `et g:edit_slack_token = $MY_SLACK_TOKEN`
- g:edit_slack_debug(optional)
    - デバッグモードにしてコマンドを表示します
    - 例) `let g:edit_slack_debug = 1`
- g:edit_slack_cache(optional)
    - キャッシュファイルを指定します
    - 指定しない場合はvim起動時に一時ファイルを作成します
    - 例) `let g:edit_slack_cache = "/tmp/cache.json"`
- g:edit_slack_search_word(optional)
    - vim slack://search で開いたときの検索ワードを指定します
    - 指定しなくても、[:EditSlackSearch](Usage#search) コマンドで上書きされます
    - 例) `let g:edit_slack_search_word = "on:today"`
