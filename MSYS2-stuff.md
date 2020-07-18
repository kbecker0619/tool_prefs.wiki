As of Jul 2020, I've only done MSYS2 as part of the Git SDK.

### Updating MSYS2 / Git SDK

either of the following options:
* run `update-via-pacman.bat`
* note from https://groups.google.com/forum/#!topic/git-for-windows/WCqq1okvPN8
(emphasis mine)
> There are now two ways to keep this up to date: `pacman -Syyu` or
`git pull`. Both have their pros and cons, and both have nasty edge cases:
if you update with `pacman -Syyu`, Pacman may mess things up, and the
worktree will be forever dirty. If you update with `git pull` and have
custom Pacman packages installed, they will *not* be updated. In both
cases, _if the Git package or the MSYS2 runtime or the Bash need to be
updated, you cannot update from inside the SDK, you have to do it “from
the outside”._ For `git pull`, that means pulling using a regular Git for
Windows installation. **For `pacman -Syyu`, that means opening a cmd or
Powershell, cd’ing to the top-level, setting the environment variable
MSYSTEM=MINGW64 (or *32) and then running: usr\bin\bash.exe -lc “pacman
-Syyu”**

One easy way to do the 2nd part is this:
1. Open SDK prompt
2. `cd /`
3. `start ` _(this opens a command window)_
4. close SDK prompt
5. from the command prompt, `set MSYSTEM=MINGW64 & usr\bin\bash.exe -lc “pacman -Syyu” & usr\bin\bash.exe -lc “pacman -Syyu”`


### Installing SUDO
``` sh
curl -s https://raw.githubusercontent.com/imachug/win-sudo/master/install.sh | sh
```

### Installing GTK3
from https://www.gtk.org/docs/installations/windows/

```sh
$ pacman -S mingw-w64-x86_64-gtk3
$ pacman -S mingw-w64-x86_64-glade
# optional, bindings for Python3
$ pacman -S mingw-w64-x86_64-python3-gobject
# optional build tools, probably not necessary for GIT SDK
$ pacman -S mingw-w64-x86_64-toolchain base-devel
```
