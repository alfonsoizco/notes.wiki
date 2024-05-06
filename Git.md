### Clone a repository over https ignoring self-signed certificate
`sudo git -c http.sslVerify=false clone https://repo.git`

### How to delete a file in remote repository ONLY?

```
git rm --cached <filename>
git rm --cached -r <dir_name>
git commit -m "Removed folder from repository"
git push origin master
```
This removes the filename from the index, without touching your working tree.

### How to get details about the repo:
`git remote show origin`

### How to see all the branches locally and remotely?
`git branch -vva`

### How create a new local branch
`git checkout -b <branch>`

If branch already exists you need to edit index git fila and change .git/HEAD by the branch name.
- or -
`git switch <existing_branch>`

Check it with `git branch`:
### Push the new branch to the remote:
`git push -u origin new-branch`

### Push changes to branch
```
git status
git commit -m "message"
git add .
git push -u origin localBranch:remoteBranch
```

### Cancel commits not pushed in current branch
`git reset --soft HEAD^`

### Diff a local file with remote version in Git 
`git diff origin/master -- [local-path]`

### Delete local copy of file and download remote file from repo
```
rm includes/configuracion/alter-configuracion-activation.php
git checkout alfonso includes/configuracion/alter-configuracion-activation.php
```

### If a Branch has been merged and deleted in remote you need to delete branch in your local repo:

List all merged branches

Delete all branches that has been removed in origin:

`git remote prune origin`

List all branches merged:

`git branch --merged`

If one local branch conflicts take it from the list and remove it:

`echo <branch_name> | xargs git branch -d`

### RESET

You want to revert the changes that you just made and go back to the files that you had. This technique is called “reset to HEAD” and it is quite a powerful tool for developers to use.

https://devconnected.com/how-to-git-reset-to-head/#:~:text=To%20hard%20reset%20files%20to,option%20and%20specify%20the%20HEAD.&text=The%20purpose%20of%20the%20%E2%80%9Cgit,before%20HEAD%20and%20so%20on).

### Reverting a merge commit

Reverting a merge commit has been exhaustively covered in [other questions.](https://stackoverflow.com/questions/2389361/git-undo-a-merge) When you do a fast-forward merge, the second one you describe, you can use git reset to get back to the previous state:

`git reset --hard <commit_before_merge>`

You can find the <commit_before_merge> with git reflog, git log, or, if you're feeling the moxy (and haven't done anything else): 

`git reset --hard HEAD@{1}`