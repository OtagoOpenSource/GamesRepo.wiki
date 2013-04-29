This cheat sheet assumes you're working on your local repository, which is a clone of https://github.com/< username \>/GamesRepo (where username is your GitHub username), which has been forked from https://github.com/OtagoOpenSource/GamesRepo (for instructions how to fork the main repository and then clone the fork to your local drive see [[Github Development Instructions]]).

# Remote repositories

List remote repositories
```bash
$ git remote -v
```

Add main repository as remote called 'upstream'
```bash
$ git remote add upstream https://github.com/OtagoOpenSource/GamesRepo
```

Add other member's repository as remote (where their GitHub username replaces \<musername\>) 
```bash
$ git remote add <musername> https://github.com/<musername>/GamesRepo
```

# Branching

See all branches (including remote repositories)
```bash
$ git branch -a
```

Create and switch to a branch
```bash
$ git checkout -b <branch name>
```

Create a branch based on other member's master and switch to it
```bash
$ git fetch <musername>
$ git checkout -b <local branch name> <musername>/master  
```

Create and switch to other member's branch
```bash
$ git fetch <musername>
$ git checkout -b <local branch name> <musername>/<remote branch>  
```

Commit all changes to current branch
```bash
$ git commit -a -m '<message>'
```

# Synchronising

Update your current branch with changes from the main repo
```bash
$ git pull upstream master
```

Update your master branch with changes from the main repo and push towards your fork
```bash
$ git switch master
$ git pull upstream master
$ git push origin
```

Update current branch with master
```bash
$ git switch <branch name>
$ git rebase master
```

# Merging and pushing your changes

Merge branch to master
```bash
$ git checkout master
$ git merge <branch name>
```
Push towards your fork
```bash
$ git push
```


 



