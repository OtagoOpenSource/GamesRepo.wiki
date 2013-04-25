# Welcome to the Games Repo wiki! 

All ideas, possible features can be added here.

We decided to try keep things simple first. Starting with a large game would probably by a slow grueling process when most of the time is spent of content creation such as the 3D models, textures, sounds etc.

It would be great if everyone just added their thoughts, ideas or whatever to share and discuss:

[Game Design Document](https://github.com/OtagoOpenSource/GamesRepo/wiki/Game-Design-Document)

So far we have decided to implement a "Space Battle" game. More is explained about the [space game concept here](https://github.com/OtagoOpenSource/GamesRepo/wiki/Game:--Codename-%27Satellite%27).

![Otago Open Source games splash](http://i45.tinypic.com/14v78cm.png)

## Development

If you want to contribute, you may want to take a look at the [instructions](https://github.com/OtagoOpenSource/GamesRepo/wiki/GitHub-Development-Instructions) on our development and version control scheme works over github for this project.

To help you get an idea on our software architecture, refer to the [Software Design Document](https://github.com/OtagoOpenSource/GamesRepo/wiki/Software-Design-Document)

## Jenkins

[![jenkins logo](http://jenkins-ci.org/sites/default/files/jenkins_logo.png)](http://timatooth.com:8080/job/Otago%20Open%20Source%20Graphics/)

Once we begin pushing content to GitHub, we can tell it to sent a notification to a build server to compile the latest updates. Email notifications can be sent out when something breaks the build. This will save testers from needing to compile the game themselves on their computer to run it. Bugs can be referenced to a specific build # which increments after each change in the game. I already have a Jenkins CI server set up ready to go once we have code to build.

For those interested in how it works, jME SDK automatically creates an ant build script when a project is created. When a 'push' is sent to the git repository, GitHub sends a 'service hook' to Jenkins which runs the script immediately and displays the output in a fancy web page. It also archives the jar files and can do post-build steps such as producing a "latest build" download link page.

[Jenkins Build Server](http://timatooth.com:8080/job/Otago%20Open%20Source%20Graphics/)