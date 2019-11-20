Strongly inspired by [k8s][1] community guide.

We love UI's. Because console is another UI, the git [**hub** CLI][0] is used, here.

[0]: https://hub.github.com/
[1]: https://github.com/kubernetes/community/blob/master/contributors/guide/github-workflow.md

```bash
# install hub binary
curl -sL https://github.com/github/hub/releases/download/v2.12.8/hub-linux-amd64-2.12.8.tgz |\
 sudo tar -C /usr/local/bin -xvzf- --strip-components=2 hub-linux-amd64-2.12.8/bin/hub

# install bash completion
curl -sL https://github.com/github/hub/releases/download/v2.12.8/hub-linux-amd64-2.12.8.tgz |\
 sudo tar -C /etc/bash_completion.d -xvzf- --strip-components=2 hub-linux-amd64-2.12.8/etc/hub.bash_completion.sh

# alias hub
eval "$(hub alias -s)"
```

```bash
# HTTPS instead of git or SSH
git config --global hub.protocol https

# enforce rebasing instead of merging on git pull
git config --global branch.autoSetupRebase remote

export ORG=dta4
export REP=foo
export USR=bar
```

#### Maintainer creates a *none empty* new upstream on github.com:
```bash
mkdir $REP && cd $REP && touch .gitkeep
git init
git add . && git commit -m "It begins."
git branch stable master
# https://developer.github.com/v3/repos/#create
# git api /orgs/$ORG/repos -F name=$REP
# git remote add -f origin https://github.com/$ORG/$REP
# or instead:
hub create $ORG/$REP
git push origin --all
cd .. && rm -Rf $REP
```

#### Developer creates local clone and fork on github.com:
```bash
# https://developer.github.com/v3/repos/forks/#create-a-fork
# git clone https://github.com/$ORG/$REP && cd $REP
# git api -X POST /repos/$ORG/$REP/forks
# git remote rename origin upstream
# git remote add -f origin https://github.com/$USR/$REP
# or instead:
hub clone $ORG/$REP && cd $REP
hub fork --remote-name=origin
# IMPORTANT: Never push to upstream master
git remote set-url --push upstream no_push
git remote -v
git branch -u origin/master
git branch -a
# enforce rebasing instead of merging
git config branch.autoSetupRebase always
```

#### Developer branches, publishes local commits to fork and contributes via PR to upstream:
```bash
git fetch upstream
git checkout master
git rebase upstream/master
git checkout -b branch
# ...
git commit -m '(Initial) commit.'
# IMPORTANT: Without -h as explicit source...
#            ...hub attempts to push branch to upstream instead of origin!
hub pull-request -b $ORG:master -h $USR:branch -p -m 'Requesting a (first) pull...'
```
If you have **upstream write access**, please **refrain** from using the **GitHub UI** for creating PRs, because GitHub will create the PR branch inside the main repository rather than inside your fork.

#### Developer deletes branch on clone and fork after PR was merged to upstream:
```bash
git checkout master
git branch -d branch
git branch -dr origin/branch
git push origin --delete branch
```

#### Developer keeps the fork in sync with the upstream:
```bash
git fetch upstream
git checkout master
git rebase upstream/master
git push origin
```
