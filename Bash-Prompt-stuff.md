### Git-bash
#### suppress ".exe" for tab-completion
```
$ shopt -s completion_strip_exe
$ shopt | grep comp
```
#### Add GIT branch
```
PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[01;31m\]`__git_ps1`\[\033[00m\]\n\t\$ '
PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\] \[\e[36m\]`__git_ps1`\[\e[0m\]\n\$ '
```
(Above is full prompt; to see relevant addition, compare to preferred prompt below) <br>
(2nd is git-bash' style: cyan. 1st is red) <br>
color codes: https://misc.flogisoft.com/bash/tip_colors_and_formatting

### Any bash
#### Preferred prompt
```
if [ "$color_prompt" = yes ]; then
	PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\n\t\$ '
else
	PS1='${debian_chroot:+($debian_chroot)}\u@\h:\w\n\t\$ '
fi
```

#### Delete to trash
from [opensource.com](https://opensource.com/article/19/7/bash-aliases)
```
alias del='mv --force -t ~/.local/share/Trash '
```

#### Show SSH signature
``` sh
$ ssh-keygen -lf ~/.ssh/id_rsa.pub -E md5
```
