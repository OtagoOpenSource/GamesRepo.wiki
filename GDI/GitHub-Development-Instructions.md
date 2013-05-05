# GitHub Development Instructions


# Introduction

This document in not a tutorial on git.  For those not familiar with git it might be a good idea to go through [this excellent git tutorial](http://git-scm.com/book) first.

This document is a specific set of instructions (and a cheatsheet) for OtagoOpenSource/GamesRepo developers.  It describes the distributed version control, coding and submission system used for this project.  It is assumed that you have git installed on your machine.

# Repository structure

The main repository for this project is the Otago Open Source (OOS) repository located on GitHub at [https://github.com/OtagoOpenSource/GamesRepo.git](https://github.com/OtagoOpenSource/GamesRepo.git).

In order to contribute, you will need to create two other repositories that mirror the main OOS repository.

First, you need to fork the OOS repository to your GitHub account, then clone your forked repository to your local computer.

## Fork OOS/GamesRepo

1. Go to [https://github.com/OtagoOpenSource/GamesRepo.git](https://github.com/OtagoOpenSource/GamesRepo.git) and press the **Fork** button.

2. Follow the instructions, the default options should create a GamesRepo repository at the following location https://github.com/< your username >/GamesRepo.git

## Clone your GamesRepo fork to your local machine

1. From the terminal on your machine, in the directory where you want to have your game code (repository) to reside, issue the following command
```bash
$ git clone https://github.com/<your username>/GamesRepo.git
```

2. A repository will be created in the GamesRepo directory and the latest version of the code will be checked out. 

## Development process workflow

At this point, you should have two copies of the OOS GamesRepo as shown in the figure below. 

![Repository setup](GDI/github1.png)

The local repository is where you will do all your development.  Once you're ready to push your changes, you will push them towards your forked repo first and generate a pull request (the details of all of these are given below, this is just a general overview of the system).  Your forked repo on GitHub can be seen by other members of the team, and so having the proposed changes in there will allow others to review your code.  Once the review is complete, you will complete the pull request and your changes will go into the main repository.  The entire commit process is shown in the figure below.

![Commits](GDI/github3.png)

# Linking to other repos

When you cloned your forked GitHub repository to your local machine, the local repository automatically sets-up a link to your forked repository, by adding it to the list of remote repositories.  To see the list of current remote repositories use the __git remote__ command.  You should see something like this:

```bash
$ git remote -v
origin	https://github.com/<your username>/GamesRepo.git (fetch)
origin	https://github.com/<your username>/GamesRepo.git (push)
```

This means that currently you have one remote repository setup called _origin_, and that's the link to your forked repository.  With time, people will be adding changes to the main repository, and you will need to update your repository to synchronise with the main version of the repository.  Therefore it's a good idea to add the main repository to the list of remotes - we will call this remote repository _upstream_.  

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

Once in a while you might want/need to synchronise your local repository with the main one.  This might be because you haven't worked for a while and there's been many changes since you last looked at the code.  Or perhaps while you're working on the code, someone has changed the main repository.  

First fetch from the main repository (recall that we called the main repository _upstream_)
```bash
$ git fetch upstream
```

It's probably best to merge to your master, so that it mirrors the main repository.

```bash
$ git switch master
$ git pull upstream master
```

Then it's also a good idea to have you forked repository on GitHub in synch, and the easiest way is to push your syncrhonised master to your forked repository (which is referred to as _origin_)

```bash
$ git push origin
```

If you're keen on shortcuts, you can just issue __git push__ without specifying the remote: the default remote is assumed to be _origin_)

At this point the master branch of your local repository and your forked repository should be identical to the OOS master.

Note: if you just have forked and cloned from the main and forked repository respectively, this synchronisation is not necessary - you probably have the latest version of the code.  At the same time, it doesn't hurt, and before you embark on creating a branch on your local repository, it's always a good idea to synchronise witht the latest version of OOS repository.


## Looking at other member's repo

![Synchronisation](GDI/github2.png)

# Development on your local repo

## Create a branch

## Merge to your local master

## Push to your forked repo master

## Generate pull request

# Resolving merge conflicts



