### Feature Branch Workflow
Have two main branches: `master` and `develop`. When a change needs to be added, branch from `develop`. Once your work is complete, `git checkout develop` and merge your feature branch. From here, the `develop` branch can be cloned to the staging area for testing. Once testing is complete, `develop` can be merged into `master` for production.

### Delete Commit History
[Reference](https://stackoverflow.com/questions/13716658/how-to-delete-all-commit-history-in-github)
```sh
$ git checkout --orphan temp
$ git add -A
$ git commit -am 'initial commit'
$ git branch -D master
$ git branch -m master
$ git push -f origin master
```

### Delete Remote Branch
```sh
$ git push origin --delete <branch_name>
```


### Git hooks are not working
Make sure that hook file has executable permissions!


### Review and condense ugly commits into one
If there is a series of commits which can be merged into a nicer singular commit, we can do the following:
```sh
$ git rebase -i HEAD~3
```
This will show the last 3 commits in vi. If we change the first column values from `pick` to `fixup`, we can condense useless commits into one large useful one.

To condense the commits further, all the way to the first commit, we do the following:
```sh
$ git rebase -i --root
```
`git rebase -i` also allows us to edit previous commit messages. Very useful!