# Welcome to the Games Repo wiki! 

All ideas, possible features can be added here.  It would be great if everyone just added their thoughts, ideas or whatever to share and discuss.  So far we have decided to implement a "Space Battle" game. More is explained about the [space game concept here](https://github.com/OtagoOpenSource/GamesRepo/wiki/Game:--Codename-%27Satellite%27).

## [Game Design Document](https://github.com/OtagoOpenSource/GamesRepo/wiki/Game-Design-Document)

## Development

### Version Control

If you want to contribute, you may want to take a look at the [instructions](https://github.com/OtagoOpenSource/GamesRepo/wiki/GitHub-Development-Instructions) on our development and version control scheme works over github for this project.

### Game Engine

The game is written in Unity.  The project to open in Unity Editor is the ```Satellite``` directory in the root folder of the repository.  Code is written in C#.    

Right now the project is in the prototype stage.

## Prototypes

### Avatar movement

In Unity Editor load the AvatarProto scene from ```Assets/Scenes```.  This prototype implements a basic avatar running around planetoid.  The avatar is based on Unity's ThirdPersonController package from standard assets.  It's been modified so that gravity points towards the centre of the planetoid as the avatar runs around the planet. 

A simple planetary system is implemented as well, based on the version than way back in jMonkey.  This one uses Unity's game object hierarchy to figure out centers of attractions for different planetoids.  This makes the simulation slightly easier, as it was found previously that doing realistic, all body computation for gravitational forces makes for very unstable planetary systems.

Controls - AWSD for movement, SPACE to jump.   

![](https://github.com/OtagoOpenSource/GamesRepo/wiki/images/avatarproto1.png) 



