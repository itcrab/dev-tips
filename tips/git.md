# GIT tips

### git fetch raise error on Windows 11/10 by origin branch name and don't fetching current state from origin
```
# error like this:
 * [new branch]            ... -> origin/...
error: cannot lock ref 'refs/remotes/origin/branch-name-1234|': Unable to create 'C:/Path/To/Project/.git/refs/remotes/origin/branch-name-1234|.lock': Invalid argument

# will fix by skipping this branch on Windows ;)
git config --add remote.origin.fetch "^refs/heads/branch-name-1234|"
```

### Store auth data for next time `git pull` or etc
```
git config credential.helper store
# on first step: your auth data will be stored in: ~/.git-credentials
# on second step: now you can doing any git command without paste your auth data
```

### Sign every commits by your sign key
```
# --global can be removed if you need this only for one GIT repo
ssh-keygen -t ed25519 -C "your@email.com"
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true

echo "your@email.com {cat ~/.ssh/id_ed25519.pub}" >> ~/.ssh/allowed_signers
git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers

# After it you must copy `id_ed25519.pub` into your GitHub account:
# `Settings` -> `SSH and GPG keys` -> `New SHH key` (Authentication and Signing Keys).

# if you on commit got error like this: `error: No private key found for "~/.ssh/id_ed25519"
git config --global gpg.ssh.program "C:/Windows/System32/OpenSSH/ssh-keygen.exe"
```

### Drop last commit with the option to re-commit the changes it contained
```
git reset HEAD~
```

### Generate GitHub token like PyCharm
```Bash
https://github.com/settings/tokens/new?description=GitHub%20token%20like%20PyCharm&scopes=repo%2Cgist%2Cread%3Aorg%2Cworkflow%2Cread%3Auser%2Cuser%3Aemail
```

### On newly installed Windows 10 `git pull` got the error
```Bash
> git pull
fatal: detected dubious ownership in repository at 'repo_path'
'repo_path' is owned by:
        (inconvertible) (UUID)
but the current user is:
        PC-NAME/User (UUID)
To add an exception for this directory, call:

        git config --global --add safe.directory repo_path
		
# fix
> takeown /f <path to the repository> /r /d y
> git pull
remote: Enumerating objects: 123, done.
remote: Counting objects: 100% (123/123), done.
remote: Compressing objects: 100% (30/30), done.
...
```

### Pre-push hook - block any pushing into `master` branch
```Bash
#!/bin/sh

protected_branch='master'
current_branch=$(git rev-parse --abbrev-ref HEAD)

if [ $protected_branch = $current_branch ]
then
  echo "`$protected_branch` is protected branch: push is not allowed!"
  exit 1
fi
```

### Change author name and email for last commit
```Bash
git commit --amend --author="First Last <first.last@gmail.com>" --no-edit
```

### Pre-commit hook
```Bash
#!/usr/bin/env bash

declare -a disallowed=("import package" "from package import")

git diff --cached --name-status | while read x file; do
    if [ "$x" == 'D' ]; then continue; fi
    for stop_line in "${disallowed[@]}"
    do
        if egrep "${stop_line}" $file ; then
            echo "ERROR: Disallowed expression \"${stop_line}\" in file: ${file}"
            exit 1
        fi
    done
done || exit $?
```

### Delete last commit and changes
```Bash
git reset --hard HEAD~1
git push --force
```

### Edit commits
```Bash
git rebase -i HEAD~3
git push --force
```

### GitHub fork update
```Bash
git remote add upstream https://github.com/user/repo.git
git remote -v
git fetch upstream
git checkout master
git rebase upstream
git push
```

### GitHub fork rebase
```Bash
git checkout master
git rebase branch_name
git push --force
```

### Commit to branch
```Bash
git cherry-pick 18db55bb31d8dffffd94af2f553eb4e982cd9785

# if conflicts
git add -A .
git commit -c 18db55bb31d8dffffd94af2f553eb4e982cd9785
```

### Delete remote tag
```Bash
git push --delete origin tagname
```

### Delete branch
```Bash
# local
git branch -d branch_name

# remote
git push origin --delete branch_name
```

### Switch to tag
```Bash
git tag
git checkout -b version2 v2.0.0
```

### Commit with date
```Bash
git commit --date="12/09/2017T10:00:05" -m "Commit message"
```

### Commit with date - surprise
```Bash
git commit --date="3 day ago" -m "Commit message"
```
