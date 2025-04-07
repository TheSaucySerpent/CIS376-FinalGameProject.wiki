Welcome to the CIS376-FinalGameProject wiki!

Credit to Mike's Code for this tutorial, please Subscribe to him and like his videos! 
https://www.youtube.com/@Mikes-Code

# Tutorial
---
## Basic Setup
---
1. Create a new Unity Project. We used Universal 3D as the template, but you can use whatever you like.
2. In the fresh project, create the following empty folders that will be useful later:
    * Materials
    * Scripts
    * Prefabs

## Initial Movement
---
1. Create a plane, and name it Ground.
2. Create an empty object, and name it Player
3. Add Character Controller to the Player, and change these settings:
    * Step Offset: 0.7
    * Height: 3.7
4. Inside the Player object, make a cylinder and name it Body
    * Change the scale to (1.2, 1.8, 1.2)
5. Inside the scripts folder, create the MouseMovement and PlayerMovement scripts (look at Basic Movement video in References or Previous Commits)
6. Move the camera to the desired position
7. Create an empty object named GroundCheck and move it to the bottom of the Player
    * Drag a reference to the Player movement script
    * Create a Ground layer and set the Ground Mask to be the Ground layer
8. Set the layer of the Ground object to Ground

## Initial Shooting 
---

# References
---
Credit to Mike's Code for this tutorial, please Subscribe to him and like his videos!
https://www.youtube.com/@Mikes-Code

**Basic Movement:**
https://www.youtube.com/watch?v=swOfmyJvb98&list=PLtLToKUhgzwm1rZnTeWSRAyx9tl8VbGUE&index=1
**Basic Shooting:**
https://www.youtube.com/watch?v=woXLV8cIe7s&list=PLtLToKUhgzwm1rZnTeWSRAyx9tl8VbGUE&index=3
