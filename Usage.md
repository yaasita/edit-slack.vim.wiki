# Usage

<!-- gif size is from chrome window 600x300 -->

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


    :EditSlackOpenReplies

## send message

![send](https://i.imgur.com/1IL5e9q.gif)

    :w

postを行います

## send message to thread

スレッドの場合は...

## file upload/download

![download](https://i.imgur.com/KnWov93.gif)

    :EditSlackDownloadFile

![upload](https://i.imgur.com/NK3S7Hw.gif)

    :EditSlackUploadFile

## search

![search](https://i.imgur.com/jfIvJ45.gif)

:EditSlackSearch

    # open channels list
    vim slack://ch
    # gf command opens a chat under the cursor

    # post
    # write it under the "=== Message ===" mark
    :w

