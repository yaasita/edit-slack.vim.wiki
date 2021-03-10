# Usage

## slack uri

通常チャンネルは

    slack://ch/<channel name>

スレッドの場合

    slack://ch/<channel name>/<timestamp>

例

    # in shell
    vim slack://ch/general
    vim slack://ch/general/1613760946.001500

    # in vim
    :e slack://ch/general
    :e slack://ch/general/1613760946.001500

## channel list

![list](https://i.imgur.com/dSnBRrQ.gif)

    :e slack://ch

チャンネル一覧を開きます
カーソル下にslack uriがあった場合は`gf`コマンドで開けます

## open channel

![open](https://i.imgur.com/wIkX54B.gif)

    :EditSlackJoin

チャンネルに参加します

    :EditSlackLeave

チャンネルから退出します

## start a thread

![openreplies](https://i.imgur.com/5eA8Nnp.gif)

    :EditSlackOpenReplies

スレッドを開きます

## send message

![send](https://i.imgur.com/1IL5e9q.gif)

    :w

slackへpostします

## send message to thread

![postthread](https://i.imgur.com/NA1rl91.gif)

スレッドにメッセージを送信します
`[x] Also send to channel` を入れると[channelにも投稿](https://64.media.tumblr.com/ecdb2b5ff694786b9d2f61aefa53bc75/8e3179c19ddfd8cf-a5/s400x600/fac730503ffb838b2fdb33fb8d3915060da09b67.png)します
現在slackにバグがあり、broadcastした場合は名前がアプリ名になってしまいます

## file download

![download](https://i.imgur.com/KnWov93.gif)

    :EditSlackDownloadFile /path/to/savefile

slackのファイルをダウンロードします

## file upload

![upload](https://i.imgur.com/NK3S7Hw.gif)

    :EditSlackUploadFile /path/to/uploadfile

ローカルファイルをslackへアップロードします

## search

![search](https://i.imgur.com/jfIvJ45.gif)

    :EditSlackSearch search_word

slackを検索します
