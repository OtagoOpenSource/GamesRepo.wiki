# GitHub Development Instructions


# Introduction

This document in not a tutorial on git.  For those not familiar with git it might be a good idea to go through [this excellent tutorial](http://git-scm.com/book) first.

This document is a specific set of instructions for OtagoOpenSource/GamesRepo developers.  It describes the distributed version control, coding and submission system used for this project.  It is assumed that you have git installed on your machine.

A less verbose version, which can be used as a git cheat sheet, can be found [[here|GitHub-CheatSheet]].

# Repository structure

The main repository for this project is the Otago Open Source (OOS) repository located on GitHub at [https://github.com/OtagoOpenSource/GamesRepo.git](https://github.com/OtagoOpenSource/GamesRepo.git).

In order to contribute, you will need to create two other repositories that mirror the main one.

First, you need to fork the OOS repository to your GitHub account, then clone your forked repository to your local computer.

## Fork OOS/GamesRepo

1. Go to [https://github.com/OtagoOpenSource/GamesRepo.git](https://github.com/OtagoOpenSource/GamesRepo.git) and press the **Fork** button.

2. Follow the instructions, default options should create a GamesRepo repository at the following location https://github.com/< your username >/GamesRepo.git

## Clone your GamesRepo fork to your local machine

1. From the terminal on your machine, in the directory where you want to have your game code (repository) to reside, issue the following command
```bash
$ git clone https://github.com/<your username>/GamesRepo.git
```

2. A repository will be created in the GamesRepo directory and the latest version of the code will be checked out. 

## Development process workflow

At this point, you should have two copies of the OOS GamesRepo as shown in the figure below. 

![Repository setup](GDI/github1.png)

The local repository is where you will do all your development.  Once you're ready to push your changes, you will push them towards your forked repository, from where you will generate a pull request (the details of these steps are given below, this is just a general overview of the system).  Your forked repository on GitHub can be seen by other members of the team, and so having the proposed changes in there will allow others to review your code.  Once the review is done, you will complete the pull request and your changes will go into the main repository.  The entire commit process is shown in the figure below.

![Commits](GDI/github3.png)

# Linking to other repos

When you clone the forked GitHub repository to your local machine, the local repository automatically sets-up a link to it by adding it to the list of remote repositories.  To see the list of current remote repositories use the __git remote__ command.  You should see something like this:

```bash
$ git remote -v
origin	https://github.com/<your username>/GamesRepo.git (fetch)
origin	https://github.com/<your username>/GamesRepo.git (push)
```

This means that currently you are linked to repository called _origin_ -- that's your forked repository.  With time, people will be adding changes to the main repository, and you will need to update your local one to synchronise with the main.  Therefore it's a good idea to add the main repository to the list of remotes - we will call it _upstream_.  

```bash
$ git remote add upstream https://github.com/OtagoOpenSource/GamesRepo
```

Now if you list all your remote repositories, you should see the following:

```bash
$ git remote -v
origin	https://github.com/lechszym/GamesRepo.git (fetch)
origin	https://github.com/lechszym/GamesRepo.git (push)
upstream	https://github.com/OtagoOpenSource/GamesRepo.git (push)
upstream	https://github.com/OtagoOpenSource/GamesRepo.git (fetch)
```

# Synchronising your local repo

Once in a while you might want/need to synchronise your local repository with the main one.  This might be because you haven't done anything for a while and there's been many changes in main since you last looked at the code.  Or perhaps while you're working on the code in your local repository, someone pushed their changes to main.  

First do a fetch from the main repository (recall that we called the main repository _upstream_)
```bash
$ git fetch upstream
```

At this point it's probably best to merge changes from main to the master branch of your local repository.

```bash
$ git switch master
$ git pull upstream master
```

It's also a good idea to have you forked repository on GitHub in sync, and the easiest way is to push your syncrhonised master to the forked (which is referred to as _origin_)

```bash
$ git push origin
```

If you're keen on shortcuts, you can just issue __git push__ without specifying the remote -- the default remote is assumed to be _origin_.  The whole process is illustrated in the diagram below.

![Synchronisation](GDI/github2.png)


At this point the master branch of your local repository and your forked repository should be identical to the OOS master.

Note: if you just have forked from the main and then cloned from the fork, this synchronisation is not necessary, since you get the latest version of the code.  But it won't hurt if you syncrhonise anyway -- git will just tell you there aren't any changes.  Before you embark on creating a new branch on your local repository, it's always a good idea to synchronise with the latest version of the OOS main.



# Development on your local repo

We have already mentioned the _master_ branch of a repository.  This is the default, main branch, where you usually keep only code that works.  While you're developing, it's best to do it on a different branch, make changes and keep commit them as you see fit.  Only where the feature/bug fix that you're working on is finished, you merge that branch to main.

## Branching

First, if you haven't synchronised your local repository with the main repository recently, synchronise it now - it's always best to work with the latest version of the code.  Next you will create and switch to a branch.  Pick a branch name that will have some meaning to you (must be unique in your local repository).  Typically you will want to branch from your master, so the following set of instructions switches to master first, then creates a branch from it.

```bash
$ git switch master
$ git checkout -b <branch name>
```

To see the list of branches and the branch you're currently on, use the following command:

```bash
$ git branch -a
  PlayerTest
  master
* orbitmech
  remotes/origin/HEAD -> origin/master
  remotes/origin/master
  remotes/upstream/master
```

Note that this command also shows the branches in your remote repositories.  Your local repository always has the _master_ branch, and in the example above there are also two other branches: _PlayerTest_ and _orbitmech_.  The start indicates that the current branch is _orbitmech_

## Committing changes to the branch

After creating the branch you will probably develop some code.  Any new files/changes that you make should be committed.  You can see the current status of the files using the following command:

```bash
$ git status
```

Git will tell you which files have been modified, and which ones are not tracked.  If there any new files that you have added and are not tracked, you need to tell git to start tracking them.

```bash
$ git add <file name>
```

Once you're ready to commit issue the following command:
```bash
$ git commit -a -m '<Descriptive message>'
```

This command commits all the changes and any new files, that you specified to be tracked, to your local repository.  The message you put in should be something meaningful, describing (very briefly) what the changes are about.  These messages will be visible in the main repository when you push them through, so try not to write generic, useless messages such as 'Committed some changes'.

At this point your changes have been committed to your branch.  You can switch to another branch and when you revert back, the changes you just have made will be restored.

You can commit on your local branch as many times as you want.  

Warning - a very common mistake is forgetting to __git add__ new files that you have created.  You don't notice this, because those files are on your local hard drive, and so, whenever you compile, there is no issue.  But if you don't add them to git, all your merges and pushes will be missing those files, and the version in the main repository might fail to compile, because of missing dependencies.  

## Switching to another branch

At some point you might need to switch to another branch - either to the _master_ to make an update, or perhaps to another branch where you're working on another bug/feature.  To switch to another branch issue the following command:

```bash
$ git switch <branch name>
```

The files in your directory will be changed to reflect the latest state of that branch.  You probably noticed that we have been switching to the _master_ branch on occasion.  Remember to switch to the correct branch, when you are developing your code.

If you have trouble visualising what it means to switch branches, once again I refer you to the git tutorial at http://git-scm.com/book/en/Git-Branching
  
## Updating your current branch

Sometimes, for whatever reason, you might want to synchronise your current local branch with the latest changes from the main repository.  To do this, you first need to make sure that your local _master_ branch is synchronised with the main repository.  Although instructions on how to do that have been already given in the section on synchronisig, we'll just repeat the entire procedure here, including the update of your branch:

```bash
$ git fetch upstream
$ git switch master
$ git pull upstream master
$ git push origin
$ git switch <branch name>
$ git rebase master
```

The second-last line switches back your code to the branch you want to update.  The last line merges the changes from the master.  If everything goes well all the changes will merge smoothly.  However, there is a slight chance that there will be conflicts.  These occur when the update (from the main) happens to change the same region of the code that you also have been changing. Usually git will not know what to do in this situation, and so you will need to manually resolve these conflicts -- see section (not written yet).

# Pushing your changes to the main repo

Once your feature/bug fix is ready, you can push it to the main repository.  There is a procedure that you need to follow. 

## Merge your local branch to your local master

First, you need to merge whatever you've done in your branch to your local _master_.  Remember that the main repository might have changed since you branched off, so it's advisable to synchronise your local repository and rebase your branch before the merge (see instruction in the previous section).  Then merge your branch to _master_:

```bash
$ git switch master
$ git merge <branch name>
```

Hopefully there is no conflicts (if there are, they need to be resolved), and you can push the changes to your forked repository on GitHub.

```bash
$ git push
```

You will be asked for your GitHub username and password.  After that, the changes will go to your forked repository.  Now other members of the team can see the changes you have made (if they choose to take a look at your forked repository).

## Generate pull request

Time to get your changes into the main repository.  On GitHub go to your forked repository and click on the Pull Request button.  A page will come up asking you to confirm what repository do you want to pull from, and to where.  The default setting should be the correct one - OOS main will be pulling changes from your forked repository.  Now you will get a page where you can describe what you have done.  If an issue has be created for the work you did, you can link this pull request to the issue by using syntax __#< issue number >__ in your description.

## Wait for a review

Team members who are watching the main repository (and all of them should be) will see your pull request.  You need to wait for the code review.  Anybody from the team can do a review - you can ask someone specifically to do it for you, or just wait until someone does it.  If enough time passes and no one is reviewing your code, just send a reminder e-mail to the team (or make a comment in the issue, or in the pull request) to let everyone know that you're still waiting.

The reviewer will indicate if any changes should be made by commenting in your pull request.  If changes are suggested, you can discuss - through those comments.  If your code is given the OK, you are almost ready to complete the pull request.  However, give the other team members a chance to review your code - at least two days from the generation of the pull request.  So, even if you get an OK after an hour of generating the request, wait until the two days are up.  After that, having at least one reviewer, and no suggested changes, you can complete the pull request.  Follow the steps on GitHub and your code should end up in the main repository.  Now, everyone else can synchronise with their _upstream_ to get your changes.

If your reviewer asks for changes, it is possible to do make them without creating a new pull request (you can incorporate them into the existing pull request).  However, once your pull request is complete and changes have gone into the main repository, you need to follow the process from the beginning - create a branch on your local repository, make the changes, merge to master, push to origin, and generate a pull request.  


# Resolving merge conflicts

