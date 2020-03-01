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
