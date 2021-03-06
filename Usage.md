# Usage

## slack uri

通常チャンネルは


    slack://ch/_チャンネル名_
    slack://ch/_ユーザー名_

スレッドの場合

slack://ch/_チャンネル名_/_タイムスタンプ_

となっています
カーソル下にslack uriがあった場合は`gf`コマンドで開けます

例

    vim slack://ch/general
    vim slack://ch/user1

## channel list

## open channel


:EditSlackOpenReplies

 :EditSlackJoin

チャンネルに参加します

 :EditSlackLeave

チャンネルから退出します

## send message

:w

postを行います

スレッドの場合は...

## file upload/download


 :EditSlackUploadFile


 :EditSlackDownloadFile

## search

:EditSlackSearch

    # open channels list
    vim slack://ch
    # gf command opens a chat under the cursor

    # post
    # write it under the "=== Message ===" mark
    :w

