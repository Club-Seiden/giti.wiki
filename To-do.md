### tag screen
* [ ] screen that lists tags
* [ ] option for each tag to set to chosen tag commit

### git status screen
* [ ] 3 screens to list modified, deleted and added files
* [ ] ability to `git add` and `git rem` on added/modified or deleted files

```
//EXAMPLE git status --short

 D LICENCE
 D Source/gitbranch.sqlrpgle
A  Source/gitbranch2.sqlrpgle
 M Source/gitlogprse.sqlrpgle
 M Source/main.sqlrpgle
?? Source/asdqawqwe.txt
?? giasd.txt
```

* `D` indicates a deleted file (`git rem <file>` makes it untracked)
* `A` indicates a new file (tracked)
* `M` indicates a modified file (untracked, `git add <file>` to track)
* `??` indicates a new file (untracked, `git add <file>` makes it tracked)

### normal git stuff
* [ ] push
* [ ] pull
* [ ] stash