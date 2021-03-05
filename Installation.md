# Installation

## download vim script

好きなパッケージマネージャーを使い
[runtimepath](https://vimhelp.org/options.txt.html#%27runtimepath%27)上にvimscriptを置きます

お使いのパッケージマネージャーに合わせて
以下のようにvimrcに追加します

[vim-plug](https://github.com/junegunn/vim-plug)

    Plug 'yaasita/edit-slack.vim'

[NeoBundle](https://github.com/Shougo/neobundle.vim)

    NeoBundle 'yaasita/edit-slack.vim'

[Vundle](https://github.com/gmarik/vundle)

    Plugin 'yaasita/edit-slack.vim'

[Vim packages](http://vimhelp.appspot.com/repeat.txt.html#packages) (since Vim 7.4.1528)

    git clone https://github.com/yaasita/edit-slack.vim ~/.vim/pack/plugins/start/edit-slack.vim


## download [edit-slack](https://github.com/yaasita/edit-slack) binary


* [Linux 64bit](https://github.com/yaasita/edit-slack/releases/download/v1.0.0/linux-amd64-edit-slack)
* [Windows 64bit](https://github.com/yaasita/edit-slack/releases/download/v1.0.0/windows-amd64-edit-slack.exe)
* [macOS intel64bit](https://github.com/yaasita/edit-slack/releases/download/v1.0.0/darwin-amd64-edit-slack)

バイナリファイルを edit-slack.vim ディレクトリに保存します
名前は edit-slackにして実行権限を付けます
(windowsユーザーは edit-slack.exeにしてください)

Linuxユーザー例

    cd /path/to/install/directory/edit-slack.vim
    curl -L -O https://github.com/yaasita/edit-slack/releases/download/v1.0.0/linux-amd64-edit-slack
    mv linux-amd64-edit-slack edit-slack
    chmod +x edit-slack

その他、ユーザーは手動で go buildして下さい

例
    git clone https://github.com/yaasita/edit-slack.git
    cd edit-slack.git

    # linux arm64
	GOOS=linux GOARCH=arm64 CGO_ENABLED=0 go build

    # freebsd amd64
	GOOS=freebsd GOARCH=amd64 CGO_ENABLED=0 go build
