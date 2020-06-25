### GIT aliases

#### Tracking local branches to remote branch
```sh
$ git config --system alias.track "for-each-ref --format='%(refname:short) <- %(upstream:short)' refs/heads"

$ git track
CSMQTTASR-279 <- origin/CSMQTTASR-279
development <- origin/development
```
#### What is the current branch name
```sh
$ git config --system alias.brname "rev-parse --abbrev-ref HEAD"
```
#### What is the current hash
```sh
$ git config --system alias.hash "rev-parse --short HEAD"
```

#### What is the root folder of the current project
```sh
$ git rev-parse --show-toplevel
```
Given this config, a quick return to project root can be:
```sh
$ git config --system alias.home "rev-parse --show-toplevel"
$ cd $(git home)
```
