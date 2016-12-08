# Intelligent Agents #

A full download of the project is available at <https://www.dropbox.com/s/ht8buz2spcbykad/Intelligent%20Agents.zip?dl=0>.

The application is built from the same source as is available in the Unity Project folder. The main menu is designed for higher resolutions, so it is recommended to run the application with at least a 1600x900 resolution (though it will work at lower resolutions as well).

## Main menu ##

The Main menu offers a number of different scenario/agent pairs to choose from. The first option for each scenario is a First-person controller, allowing the user to familiarise themselves with the scenario and try the scenario task. The other choices are the various intelligent agents of the scenario. During any scenario run, the Esc key returns you to the main menu.

## First scenario (Shooting) ##

The first scenario is a target practice scenario from a First-person shooter game. The First-person controller allows the user to move around the world, using the WASD keys to move and mouse movements to look around. The left mouse button is used to fire at the targets. The agents, on the other hand, have their movement restricted and can only look around and fire. There are no additional controls available. The score and remaining time are shown at the bottom of the screen.

## Second scenario (Wandering) ##

The second scenario tasks the agent to visit each of the Tool Racks in turn and return a number of tools to it from the vicinity. Some agents in this group offer an additional choice of loading the Normal or the Alternative scenario version. The Alternative version simply moves the Tool Racks and their respective tool spawning zones.

The First-person controller again allows the user to explore the world, similarly to the first scenario (although shooting is not enabled this time). The score and time elapsed are displayed at the top of the screen. In the scenarios with agents the following controls are available:

- **Left mouse button:** Cycles through the 3 available camera types: third person (over the shoulder), isometric, and first person.
- **Mouse movement:** Left and right movement rotates the camera in the isometric view.
- **Mouse scroll wheel:** Zooms the camera in/out in the isometric and third person views.
- **N:** Toggles Navigation display mode. The light blue mesh is the Navigation Mesh of the scenario. Red spheres represent the agent's navigational goals and the red lines represent the agent's current planned path.