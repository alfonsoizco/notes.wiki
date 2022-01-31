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

### How create a new branch
`git branch <new-branch>`