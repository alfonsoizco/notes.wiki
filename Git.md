### How to delete a file in remote repository ONLY?

```
git rm --cached <filename>
git rm --cached -r <dir_name>
git commit -m "Removed folder from repository"
git push origin master
```
This removes the filename from the index, without touching your working tree.

### How to see all the branches locally and remotely?
`git branch -vva`

### How create a new local branch
`git branch <new-branch>`

Used for:
* creating new local branches
* deleting existing local or remote branches
* listing local and/or remote branches
* listing branches that e.g. haven't been merged yet
https://www.git-tower.com/learn/git/faq/create-branch/

### Switch default repo to my branch:

### Push the new branch to the remote:
`git push -u origin new-branch`

### Change the branch name
`git branch -m master default`