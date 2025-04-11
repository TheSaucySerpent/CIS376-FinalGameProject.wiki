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
1. Create a Cube on the player named DummyWeapon
    * Change the scale to (0.15, 0.15, 1) so that it looks more like a gun
2. Position the gun so that you see it with the camera
3. Create the Weapon script (look at Basic Shooting video in References or Previous Commits)
4. Create a Capsule named Bullet
    * Change the scale to (0.002, 0.002, 0.01) so that it looks more like a bullet
5. Add a Rigidbody to the Bullet with the following changed settings
    * Mass: 0.3
    * Interpolate: Interpolate
    * Collision Detection: Continuous Dynamic
    * Constraints: Freeze (X, Y, Z) Rotation
6. Create the Bullet Script (look at Basic Shooting video in References or Previous Commits)
7. Put the Bullet script on the Bullet, and make it into a Prefab (put in Prefab folder) - delete the original from the scene
8. On DummyWeapon, create an empty object named BulletSpawn 
9. On DummyWeapon, drag the appropriate information to the fields for Bullet Prefab and Bullet Spawn
10. Add a Trail Renderer to the Bullet prefab (See Basic Shooting video, Previous Commits, or Bullet's section on Wiki)
11. Create a wall with 3 targets: Red, Green, Blue
12. Create a test folder inside materials and inside add the BulletTrail material and materials for RGB
13. Create the Target tag and add to the three targets

## Advanced Shooting
---
1. Delete all the targets except the red target, and take it out of the wall object
2. Make the wall shorter, and set the red target on top of it
3. Add a Rigidbody to the target, and change the mass to 15
4. duplicate a few more targets on the wall
5. In the dummy weapon, increate the bullet velocity to 100
6. In the bullet script, add another check for if a bullet hits a wall, destroying the bullet if so
7. Tag the wall with "Wall"
8. Add shooting modes to the Weapon script (check previous commits or see Advanced Shooting video)
    * Now we have something that allows us to tailor make different weapons! (Some more fine-tuning needed)
![image](https://github.com/user-attachments/assets/5ba7756a-95b3-4523-b861-6ff0794d51fb)

## Bullet Impact Effect
---


# References
---
Credit to Mike's Code for this tutorial, please Subscribe to him and like his videos!
https://www.youtube.com/@Mikes-Code

**Basic Movement:**
https://www.youtube.com/watch?v=swOfmyJvb98&list=PLtLToKUhgzwm1rZnTeWSRAyx9tl8VbGUE&index=1
**Basic Shooting:**
https://www.youtube.com/watch?v=woXLV8cIe7s&list=PLtLToKUhgzwm1rZnTeWSRAyx9tl8VbGUE&index=3
**Advanced Shooting:**
https://www.youtube.com/watch?v=xgOJwDSARmo&list=PLtLToKUhgzwm1rZnTeWSRAyx9tl8VbGUE&index=10
**Bullet Impact Effect**
