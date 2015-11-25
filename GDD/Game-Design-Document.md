# Introduction

-- General information and overview of the game

# Basic concept

Unreal tournament-like match where players battle it out in a multi-planetoid (tiny planets) system. Player's are able to run around a planet, gather resources, travel to other planets, and fire missiles at each other.  Other player starts on another planetoid.  The whole system is in motion, planetoids rotating around some centre of gravity and/or each other.  Last player standing wins.

# Background story

...


# Objective

The ultimate objective of the game is to destroy all the opponents by firing missiles at them.  However, the more immediate objective for the player will be to gather fuel, which is necessary for ability to fire missiles and travel around the planetoid system.  Fuel can be mined on planets - larger planets allow for larger rate of fuel mining.  However, larger planets have larger gravity, and therefore it takes more fuel to achieve escape velocity - for missiles as well as for the players.  It will be important to minimise fuel usage throughout the game, by exploiting gravity of the planetoids for travel (as in, going towards big planet that is not moving fast will take less fuel, because the gravitational pull of that planet acts on the traveler), as well as missile fuel usage (it's easier to hit a big planet than a small one, not just because of the size, but again, because of the gravitational pull).    

The whole point will be to use planetoid dynamics and use the environment to gain good strategic position and minimise fuel spending.  Simple rules of gravity and fuel cost hopefully will allow for complex game play - using gravity assist to travel, send missiles on purpose so that they become satellites (maybe do this around your own planet as a defense).    

# Gameplay and mechanics

The player remains in the bottom centre of the screen, the world moves around as the player navigates around.

Running around planet - player is able to run around the planet.  Keyboard controls for left,right,forward and back, mouse for looking around and aiming the gun, mouse buttons for firing missiles.

Traveling between planets - jumping of planet ignites the jet pack, the movement in space is similar to movement in water - possible to move in 3D.  Going in any direction uses fuel though, especially when making sharp turns, or direction reversals.  Gravity of the planetoids affects player path, so it can be used to advantage when traveling.  It's possible to run out of fuel and become a satellite.  Player can shoot missiles while traveling in space, but Newton's 3rd law of dynamics will apply.

Shooting - missiles can be fired in an direction, with amount of fuel given to the missile controlled (somehow).  So, aiming at a nearby planet that is not moving too fast and giving the missile enough fuel should get the missile on target - exact targeting is not necessary, because planet's gravitational pull will assure missile hits the planet.  Missiles that run out of fuel before they hit anything become satellites.  It's possible to use them to make space travel difficult, as hitting a dead missile still causes damage.  Necessary escape velocity (and thus, amount of fuel) to send a missile of a planet depends on planet's gravity.

Damage - player can be hit directly by a missile, or take damage by being on a planet that's hit by a missile - degree of damage depending how close the player is to the hit.  Player's floating in space can be targeted and fired at, although more fuel might be necessary for this.  Player can also take damage by hitting dead missiles floating in space.

Mining - players can mine planets for fuel.  Larger planets allow mining at a faster rate.  Planets never run out of fuel resources.  

# Game elements

The game will be multi-player, with minimum 2 players (unless we figure out AI part, but probably not at first).  So, the game will be implemented as a server client model.  Given starting conditions, each client can simulate the location of planets.  Player movements and missiles will need to be communicated between the server and the clients.  

## World 

Planets never collide nor change their dynamics.  

Obstacles - various levels can feature different obstacles.  Black holes, which players have to avoid so that they don't get sucked into.  Wormholes, that can be used for teleportation (of missiles and players).  Meteors and comets flying through...

## Characters

Start with single alien character.  However, in the next stage, different races could be developed, with different abilities.  Weaponry might stay the same, but sensing abilities could be different.  So, one race, like humans, perceive the world through visible light.  Maybe other race can see in infrared - easy to spot missile and players, stars, but not black holes and dead missiles.  Maybe a race that perceives gravitational waves - displayed as visual information.  Other ideas?  



## Controls

## Menus    

# Details of level design

## Level 1

## Level 2

# AI 

-- If needed

# Other things

## Planet collisions?

# Artwork

-- Sketches, storyboards

# Music and sounds

-- Describe sounds, music type, mood

# Development Tools

-- Things to help out with development and debugging