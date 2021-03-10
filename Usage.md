# Usage

<!-- gif size is from chrome window 600x300 -->

## slack uri

通常チャンネルは

slack://ch/_**channel name**_  

スレッドの場合

slack://ch/_**channel name**_/_**timestamp**_

例

    vim slack://ch/general
    vim slack://ch/general/1613760946.001500

## channel list

チャンネル一覧を開きます

![list](https://i.imgur.com/dSnBRrQ.gif)


カーソル下にslack uriがあった場合は`gf`コマンドで開けます

## open channel

![open](https://i.imgur.com/wIkX54B.gif)
:EditSlackOpenReplies

 :EditSlackJoin

チャンネルに参加します

 :EditSlackLeave

チャンネルから退出します

## send message

![send](https://i.imgur.com/1IL5e9q.gif)

:w

postを行います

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

