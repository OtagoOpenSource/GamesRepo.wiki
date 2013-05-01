#Software Design Document

# Introduction and overview

-- using the jMonkey3D Engine.

# Development setup

-- instructions how to setup development environment (may not be necessary)

# Code layout

## Packages

* nz.ac.otago.oosg.states - state machines that run various part of the game - levels and menus
* nz.ac.otago.oosg.gui - game menus
* nz.ac.otago.oosg.entities - objects and gravity simulation that make up a level
* nz.ac.otago.oosg.support - miscellaneous functions

## nz.ac.otago.oosg.states

This package implements different state machines that control the game.  Currently there are two state machines: one that control game menus and one that simulates a planetary system (the actual game)

### GameState class
Extends jme3's AbstractAppSate

### MainMenuState class
Extends jme3's AbstractAppSate

## nz.ac.otago.oosg.gui

### GuiController class

## nz.ac.otago.oosg.entities

### Celestial class
Extends jme3's Node 

Variables: mass, position, velocity, acceleration - used for placement of the object and simulations

Variables: geo - Geometry that specifies how object looks

Methods: simGrav(tpf) - simulates movement due to gravity of all the children of this node, tpf is the length of time since the last frame, called on every frame update

### Planet class
Extends Celestial

Variables: size 

Constructor: Setup up geo for the look of a planet/sun/etc

### Player class
Extends Celestial

Variables: planet - reference to the planet player is on
Variables: cam/flycam

Constructor: Setup up geo for the look of the player

### Level class

Add planets to the level, background and other objects.

## nz.ac.otago.oosg.support





