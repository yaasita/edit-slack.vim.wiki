
# download vim script

Use your favorite package manager to place vimscript on [runtimepath](https://vimhelp.org/options.txt.html#%27runtimepath%27).

Add the following to vimrc by the package manager.

[vim-plug](https://github.com/junegunn/vim-plug)

    Plug 'yaasita/edit-slack.vim'

[NeoBundle](https://github.com/Shougo/neobundle.vim)

    NeoBundle 'yaasita/edit-slack.vim'

[Vundle](https://github.com/gmarik/vundle)

    Plugin 'yaasita/edit-slack.vim'

For [Vim packages](http://vimhelp.appspot.com/repeat.txt.html#packages), use the following command to install

    git clone https://github.com/yaasita/edit-slack.vim ~/.vim/pack/plugins/start/edit-slack.vim


# download [edit-slack](https://github.com/yaasita/edit-slack) binary


* [Linux 64bit](https://github.com/yaasita/edit-slack/releases/download/v1.0.0/linux-amd64-edit-slack)
* [Windows 64bit](https://github.com/yaasita/edit-slack/releases/download/v1.0.0/windows-amd64-edit-slack.exe)
* [macOS intel64bit](https://github.com/yaasita/edit-slack/releases/download/v1.0.0/darwin-amd64-edit-slack)

Save the binary file in the edit-slack.vim directory.
Name it edit-slack and give it execute permissions (windows users should use edit-slack.exe).

Linux user example

    cd /path/to/install/directory/edit-slack.vim
    curl -L -O https://github.com/yaasita/edit-slack/releases/download/v1.0.0/linux-amd64-edit-slack
    mv linux-amd64-edit-slack edit-slack
    chmod +x edit-slack

Otherwise, users should go build manually.

example

    git clone https://github.com/yaasita/edit-slack.git
    cd edit-slack.git

    # linux arm64
	GOOS=linux GOARCH=arm64 CGO_ENABLED=0 go build

    # freebsd amd64
	GOOS=freebsd GOARCH=amd64 CGO_ENABLED=0 go build

---
- Previous: [Overview](Overview)
- Next: [Configuration](Configuration)
