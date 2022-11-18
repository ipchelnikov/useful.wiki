# GIT

**Remove branches**
```bash
git branch -D <name> #Force delete local branch
git branch -D `git branch | grep <name>` #Remove local branches using a pattern

git push <remote_name> :<branch_name> #Delete remote
```

**Cherry pick multiple commits**
```bash
git cherry-pick <commit_1> <commit_2> ...
```

**Compare local files to a remote branch**
```bash
git diff <remote>/<branch_name>:<path_to_the_file> <path_to_the_file>
```

**Simple Way to remove untracked files**

To remove all untracked files, The simple way is to add all of them first and reset the repo as below
```bash
git add --all
git reset --hard HEAD
```

**Show commit history**
```bash
git log --graph --abbrev-commit --decorate  --first-parent -n 5
```
