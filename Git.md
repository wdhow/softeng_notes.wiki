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