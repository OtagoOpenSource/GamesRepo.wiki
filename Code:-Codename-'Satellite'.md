## Introduction
Here are the details for the code and how to use it.

## Controls
###Global Controls

**P** Toggle control of the "player"

**O** Toggle the HUDs of planets

###Controls When Not Controlling Player

**WASD** Move the camera around

###Controls When Controlling Player

**W** Move "forward"

**Space** Jump

## Adding Planets
The current code has been designed to work with loading solar systems from a file. At the present time, loading from files is not supported. Instead, the method that will be used to load files simply creates a solar system based on the filename that is passed to the method, currently providing only hard-coded systems. Sending a null string to the method will load the default system.

To add planets, either change the default solar system, add a new system and add planets to that or add a random planet. To do this, first go to the loadSolarSystem() method in the SolarSystem class.

**To modifying an existing system:**

1. Find the condition that matches the system you are after. If file string is null, this creates the default system.

2. Within the condition for the system, use the addPlanet() method to add a new planet. The parameters that are require are the type of planet you are adding, the position of the planet and the initial velocity of the planet. N.B. The types of planets are determined in the loadObjects() method in the ObjectLoader class. The current types are "Earth", "Mars", "Venus", "Sun" and "Player".

**To add a new system:**

1. Add a new condition. For example, if you want to create a new solar system called "Andromeda", add a 'file.equals("Andromeda")' condition to the if statement.

2. Follow the steps for modifying an existing system above to add planets to your new solar system.

**Add a random planet:**

You can left-click to have a random planet added to the current solar system.