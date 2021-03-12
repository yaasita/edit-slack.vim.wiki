# Usage

## slack uri

A normal channel has the following structure.

    slack://ch/<channel name>

For threads

    slack://ch/<channel name>/<timestamp>

example

    # in shell
    vim slack://ch/general
    vim slack://ch/general/1613760946.001500

    # in vim
    :e slack://ch/general
    :e slack://ch/general/1613760946.001500

## channel list

![list](https://i.imgur.com/dSnBRrQ.gif)

    :e slack://ch

Open the channel list.
If there is a slack uri under the cursor, open it with the `gf` command.

## open channel

![open](https://i.imgur.com/wIkX54B.gif)

    :EditSlackJoin

Join the current channel.

    :EditSlackLeave

Leave the current channel.

## start a thread

![openreplies](https://i.imgur.com/5eA8Nnp.gif)

    :EditSlackOpenReplies

Open the thread.

## send message

![send](https://i.imgur.com/1IL5e9q.gif)

    :w

Post to slack.

## send message to thread

![postthread](https://i.imgur.com/NA1rl91.gif)

Send a message to the thread.

If you include `[x] Also send to channel`, it will also [post to the channel](https://64.media.tumblr.com/ecdb2b5ff694786b9d2f61aefa53bc75/8e3179c19ddfd8cf-a5/s400x600/fac730503ffb838b2fdb33fb8d3915060da09b67.png).

Currently there is a bug in slack, when you send a broadcast, your name becomes the name of the app.

## file download

![download](https://i.imgur.com/KnWov93.gif)

    :EditSlackDownloadFile /path/to/savefile

Download the slack file.

## file upload

![upload](https://i.imgur.com/NK3S7Hw.gif)

    :EditSlackUploadFile /path/to/uploadfile

Upload local files to slack.

## search

![search](https://i.imgur.com/jfIvJ45.gif)

    :EditSlackSearch search_word

Search for keywords in slack.

---
- Previous: [Configuration](Configuration)
