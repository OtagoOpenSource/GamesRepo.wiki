This cheat sheet assumes you're working on you local repository, which is a clone of https://github.com/< username \>/GamesRepo (where username is your GitHub username), which has been forked from https://github.com/OtagoOpenSource/GamesRepo (for instructions how to fork the main repository and then clone the fork to your local drive see [[Github Development Instructions]].

Add main repository as remote
```bash
$ git remote add upstream https://github.com/OtagoOpenSource/GamesRepo
```

Add other member's repository as remote (where their GitHub username replaces \<musername\>) 
```bash
$ git remote add <musername> https://github.com/<musername>/GamesRepo
```

List remote repositories
```bash
$ git remote -v
```

See all branches (including remote repositories)
```bash
$ git branch -a
```

Create and switch to a branch
```bash
$ git checkout -b <branch name>
```

Create and switch to other member's branch
```bash
$ git checkout -b <local branch name> <musername>/<remote branch>  
```

Commit all changes to current branch
```bash
$ git commit -a -m '<message>'
```

Merge branch to master
```bash
$ git checkout master
$ git merge <branch name>
```

 



