# Introduction

This document in not a tutorial on git.  For those not familiar with git it might be a good idea to go through [this excellent git tutorial](http://git-scm.com/book) first.

This document is a specific set of instructions (and a cheatsheet) for OtagoOpenSource/GamesRepo developers.  It describes the distributed version control, coding and submission system used for this project.  It is assumed that you have git installed on your machine.

# Repository structure

The main repository for this project is the Otago Open Source (OOS) repository located on GitHub at [https://github.com/OtagoOpenSource/GamesRepo.git](https://github.com/OtagoOpenSource/GamesRepo.git).

In order to contribute, you will need to create two other repositories that mirror the main OOS repository.

First, you need to fork the OOS repository to your GitHub account, then clone your forked repository to your local computer.

## Fork OOS/GamesRepo

1. Go to [https://github.com/OtagoOpenSource/GamesRepo.git](https://github.com/OtagoOpenSource/GamesRepo.git) and press the **Fork** button.

2. Follow the instructions, the default options should create a GamesRepo repository at the following location [https://github.com/<your username>/GamesRepo.git](https://github.com/<your username>/GamesRepo.git)

## Clone your GamesRepo fork to your local machine

1. From the terminal on your machine, in the directory where you want to have your game code (repository) to reside, issue the following command
`$ git clone https://github.com/<your username>/GamesRepo.git`

2. A repository will be created in the GamesRepo directory and the latest version of the code will be checked out. 

## Development process workflow

At this point, you should have two copies of the OOS GamesRepo as shown in the figure below. 

![Repository setup](github1.png)

The local repository is where you will do all your development.  Once you're ready to push your changes, you will push the towards your forked repo first and generate a pull request (the details of all of these are given below, this is just a general overview of the system).  Your forked repo on GitHub can be seen by other member of the team, and so having the proposed changes in there will allow others to review your code.  Once the review is complete, you will complete the pull request and your changes will go into the main repository.

On your local machine, you can open the game project in jMonkey SDK by going to the GamesRepo directory where your local cloned repository resides.  Whenever you decide to write/modify code, you should create a branch in your local GamesRepo, and check in those changes as many time as you like.  Once you're ready to.

After you make changes to the code, you can check-in those changes to your local repository.   


![Synchronisation](github2.png)

![Commits](github3.png)