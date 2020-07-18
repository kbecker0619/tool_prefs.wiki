# Git-bash

## suppress ".exe" for tab-completion
``` sh
$ shopt -s completion_strip_exe
$ shopt | grep comp
```

## Add GIT branch to command prompt
``` sh
PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[01;31m\]`__git_ps1`\[\033[00m\]\n\t\$ '
PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\] \[\e[36m\]`__git_ps1`\[\e[0m\]\n\$ '
```
(Above is full prompt; to see relevant addition, compare to preferred prompt below) <br>
(2nd is git-bash' style: cyan. 1st is red) <br>
color codes: https://misc.flogisoft.com/bash/tip_colors_and_formatting

## "Fix" missing /usr/local
On my installations, the $PATH env-var includes `/usr/local/bin` as the 3rd term; however, `/usr/local` does not exist.

Some (GCC) applications use `/usr/local` as the target for `make install` (e.g., wxWidgets).

Provided that MinGW is also installed, you can "fix" this by making sure Git-Bash has admin privileges, and then executing
``` sh
$ ln -s /c/MinGW/msys/1.0/local /usr/local
```
_(this assumes that MinGW is installed to C:\MinGW, and MSys is installed as a child of that)_
_(Also note you may need to create `C:\MinGW\msys\1.0\local`, if it's not already created)_


# Any bash
## Preferred prompt
```sh
if [ "$color_prompt" = yes ]; then
	PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\n\t\$ '
else
	PS1='${debian_chroot:+($debian_chroot)}\u@\h:\w\n\t\$ '
fi
```

### git-bash tips

#### SUDO
``` sh
curl -s https://raw.githubusercontent.com/imachug/win-sudo/master/install.sh | sh
```


#### ssh color prompt
If you find the "case "$TERM$" in" line in your .bashrc, adding "xterm) color_prompt=yes;;" will also enable color. 

#### How to get MinGW's version of crc32 to work in Git-Bash
- [x] symlink, or copy, C:\MinGW\msys\1.0\lib\perl5\vendor_perl\5.8\Archive to C:\Program Files\Git\usr\lib\perl5\vendor_perl
- [x] if symlink, you need to open your git-bash window as administrator



## Delete to trash
from [opensource.com](https://opensource.com/article/19/7/bash-aliases)
``` sh
alias del='mv --force -t ~/.local/share/Trash '
```

## Show SSH signature
``` sh
$ ssh-keygen -lf ~/.ssh/id_rsa.pub -E md5
```
VisualArt signature
``` sh
$ ssh-keygen -lvf ~/.ssh/id_rsa.pub -E md5
```

## test SSH key w/ github
``` sh
$ ssh git@github.com
```
