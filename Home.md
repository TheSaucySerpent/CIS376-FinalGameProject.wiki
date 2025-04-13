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
1. Create a Canvas (UI -> Canvas)
2. Add an Image to the Canvas named MiddlePoint
    * Scale: (0.05, 0.05, 1)
3. Create the Art folder and add the hole and Knob images from the video (check Bullet Impact Effect video)
4. Drag the knob to the Source Image for the MiddlePoint
5. Download and Add the Unity Legacy Particle Pack to the project (want BulletImpactStone, which is not in newer version)
    * Don't worry if the material is purple, we will create our own material!
6. Drag the BulletImpactStoneEffect to the scene
    * Right click --> Prefab --> Unpack completely (this is so we can make our own Prefab out of it)
7. Expand the Prefab and delete the decal
8. In ImpactDebris on the effect, disable the renderer (don't need extra particles the renderer is creating)
9. On the prefab, change the Life Time for the Decal Destroyer Script to 100 (makes bullet holes stay longer)
10. On the prefab, create 3D object --> Quad, and rename it to BulletHole
    * Remove the mesh collider
11. Inside the materials folder, create a new material called StoneBulletHole
    * Drag the hole picture to the Base Map
    * Workflow Mode: Specular
    * Surface Type: Transparent
    * Render Face: Both
12. Drag the hold image to the Specular Map
    * Important: Make sure the hole image is a Sprite texture type and Alpha is Transparency (in Advanced settings) is checked!
13. Drag the created material onto the BulletHole
    * Change the Offset of the Material to: (-0.04, 0.03)
14. Change Scale of BulletHole to (0.1, 0.1, 1)
15. Set Z position of BulletHole to 0.001 (prevents BulletHole from flickering since it is instantiated on the same face as Target)
16. In the Prefabs folder, create another folder named Effects
    * Drag the BulletImpactStoneEffect into this folder! (Delete the original from the scene)
17. Modify the Bullet script and create GlobalReferences accordingly (see Bullet Impact Effect video or past commits)
18. Add the GlobalReferences script to the GlobalReferences object, set the BulletImpactEffectPrefab to the one made previously

Note: If you get Post Processing errors (Credit to Mike's Code)
    * Package manger --> Unity Registry --> Post Processing --> Update 

19. Create a Grey test material and put it on all of the targets
20. Change aspects of the DummyWeapon
    * Shooting Delay: 0.2
    * Bullet Velocity: 500
21. Remove Trail Renderer from the Bullet Prefab 
22. Increase the mass of the targets to 70 (to account for new velocity)
23. In the BulletImpactHole Prefab, change the smoothness to to 0. This makes it look more realistic

## Shooting at Bottles
---
1. Create a new folder named Models
2. Download this asset from the Unity Store: https://assetstore.unity.com/packages/3d/props/guns/exploding-bottles-255996
    * Add the asset to your project, and drag a Broken Bottle Prefab to your scene. Rename the BrokenBottle to BeerBottle
3. Inside the Bottle, change the name of all the subcomponents to p1, p2, p3 ... and so on
4. Add a Box Collider to the Bottle
5. Select all of the subcomponents and ensure there are Mesh Colliders on them
    * Convex: Checked
6. Ensure that each subcomponent also has a Rigidbody with Is Kinematic checked
7. Create the beer bottle script (see past commits or watch Mike's Shooting At Bottles video)
    * Add proper handling for when a bullet is hit in the Bullet script as well (Don't destroy the bullet!)
8. Add the BeerBottle Script to the Bottle, and create the BeerBottle Tag (make sure to add it to the Bottle!)
9. Drag p1, p2, p3 ... to the All Parts List for the Bottle
10. Make a Prefab out of the bottle
11. Can choose to make new material for the BeerBottle like in video, or simply keep the one that the asset came with, which I like.
12. Test and have fun destroying the bottles!

## Weapon Models
---
1. Download the following asset pack (free): https://assetstore.unity.com/packages/3d/props/guns/low-poly-weapons-vol-1-151980?aid=1011lu5No
    * Add the asset pack to your project
2. Add the M1911 to the Scene, and Unpack the Prefab Completely
    * Select all the subcomponents of the pistol and add the material from the asset pack to it so that it looks colored properly
3. Drag the Pistol inside the Player component - move to right of camera to make it look like the pistol is in the right hand
    * Change the scale of the Pistol as desired - I have mine at (3, 3, 2)
4. Drag the BulletSpawn from the DummyWeapon to the Pistol component and adjust properly
5. On the DummyWeapon, click the three dots on the Weapon script and click Copy Component
    * On the Pistol, click the three dots again in the Inspector and click Paste Component as New (This copies the component with all the settings as before)
6. Delete the DummyWeapon
8. Add a Box Collider to the Pistol
9. Change the scale of the bullet hole in the bullet class (see code changes or look up how to use hole.transform.localScale)
10. Change the Weapon script on the pistol to have the following settings:
![image](https://github.com/user-attachments/assets/8cf6eb83-1a10-4193-a25d-0741a397c054)
11. Create a Prefab out of the Pistol by dragging it into the Prefab folder
    * Since the weapon is now a prefab, it cannot recognize the PlayerCamera in the Weapon script (Instantiating the Weapon prefab potentially at runtime and need a better way to refer to the camera)
12. Change the Weapon script by instead getting the main camera
![image](https://github.com/user-attachments/assets/edde7b41-3b02-487c-b201-0f0f3832157c)
13. Go to the BulletImpactStoneEffect and remove the impact debris particle system from ImpactDebris
    * On the top level of the effect, copy the particle system from there, move it back to ImpactDebris, and then disable it (will enable again later, but for now it doesn't look good with that sandy effect on everything. Remember to delete the one you copied from at the top level.
14. Rename the top level effect to BulletImpactEffect and the lower to StoneImpactDebris, since in the future this will be used for different kinds of debris effects (glass, stone, wood, etc).

## Weapon Sound, Muzzle & Animation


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

https://www.youtube.com/watch?v=aeB3bNZd2X0&list=PLtLToKUhgzwm1rZnTeWSRAyx9tl8VbGUE&index=4

**Shooting at Bottles**

https://www.youtube.com/watch?v=0FGAuMDc2E8&list=PLtLToKUhgzwm1rZnTeWSRAyx9tl8VbGUE&index=12

**Weapon Models**

https://www.youtube.com/watch?v=nbRQ_aiAwW8&list=PLtLToKUhgzwm1rZnTeWSRAyx9tl8VbGUE&index=6

**Weapon Sound, Muzzle & Animation**

https://www.youtube.com/watch?v=HnTYYwVWBZg&list=PLtLToKUhgzwm1rZnTeWSRAyx9tl8VbGUE&index=7
