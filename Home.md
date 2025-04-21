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
1. Find the muzzle flash effect from the Unity Effects Pack and drag it into the scene
    * Unpack it completely (so it doesn't affect actual Prefab)
2. Drag the muzzle flash into the bullet spawn
    * Set the position to be 0 to make the muzzle flash in the middle of the barrel / where the bullet spawn is
    * Scale the muzzle effect to (2, 20, 20)
    * Change the Max Particles to 500
3. Activate the muzzle effect through the Weapon script when the Weapon is fired (see past commits or Mike's video - very simple line of code to play the effect)
    * Drag the effect onto the script in the inspector
4. Hit Ctrl + 6 to open the Animation window
    * While selecting the Pistol, Create a new animation placed in a new folder named Animations, and call the file idle_M1911 (or the name of whatever gun you are making for clarity)
5. Start recording a new animation, and click on the 30 frame mark. Enter a higher y position as desired to make the weapon sway up (notice it will create the start for you). Move the weapon then back down to the original spot at the 60 frame mark, and stop the recording
6. Click the dropdown triangle on the Animation window. Click create a new clip, and name it recoil_M1911 (or the name of your gun)
    * Click record, and at the 5 frame mark apply rotation to make the gun kick up and then back down (this may need some tweaking to look good)
7. Open the Animator screen
    * Make the idle animation the default, and then create a transition to and from recoil
    * Make a new trigger parameter (on the left side) named RECOIL - needs to be the same for all weapons for consistency and triggering!
    * Set the condition on the transition from idle to recoil to be the RECOIL parameter
        * Disable Has Exit Time so that there is not a delay before returning back to idle after the recoil
8. Implement the idle and recoil animations in the weapon script (see past commits or video)
9. Click on the recoil animation in Unity and disable Loop Time
10. In the animator, click on the idle animation and reduce the speed to make it look more natural (0.5 is what I used)
11. Create an empty object named SoundManager and create an empty script on that with the same name. This is a Singleton like GlobalReferences but will be used to play the desired sounds. Make it according to the video or based on my past commits, but basically the general idea is to have an audio source and play it when the gun is fired. To do so, this needs to be public so that you can simply drag the desired audio source for the 1911 into the inspector.
12. On the SoundManager, add an Audio Source
13. Create a new Folder in Assets named Sounds
14. Download a shooting sound of your choice (Mike's video has one for free in the description)
    * Add this sound to the Sounds folder, drag it to the Audio Resource for the Audio Source, and then drag the Audio Source to the Script
    * Disable Play on Awake so that the gunshot doesn't go off as soon as you start the game! This will scare you if you forget...
15. In the Weapon script, trigger the sound to play when the weapon is fired!
![image](https://github.com/user-attachments/assets/d412afa7-174e-46b3-a308-6fb50594bdf4)

## Reloading The Weapon
---
1. Add the following to the Weapon script

![image](https://github.com/user-attachments/assets/ed5735d4-7a4d-432d-89d3-37230d52e029)

2. Make the bullets left to be the magazine size on Awake (since the gun hasn't been fired yet)

![image](https://github.com/user-attachments/assets/fed1043f-bc5b-4514-9314-c390043647a6)

3. Decrement the amount of bullets left each time the weapon is fired (when FireWeapon is called)
4. Add the following methods for reloading 

![image](https://github.com/user-attachments/assets/558c67c9-e0c3-45bf-9b53-616150895532)

5. Add the following to Update to allow manual reloading:

![image](https://github.com/user-attachments/assets/f1ee0c02-bb09-47b6-94a7-705aec13fa81)

6. Can also add this for automatic reloading if desired!

![image](https://github.com/user-attachments/assets/cf41b27d-1a0e-4d86-bebf-75677a0dbb9c)

7. We want UI for how many bullets we have left, so add the following to the weapon class and make sure to have the namespace TMPro: 

![image](https://github.com/user-attachments/assets/3c6710e2-dea2-45a1-852c-45e88d5c57ef)

8. Change the Update method to also update the UI (can do either approach, I personally don't like his method because then you need to worry about divide by 0 errors)

![image](https://github.com/user-attachments/assets/0827de3c-d419-4e10-9879-75ad50fac6a8)

9. Change the Weapon script for the M1911 accordingly 

![image](https://github.com/user-attachments/assets/f6e3d13c-b9f9-4e41-9217-99b0997c7321)

10. Create a UI canvas and inside place a Text Mesh Pro
    * Change the Canvas Scaler to us the Scale With Screen Size UI Scale Mode
11. Click on the TMP and move it to the bottom right of the screen (or where you desire). Also click on the Rect Transform and anchor it to that same location
12. Change the alignment so that the text is both horizontally and vertically centered
13. Change the text to Bold if desired and make the default text 0/0
14. Create an empty component named AmmoManager. This will be a Singleton to handle managing the ammo UI so that it can be done for a variety of weapons easily and consistently using one Ammo Display rather than many.
    * Add the AmmoManager script, and make the necessary code changes to it and the weapon script based on the video or past commits to move the Ammo Display from the weapon script to the singleton.
15. Drag the TMP to the Ammo Display field on the Ammo Manager script
16. Make this change to the Update method of the Weapon script to prevent being able to shoot while having 0 bullets!

![image](https://github.com/user-attachments/assets/5a632d5e-df23-41c6-8b49-c6065c2bf8fa)

17. Import the reload and empty magazine sounds from Mike's video and place them in the sounds folder
18. Create 2 new audio sources in the SoundManager script
    * Add the audio clips to them and add them to the SoundManager script. Make sure to disable play on awake!
19. Modify the weapon script to play these new sounds when the gun is empty and shooting, and when the player reloads. The duration of the sound corresponds to the time of the reload to match!
20. Disable automatic reloading for now so you can hear the empty clicking sound better!

## Adding a New WeaponSpawn, and move the M1911 into it
---
1. Create an empty object in the Player object called WeaponSpawn. Drag the M1911 into it.
2. From the weapons pack you are using, drag an assault rifle into the WeaponSpawn object. Make sure you fix the textures if needed.
3. Unpack the prefab completely and name it as desired
4. Move the weapon to look the way you want when you equip it (you can toggle the active state of the pistol to see without the pistol in the way)
5. Copy the BulletSpawn into the assault rifle
    * Position it at the tip of the assault rifle
6. Add the Weapon script to the weapon
7. Add an Animator to the weapon. Create the idle animation for it the same way as the pistol.
8. Make sure there is a Box Collider on your gun
9. Create the recoil animation for the assault rifle. This should be very quick (around 10 frames), and instead of rotating up like the pistol should kick back towards the player.
10. Create the reload animation for the assault rifle. To do this, at the 30th frame make the magazine go down a little, then at the 31 frame deactivate it, and reactivate it at the 35th, then at the 60th frame, have it go back to the original position. This will mimic a reloading animation where the old magazine is dropped and a new one is inserted.
11. Duplicate the animator or the pistol for the assault rifle
    * Drag it to the Animator Controller on the assault rifle
12. In the animator, drag the appropriate animations to the Motion slots for the assault rifle
13. Drag the reload animation into the animator window
14. Create a new trigger named RELOAD
15. Create a transition from idle to reload and from reload back to idle
    * On the transition from reload back to idle, set the exit time to 0
    * On the transition from idle to reload, fully disable exit time, set the transition duration to 0, and add the RELOAD trigger condition
16. Change the settings for the Weapon script for your weapon as you see fit.

![image](https://github.com/user-attachments/assets/9c1096c5-dc1f-4e9e-ad34-3e399af54325)

17. Trigger the reload animation in the reload method. Don't worry, this will not crash your game with the pistol, it will simply throw a warning saying that the trigger doesn't yet exist for it!

![image](https://github.com/user-attachments/assets/7025cbe2-3cdb-47eb-a4ca-1c70de328155)
 
18. Add the following code for being able to tell which gun the weapon script is on. This will be used for playing weapon specific sound effects.

![image](https://github.com/user-attachments/assets/090d1030-e0b3-4f07-898b-0b0d2946ad64)

19. Add the following code to the SoundManager script for playing the appropriate sounds when shooting or reloading

![image](https://github.com/user-attachments/assets/6ef0c893-351d-4877-b277-51bc3073ac4d)

![image](https://github.com/user-attachments/assets/787a7297-13fc-4dc0-817f-d13a3c51826e)

20. Change the weapon script to instead call the above methods rather than hardcoding the sound to the M1911 sounds

21. Create the audio source variables for the shooting and reloading of the assault rifle, and call them accordingly in the previously created methods.

22. Download the assault rifle shooting and reload sounds from Mike's video, and add them to the audio sources

23. Drag the audio sources to the appropriate variables in the AudioManager script
    * Now things are working, but there's one big issue: the sound of the next shot will immediately cancel the previous one! We want it to complete before going to the next one. This is the main issue with playing multiple sounds on the same channel (which will be fixed later)

24. To fix the audio issue, we will use PlayOneShot(), which needs an AudioClip to use in order to only play the sound once at a time. Make the following code changes (note that even though the pistol doesn't need this because it is single shot, we do so for consistency):

![image](https://github.com/user-attachments/assets/d806f407-4f98-4f67-aefe-39e32c850b43)

![image](https://github.com/user-attachments/assets/b5584129-59a3-429f-baac-9e9a3aa95759)

25. It's inefficient to play the sounds that will never happen at the same time (shooting pistol and assault rifle) on different channels. Make the following code changes to instead only play on one channel (rename pistol shot channel to ShootingChannel and delete other variables and move things around as shown. Can look at past commits or tutorial video on Mike's page):

![image](https://github.com/user-attachments/assets/3e7407d8-b5cb-4b17-96e0-b59443baca38)

26. Now you can use the same channel for the shooting (can do the same process with the reloading if desired!):

![image](https://github.com/user-attachments/assets/88aef3f7-ee65-450f-a521-4f92cabae227)

27. Delete all the audio sources on AudioManager
    * Create an empty audio source and drag it to the script for the ShootingChannel
    * Adjust the rest of your script as needed depending upon if you moved everything to one channel or kept things separate. I personally decided to move everything to one channel because it seemed cleaner.

28. Test and create a prefab out of your assault rifle. Congrats, you now have another weapon!

## Picking Up & Switching Weapons
---
1. We are going to be following the approach that Call of Duty, Battlefield, etc follow where you can only carry 2 weapons: a main and a side weapon. To do this, create two empty objects in WeaponSpawn named WeaponSlot_1 and WeaponSlot_2
2. Make sure that your weapons are saved to their prefabs. To do this, click on the overrides tab for the prefab on each weapon in the scene and make sure all the changes are applied to the prefab. Now that they are saved, you can delete them from your scene!
3. Drag the weapon you want the player to pick up into your scene. Position it as desired.
4. Since the position of the weapon in the scene is different than when the player is holding it, we need some way to save the desired position when the player picks up the weapon to make it look natural. To fix this, add the following to the Weapon script:

![image](https://github.com/user-attachments/assets/09aa10c4-7174-49a4-85ab-9ed90566bca1)

5. Copy the prefab values for position and rotation into the appropriate Vector3 (do this directly on the Prefab!)
6. If you want to be able to reuse the ground weapon position, you can make a new prefab out of that as well and then safely delete the original prefab.
7. On this prefab, disable the animator component so that it is not moving while on the ground
8. To pick up weapons, we need some sort of interaction/selection manager. Create an empty object called InteractionManager and a script with the same name. Make InteractionManager a singleton in the same way as previous singleton scripts.
9. Add the following update code to print a message whenever a gun is hit with a raycast (you should now see this message printed when you look at the weapon)

![image](https://github.com/user-attachments/assets/971164ac-d41b-4363-a88e-90595ea7ea3a)

10. Add the Quick Outline asset pack from the Unity Store to your assets & import it into the project
11. Add the Outline script from the package to the weapon. The weapon should now be outlined all the time, but we only want it to be outlined when we look at it. To do this, disable the script. We will reenable it manually inside the code.
12. Add the following to the InteractionManager script

![image](https://github.com/user-attachments/assets/3081fe32-c641-46e9-b9c1-ea9479380057)

![image](https://github.com/user-attachments/assets/c0d42a73-8d89-41ee-9d81-3631da890486)

13. If you've been testing the game up to this point, you've probably noticed that even though the weapon is not in your hand, you can still shoot and reload it as if it was! Add the following to the Weapon Script (and then put everything in the Update method in a conditional based on this):

![image](https://github.com/user-attachments/assets/64abb882-5219-4400-af7f-06dcf5ed637c)

14. Create another Singleton named WeaponManager and add the following:

![image](https://github.com/user-attachments/assets/37d2a498-9d8c-449f-b535-8a3c99334bff)

15. Add the following to the Weapon Script:

![image](https://github.com/user-attachments/assets/cd884ed4-5f26-4d9a-95fc-f591e3d9175c)

16. Instead of destroying the weapon, we want it to move it to be a child of 1 of the 2 weapon slots. To do this, modify WeaponManager as shown:

![image](https://github.com/user-attachments/assets/38437598-cbf8-4a2d-b77a-23d8426fa97d)

17. In Unity, drag the two weapon slots to the weaponSlots list

18. Add the following to tell which slot is active:

![image](https://github.com/user-attachments/assets/d42738d4-0550-4bbf-8da6-822205db3c65)

![image](https://github.com/user-attachments/assets/cb3efa24-0494-4de5-82e3-05017f25b328)

![image](https://github.com/user-attachments/assets/0aa64512-4c5e-4ab1-804d-fa72d5c7d267)

19. Now we want to pick up the weapon and put it in the proper weapon slot:

![image](https://github.com/user-attachments/assets/0cf88f98-75e8-42b5-adad-d518bd40f0cd)

20. We want to handle the case where we already have a weapon and attempt to equip it. To do this, make the following code changes:

![image](https://github.com/user-attachments/assets/a820ef68-51ea-41ee-ad31-f5cae2c8e628)

![image](https://github.com/user-attachments/assets/aceaba36-23cf-41e1-a500-96299a8469f4)

21. Test that the previous code changes work by duplicating the pistol and switching between them! We will tweak the assault rifle later to ensure it works, but for now this is a simple way to test things. If you test it you'll notice that the picked up weapon still has the outline, which looks weird and is causing the muzzle flash to also behave strangely since it gets outlined as well. To Fix this, make the following change to Update in the InteractionManager script (under the comment, where we chick if the weapon is already active):

![image](https://github.com/user-attachments/assets/1143e09f-5e8f-4e28-8642-fd0f72a89aa0)

22. Next, we want to be able to switch weapons and carry more than one. To do this, add the following method to WeaponManager

![image](https://github.com/user-attachments/assets/a7d0b8e2-58ea-47dc-8492-ba532c558ed4)

23. Add the following to the Update method as well to allow for weapon switching by pressing 1 or 2

![image](https://github.com/user-attachments/assets/de9c99ec-321d-470f-8ef8-94e41d049eee)

24. Now we want to fix the WeaponManager so that it enables the animation of the weapon when it is picked up. To do this, add the following to the end of the AddWeaponIntoActiveSlot method (it will show as an error, but continue to next step and I will explain):

![image](https://github.com/user-attachments/assets/e74a3307-9ada-4efc-b40d-082559a4f315)

25. The reason for an error in the previous step is because the reference to the animator in the Weapon script is private:

![image](https://github.com/user-attachments/assets/9ae78ea3-c7b2-497c-a000-410b02fce4f8)

To fix this, we need to change that. However, we also don't want it to be public, because then it could be changed in the Unity inspector, which we don't want. We simply want to be able to refer to this reference in other scripts. Luckily, there is an easy way to do this, and that is by declaring it as an internal variable:

![image](https://github.com/user-attachments/assets/0fd14915-fbff-4fdb-9f22-b38381729124)

The error should now from the previous step should now disappear!

26. Add this to the DropCurrentWeapon to ensure the weapon's animations are disabled again when you drop the weapon!

![image](https://github.com/user-attachments/assets/4ac6b723-626e-4b21-8196-630272b08839)

27. Now that animations are enabled, you're going to notice that you're getting weird behavior whenever you shoot or reload the weapon. This is because the animations are based on the original values of the transformation matrix, causing the weapon to move to a strange and undesirable position/orientation. First, delete the extra pistol that you added previously for testing. Then, change the animations through the animation tab so that they use their spawn position/rotation values rather than the current position/rotation of the weapon. Move the weapon back to the root of the scene and now the animations should look correct. Make sure you apply these overrides to the Prefab so that it applies the changes you made to all pistols you use, not just the one you have in your scene!

29. Add the assault rifle to your scene. Set the Spawn Position and Spawn Rotation, disable the Animator, and add the Outline script (make sure this is disabled as well).

30. The last thing we need to do is fix the animations for this weapon as well. Repeat the same process as above for the assault rifle, and apply the override changes to the prefab!

31. Mike informed me through his video of a bug that can occur if you switch weapons too fast with ones on the ground, causing the weapon to be outlined even in your hand. To fix it, simply making the following code change to the Weapon script's Update method:

![image](https://github.com/user-attachments/assets/0761419c-b7f6-4a7c-9eba-6f330dc6d658)

## Fixing Weapon Clipping & Adding Basic UI

1. Inside the Player --> Main Camera, create another camera named WeaponRenderCamera
    * Add this camera to Main Camera's stack

2. Create a new layer named WeaponRender

3. Change WeaponSpawn, and both weapon Prefabs to the WeaponRender layer

4. Inside the main camera --> Rendering, remove the culling mask for the WeaponRender layer

5. On the WeaponRenderCamera, select nothing for the culling mask except the WeaponRender layer
    * In projection, change the Near Clipping to 0.1
    * Delete the Audio Listener since we already have one on the main camera
    * Change the Render Type for the camera to be an overlay

6. Delete the text representing the ammo count of the weapon from the canvas

7. Download the following zip file for the [WeaponUI](https://drive.google.com/file/d/1EydgSU-moIAvOwXjG9b9aQpI3J155OXi/view)

8. Go to assets --> import package --> custom package and select the package from the unzipped folder. You should now see it inside the assets folder.
    * Drag the weapon panel onto the canvas in the right hand corner
    * anchor the weapon panel to the bottom right corner

9. Download and add the [FPS Icons Pack](https://assetstore.unity.com/packages/2d/gui/icons/fps-icons-pack-45240?aid=1011lu5No) to the project.

10. Download the [Transparent Sprite](https://drive.google.com/file/d/13BOsytF2tgYPXOMAO5rjyLis8CFVZJM0/view) and add it to Assets-->Art
    * Change the texture type to be a sprint and make sure alpha is transparent is checked
    * Change the Sprite Mode to single

11. Rename AmmoManager to HUDManager, since it will be doing more than just updating the ammo
    * Remove the AmmoManager script and create a new one named HUDManager
    * Delete the AmmoManager script

12. Make HUDManager into a Singleton

13. Change the font type of the TotalAmmmo and MagazineAmmo to the default, since the imported one is blocky

14. Add the following references to the different components of the WeaponPanel

![image](https://github.com/user-attachments/assets/4e8cb67d-1f61-4029-a732-e21873c2b128)

15. You should now be seeing the following error in Unity: 

![image](https://github.com/user-attachments/assets/cf9ce94a-42e0-4b43-931c-a0f258997601)

To fix this, delete the following from the Weapon script:

![image](https://github.com/user-attachments/assets/7db69d33-1b10-4fad-9d42-556cf8323cf1)

16. Drag the proper components of the WeaponPanel to the HUDManager script: 

![image](https://github.com/user-attachments/assets/c78ce065-5269-45f5-b2ad-7efb2df8db4e)

17. Create the following methods inside HUDManager:

```C#
public void Update() {
    Weapon activeWeapon = WeaponManager.Instance.activeWeaponSlot.GetComponentInChildren<Weapon>();
    Weapon inactiveWeapon = GetInactiveWeaponSlot().GetComponentInChildren<Weapon>();

    if (activeWeapon) {
        // set the bullets left and total ammo accordinly
        magazineAmmoUI.text = $"{activeWeapon.bulletsLeft}";
        totalAmmoUI.text = $"{activeWeapon.magazineSize}";

        // set the ammo type sprite
        Weapon.WeaponModel model = activeWeapon.thisWeaponModel;
        ammoTypeUI.sprite = GetAmmoSprite(model);

        activeWeaponUI.sprite = GetWeaponSprite(model);

        if (inactiveWeapon) {
            inactiveWeaponUI.sprite = GetWeaponSprite(inactiveWeapon.thisWeaponModel);
        }
    }
    else {
        magazineAmmoUI.text = "";
        totalAmmoUI.text = "";
    }
  }

  private Sprite GetWeaponSprite(Weapon.WeaponModel model) {
    // instantiate the proper weapon sprite
    switch (model) {
        case Weapon.WeaponModel.PistolM1911:
            return Instantiate(Resources.Load<GameObject>("PistolM1911")).GetComponent<SpriteRenderer>().sprite;
        case Weapon.WeaponModel.RifleM4_8:
            return Instantiate(Resources.Load<GameObject>("RifleM4_8")).GetComponent<SpriteRenderer>().sprite;
        default:
            return null;
    }
  }

  private Sprite GetAmmoSprite(Weapon.WeaponModel model) {
    // instantiate the proper ammo sprite
    switch (model) {
        case Weapon.WeaponModel.PistolM1911:
            return Instantiate(Resources.Load<GameObject>("Pistol_Ammo")).GetComponent<SpriteRenderer>().sprite;
        case Weapon.WeaponModel.RifleM4_8:
            return Instantiate(Resources.Load<GameObject>("Rifle_Ammo")).GetComponent<SpriteRenderer>().sprite;
        default:
            return null;
    }
  }

  private GameObject GetInactiveWeaponSlot() {
    // loop through all weapon slots (2) and return the inactive weapon slot
    foreach (GameObject weaponSlot in WeaponManager.Instance.weaponSlots) {
        if (weaponSlot != WeaponManager.Instance.activeWeaponSlot) {
            return weaponSlot;
        }
    }
    // this will never happen, but something needs to be returned
    return null;
  }
}
```

18. Create a folder named Resources inside the Assets folder

19. Open the FPS icons pack and drag the desired gun & bullet images into the scene.
    * Drag these from the scene into the Resources folder
    * Delete the images from the scene
    * Rename the images in the folder according to what you called them in the script

20. Drag the transparent sprite onto the Source Image for AmmoType, ActiveWeapon, an InactiveWeapon
    * Make sure Image Type is Simple and Preserve Aspect is checked
    * Notice the InactiveWeapon has a grey colored applied to it to make it dim compared to the ActiveWeapon

21. Add the following to the HudManager script, and drag the transparent image to this field in the inspector

![image](https://github.com/user-attachments/assets/00799401-88bb-4ee5-8877-2a5f26ad9a1c)

21. Make the following changes to the else in update to set the sprites to this transparent sprite:

![image](https://github.com/user-attachments/assets/f2b74a3e-b5c1-4218-b43b-34de828c8f5f)

22. Set the default text for MagazineAmmo, TotalAmmo, TacticalAmount, and LethalAmount to 0. Make sure all the text uses the default font or one that works rather than being blocky!

23. Make the text for TotalAmmo more grey/transparent to make the user visually prioritize the active ammo count and provide a nice contrast between them. 

EDIT: I think Mike may have done the weapon and ammo sprites the wrong way. If you drag the whole prefab they will be instantiated in the game world and able to be seen not just on your screen, but in a physical location in the world. Since this is not what we want, I did a little bit of digging and found a commenter who fixed the issue by copying just the sprite to the Resources folder rather than the whole prefab. Do this for everything that was in Resources using CTRL+C & CTRL-V with the prefabs in the icon pack. You want the flat sprite images, not the angled looking prefabs:

![image](https://github.com/user-attachments/assets/5c6234b7-81dd-47d8-b836-b916b06e1d09)

Then, change all areas where we load a sprite to return the loaded sprite rather than instantiating a GameObject:

![image](https://github.com/user-attachments/assets/460c3ff2-57a0-4856-a3c8-e9068ace73d8)

![image](https://github.com/user-attachments/assets/4be57375-3857-47d6-9a1d-3eaaabe20cd7)

You should no longer see the sprites get added to the GameWorld with these changes. I'm not sure why Mike did it the way he did, but this way seems to be better.

## Picking Up Ammo

1. Download the following asset pack for the ammo boxes: 

https://assetstore.unity.com/packages/3d/props/ammo-157327

Fix the texture / material and drag it into the scene. Make sure the changes are applied to the original prefab. Also make sure the Ammobox has a Box Collider, or the outlining we're about to do won't work!

2. Create a new script named AmmoBox

3. In the InteractionManager script, add the following to mimic what we did for hoveredWeapon:

![image](https://github.com/user-attachments/assets/6b96f060-a63f-44fb-acb4-5ee5bc771d76)

![image](https://github.com/user-attachments/assets/ed96b348-811d-4ef8-a8dc-08c336b84251)

4. Now create the method for picking up ammo in WeaponManager:

![image](https://github.com/user-attachments/assets/27baf56e-2f1c-417c-a5af-428deec8c10c)

5. Add the Outline script to the Ammo Box
    * Make sure it is disabled to start

6. Unpack the ammo box as a prefab and rename it to "M4_8Ammo, or a relevant name depending on your assault rifle name.

7. Add the following to the AmmoBox script:

![image](https://github.com/user-attachments/assets/edec76ca-0090-4459-bc4c-bf811e2b81e1)

8. In the WeaponManager script, instead of passing `objectHitByRaycast.gameObject.name`, pass the hoveredAmmoBox component:

![image](https://github.com/user-attachments/assets/268c9c8c-ea69-421d-85ae-9e83670e5544)

Then in the WeaponManager script, change the PickupAmmo method accordingly: 

![image](https://github.com/user-attachments/assets/ec56bc6f-368f-4f2b-b173-04332cc2c909)

Now add the following to WeaponManager for the different types of ammo that the player has:

![image](https://github.com/user-attachments/assets/48fb1dd2-fd2d-44fa-b6d8-a66f37c57b4b)

Go back to PickupAmmo and change it to add the picked up ammo to the proper variable:

![image](https://github.com/user-attachments/assets/e3e6134e-956e-422a-848f-37ae661b9ee2)

Ensure that the AmmoBox is destroyed when it is picked up, otherwise the player may be able to infinitely pick it up:

![image](https://github.com/user-attachments/assets/e4fb65ef-c383-4969-a993-40af5487aa6a)

Also need to make sure we only allow reloading if the weapon has ammo: 

![image](https://github.com/user-attachments/assets/7b4fe9ce-e43b-4cb6-b68b-c77e626291bc)

Now create the method to return the appropriate total ammo based on the weapon model:

![image](https://github.com/user-attachments/assets/dd4f537c-556a-433f-9e6f-4f67a3a3e35f)

Now we need to change ReloadCompleted to reload based on the amount of bullets left:

![image](https://github.com/user-attachments/assets/a98237ae-0a0f-468b-a67b-73fd43a78112)

Now in WeaponManager we create the DecreaseTotalAmmo method:

![image](https://github.com/user-attachments/assets/6bbb6481-f4cc-4aed-b7db-064fe90e84d7)

9. Finally, we want to display the total amount of bullets left rather than the magazine size. First move CheckAmmoLeftFor into WeaponManager:

![image](https://github.com/user-attachments/assets/44028f30-8228-4b66-aca8-a7734053012e)

Now change TotalAmmoUI to display the amount of ammo left for that weapon:

![image](https://github.com/user-attachments/assets/ab71186f-640a-45eb-81c3-fb519492fcf9)

References to CheckAmmoLeftFor in the Weapon Script now need to refer to the WeaponManager Singleton instance, since we moved the method there:

![image](https://github.com/user-attachments/assets/c654bb1d-7ce8-45de-8912-af7e6be8c0f6)

10. Now create another AmmoBox for PistolAmmo, and change the AmmoBox script as desired. Make sure the Ammo Type is set to Pistol Ammo. After you've done this and have named your ammo boxes to RifleAmmo and PistolAmmo, drag them into our Prefabs folder so they can be easily reused. I also used a different material to make the different ammo boxes look visually distinct so that a player can tell which type of ammo they are picking up (white is pistol and green is rifle):

![image](https://github.com/user-attachments/assets/f9a3d061-fb42-475f-b947-6f82b2fb4def)

## Aiming Down Sights (ADS):

1. Take the pistol prefab and drag it to WeaponSlot_1

2. Create a new animation for the pistol named ads_idle_M1911. Hit record and then on frame 0 change the pistol's position to where you want it to be when aiming down sights and stop recording. Make sure that both position and rotation are recorded. To do this, select add property for the animation, open the transform tab, and select rotation to add it to the recording:

![image](https://github.com/user-attachments/assets/b89a931a-acd6-418d-a816-231f52a55643)

3. Open the animator tab. You should see the following new animation from what was just recorded:

![image](https://github.com/user-attachments/assets/6cf2c113-481a-41a0-84db-986199d415be)

Since we want to be able to ADS no matter the state we are in, we will create a transition from Any State rather than a separate one for each possible state. The ads idle animation should then transition back to the regular idle animation, like so:

![image](https://github.com/user-attachments/assets/331d16bb-1cd7-4dbf-adbf-402ce5581e65)

Next, create a boolean named isADS and place it as a condition for the transition from Any State to the ADS idle animation:

![image](https://github.com/user-attachments/assets/1850e066-79d8-43e1-bd62-126084df057d)

Uncheck Fixed Duration and set the Transition Duration to 0.1 to make it feel more snappy:

![image](https://github.com/user-attachments/assets/748635ca-055a-421d-86ad-4634efa5f9a0)

Now make the transition back from ADS idle to regular idle have the following settings (exit time unchecked, fixed duration unchecked, transition duration 0.1, conditions: isADS being false):

![image](https://github.com/user-attachments/assets/e086b368-b889-4f3f-9eac-cc1ab8e6c409)


4. Inside the Weapon script, add the following to the Update method. This is not good practice but it will be changed later so that the animation is not triggered every frame:

![image](https://github.com/user-attachments/assets/565148d1-8029-43b7-98f6-0e73ace26938)

5. Click on the pistol, select the ADS idle animation, and decrease the Y-position of the pistol at the 30th frame in the recording before moving it back to the original position at the 60th frame. This will be our idle sway.
    * You should be able to see the pistol ADS, but notice that the idle sway is not prevent. This is because it is constantly running the ADS idle animation rather than letting it play out. This is something that needs to be fixed and is caused by our changes in step 4.

6. Add the enterADS and exitADS triggers to the animator:

![image](https://github.com/user-attachments/assets/f1a14e53-f2ae-443c-a014-80b2222ffa23)

Change the condition for entering ADS to be the enterADS trigger rather than the isADS bool. Do the same but with exitADS for the transition going back to the standard idle animation

7. Now change the following in the Update method for the Weapon script so that we utilize the trigger rather than the boolean:

![image](https://github.com/user-attachments/assets/9851ccf6-51b3-490a-aa00-2af30a54b119)

You should now see the idle sway of the pistol in ADS mode. My animation was too fast, so we're also going to change the speed of the ADS idle animation to 0.2 so that it plays slower:

![image](https://github.com/user-attachments/assets/5c75756a-5b66-4936-a003-f45bdb59b79c)

Now you may notice that going back to hip fire is far slower than it use to be. To fix this, simply change the transition duration of ADS idle back to normal idle to be 0.05:

![image](https://github.com/user-attachments/assets/d2629341-e903-497d-a328-8221cc18a172)

8. You might have noticed another problem: when we shoot in ADS mode and then go back to hip fire, it plays the recoil animation. The reason for this is that since we are not in hip fire mode, the animations applied to it are being queued up rather than also playing for ADS mode. Then when we finally exit ADS it plays the queued up animation of the recoil. Obviously we don't want this, so lets fix it. Create the following boolean in the Weapon script:

![image](https://github.com/user-attachments/assets/f6601ff1-4f75-4760-8517-3aee3298c1d6)

Now set the boolean accordingly in `Update()`:

![image](https://github.com/user-attachments/assets/8c5809d6-dacc-402c-94bb-b9c4a4e600fa)

In `FireWeapon()`, ensure the hip fire recoil animation is only being triggered if we are not in ADS mode:

![image](https://github.com/user-attachments/assets/3be0c4a7-398d-4961-8457-543a5de391b9)

9. Now we want to create the recoil animation for ADS mode. Go to the ADS idle animation and copy the first keyframe (highlight it and do CTRL+C), then paste it in a new animation called ADS_recoil_M1911. This animation should be 10 frames, with frame 5 being the recoil (moving the pistol back along the Z-Axis). Make sure the animation ends in the same position it started at frame 0 so that it doesn't jump!

10. You should now see the new animation in your animator:

![image](https://github.com/user-attachments/assets/c3647dc4-c156-4f3f-b535-8923e8ec36a3)

Make the proper transitions between ADS idle and ADS recoil:

![image](https://github.com/user-attachments/assets/851554b2-8021-4664-ba5d-75b5c4a7ee39)

11. Make a new trigger called RECOIL_ADS and put it as a condition from ADS idle to ADS recoil. Also uncheck exit time and ensure you have the following settings for an instant transition into the ADS recoil animation:

![image](https://github.com/user-attachments/assets/a028977f-7879-4cd4-b2ce-d2f895e285b7)

The transition back to IDLE can be left as it is.

12. Now change FireWeapon to set the proper trigger for the recoil animation when in ADS:

![image](https://github.com/user-attachments/assets/95fc64bb-8bde-403b-88d1-3c8b772659c3)

13. Make sure the animations you created are in the animations folder for organization. Then, make sure all the recoil animations have loop time disabled so that the animation only happens once.

14. Here Mike talks about getting rid of the dot in the center of the screen when you ADS. I actually like it for my project because of the ADS position of my weapon being more like DOOM where its a little lower on the screen, but if desired you can change this by following his video. He starts doing these changes at 17:50 on the video.

15. We now want to do the same thing for the assault rifle, so simply copy what you did for the pistol and make tweaks to the animation speeds if needed. I wound up making the exit time from ADS idle to hip fire idle longer, around 0.2.

16. While creating the assault rifle animations, I noticed I was getting the same problem for if you reload in ADS with the assault rifle where it will queue up the hip fire reload animation. To fix this, change the `Reload()` like so (I don't want an ADS reload animation right now):

![image](https://github.com/user-attachments/assets/fcb52403-4477-4634-b92d-181b421e8734)

17. No we want to make the spread less if we are in ADS mode. First, add 2 new variables to the top of the Weapon script where we declare spreadIntensity. Lets also give headers to all the different groups of variables for organization. You can check my file to see what I did for the headers, go off of Mike's video, or simply make them whatever you want them to be:

![image](https://github.com/user-attachments/assets/781dd44f-2df1-4d84-af7f-3fa3d49e976a)

18. Tweak the hip fire and ADS spread intensities accordingly in the inspector. 

M1911: 

![image](https://github.com/user-attachments/assets/a2293bfe-1f6e-490f-86d1-4d1f9c63bc12)

M4_8:

![image](https://github.com/user-attachments/assets/79742aac-c7b3-4ea4-a1ed-843caf96f3de)

 19. Change the `Awake()` method to set the default spread intensity as the hip fire spread:

![image](https://github.com/user-attachments/assets/388dddbb-a7f1-49a9-b9ba-052c3f11a5af)

20. Inside the `Update()` method also change the spread intensity according to if we are in ADS mode or not:

![image](https://github.com/user-attachments/assets/a9282af9-1f2d-46aa-ac5b-f60f74eb5ca8)

21. Move the logic for entering/exiting ADS to separate functions (could also make them one function if desired):

![image](https://github.com/user-attachments/assets/9fd271b9-fce6-4029-842a-a9267c071db5)

22. Mike ends the video informing of a bug he found with the following code where the spread only applied to the y-axis:

![image](https://github.com/user-attachments/assets/92f386cd-c5cd-432b-8a23-ece99f755451)

He fixes this like to allow horizontal recoil like so:

![image](https://github.com/user-attachments/assets/95c45f91-e4fc-474b-a3e3-022b944ec1bd)

23. Mike also had the following bug where he switched enabling/disabling the middle dot on ADS, but I'm not using that for my game right now. Here is what it should look like:

![image](https://github.com/user-attachments/assets/07d3eca3-e156-4fe6-825d-9e6ea1ca970f)

24. Apply the overrides we made to the Prefabs for the M1911 and M4_8

25. I looked into it and what we had the first time was actually correct for the spread, not what Mike said to do. You're game may be different, but I think how your weapons are position / rotated for the player is what is causing issues for him. Mine works perfectly fine like this:

![image](https://github.com/user-attachments/assets/071642e3-9f6f-4772-a30d-317f236b5f80)

## Adding Procedurally Generated Terrain:

NOTE: Do not add these files to git as they are too big and will cause issues!!! Make sure you add the path to your .gitignore!!!

This section will be a little bit different than the others, as I'm deviating from the tutorial so that I can add the map I want to use for my project. Since our professor requires that something for our game be procedurally generated, my partner and I chose to create a procedurally generated map first in Blender and then add it as a package in Unity. This is done so that the map is not generated at runtime (because we want to place static things on it, but it is still technically procedurally generated. To get this, go to the following google drive link: 

https://drive.google.com/file/d/1YVMIx9lW4-eEBYb6JUKpymCv9ATrTfW8/view?usp=sharing

1. Import the above package into your project by going to Assets->Import Package-->Custom Package
2. Add Land 2 - Colliders to the Scene and change the name to GameWorld
3. Add the Ground Layer to it so that you can jump in this area of the game world as well.

For now, we will leave the game world as is to focus on more import things like Zombies for the game

## Enemies: Nav Agent:

1. In testing you may notice that the weapons are always visible, even when behind a wall or other object. This is because the weapons are always part of the Weapon Render layer, meaning they will always be rendered. To fix this, add the following changes to the Weapon script's `Update()` method: 

![image](https://github.com/user-attachments/assets/8d3576f7-b24b-43b9-9b30-7ef9a33a8469)

![image](https://github.com/user-attachments/assets/53de2c91-68c9-4ea5-be52-f5220377c6da)

2. Change the layer of the weapons in your scene to default since the script handles it now. Also apply these changes to the Prefab via the override tab.

3. Note: I was getting issues with the way Mike did it due to how my weapon's are structured, so I used a helper recursive method to make everything with the gun get set to the proper layer, as without it I was getting weird clipping issues with the different components of the gun where I could see them through each other (also make sure to change it when you set the layer back to Default):

![image](https://github.com/user-attachments/assets/85ac4cc5-0e6c-432c-afec-d5007d942e97)

4. Create a simple cylinder named Enemy
    * Add a Nav Mesh Agent component

5. Open the navigation panel by going to Window-->AI-->Navigation

6. Add a Nav Mesh Surface to both the Ground and GameWorld components and bake them. In the scene view, you should now see a blue area where the enemies will be able to walk.

7. If there are areas marked in blue that you don't want enemies to be able to walk on, add a NavMesh Modifier, check the Override Area square, and change the Area Type accordingly. Don't forget to rebake after! What I wound up doing is changing the default area of my world to Not Walkable and then applying Walkable only on the Plane component, with everything else being marked Not Walkable.

8. Create a new script named ClickToMove in the Scripts folder:

```C#
using UnityEngine;
using UnityEngine.AI;

public class ClickToMove : MonoBehaviour
{
    private NavMeshAgent navAgent;

    private void Start()
    {
        navAgent = GetComponent<NavMeshAgent>();
    }

    private void Update()
    {
        if (Input.GetMouseButtonDown(0))
        {
            // create a ray from the camera to the mouse position
            Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition);
            RaycastHit hit;

            // check if the ray hits the ground
            if (Physics.Raycast(ray, out hit, Mathf.Infinity, NavMesh.AllAreas))
            {
                // set the destination of the NavMeshAgent to the hit point
                navAgent.SetDestination(hit.point);
            }
        }
    }
}
```

Add the script to the Enemy object.

Now if you run the game and click on valid areas it should move the enemy to that location. Pretty Cool!

[Cool Walking Guy Video](https://www.youtube.com/watch?v=vLZtdbQdQoc)

9. Create a new script in the Scripts folder named Zombie. Add this script to the Enemy.

```C#
using UnityEngine;

public class Zombie : MonoBehaviour
{
    [SerializeField] private int HP = 100;
    private Animator animator;

  private void Start()
  {
    // get a reference to the Animator component
    animator = GetComponent<Animator>();
  }

  public void TakeDamage(int damageAmount)
  {
    // decrease the HP of the zombie by the damage amount
    HP -= damageAmount;

    // check if the zombie is dead
    if (HP <= 0)
    {
      // play the death animation
      animator.SetTrigger("DIE");
    }
    // the zombie is not dead, only damaged
    else
    {
        animator.SetTrigger("DAMAGE");
    }
  }
}
```
10. Create a new tag named Zombie and add it to the Enemy

![image](https://github.com/user-attachments/assets/93e3381c-e970-4adf-a662-bdd30fa92544)

![image](https://github.com/user-attachments/assets/77c2deeb-66eb-4f65-9bb6-c9e6c016dfd0)

11. Add the following to the start of the Bullet Script for setting how much damage a bullet should do to our Zombies:

![image](https://github.com/user-attachments/assets/fcf414c6-c7a8-4d7f-98ec-552cee3c47f3)

Also add the following to OnCollisionEnter for handling when we hit a Zombie:

![image](https://github.com/user-attachments/assets/26b1899d-074d-4ed3-96c0-6abf786e13b3)

12. With the current implementation, all bullets will do the same amount of damage. This defeats the purpose of having different weapons, so to fix this we well make the following changes:

Inside the Weapon script add the following:

![image](https://github.com/user-attachments/assets/903fd6be-8866-49b2-b4ff-f9c7a2e9644c)

Set the damage the bullet should do for the bullet script by reaching into it just after we instantiate it in `FireWeapon()`:

![image](https://github.com/user-attachments/assets/bb20648a-8b72-4e98-9f8e-e56c1b4ccddc)

13. Change the Weapon Damage for the pistol prefab to be 20 and the Weapon Damage of the M4_8 to be 25. These can be changed to whatever you desire, but for now I'm following the video.

14. Add an Animator to the Enemy and change it so that for now it simply is destroyed when it dies rather than playing an animation:

![image](https://github.com/user-attachments/assets/53483f55-76e8-4ed4-afd7-f22aa3d7e6c3)

15. Disable the click to move script, since we don't want the enemy to move when we shoot (which is also done with left click). 

If you test it, the Zombie should now die in 5 shots to a pistol and be destroyed upon death (4 shots for the M4_8)!

## Enemies: Zombie Model

Mike's Code showed off a cool website I had no idea about in his video. This website is called [mixamo](https://www.mixamo.com/#/?page=1&query=Zombie&type=Character). Mixamo has some cool looking Zombies that we can use instead of the ones for free on the Unity Asset store, so I'm going to follow along with Mike's code but using a War Zombie because I'm going for a Nazi Zombies vibe from the original Call Of Duty Zombies in World at War.

1. Download the model you want with the following settings:

![image](https://github.com/user-attachments/assets/14412f88-12b1-4f41-9d89-c76dfb159a9c)

2. We also want animations for the Zombie, so lets download them from the same site!

Download animations with using the following settings:

![image](https://github.com/user-attachments/assets/9cff7ae1-63a2-4966-b0c9-32204ee98a6c)

These are the animations used in the video (make sure In Place is selected for all ones that move position since we will be controlling movement with a script):

[Zombie Idle](https://www.mixamo.com/#/?page=1&query=Zombie&type=Motion%2CMotionPack)

[Zombie Walking](https://www.mixamo.com/#/?page=1&query=Zombie&type=Motion%2CMotionPack) 

[Zombie Run](https://www.mixamo.com/#/?page=1&query=Zombie&type=Motion%2CMotionPack)

[Zombie Attack](https://www.mixamo.com/#/?page=1&query=Zombie&type=Motion%2CMotionPack)

[Reaction Hit](https://www.mixamo.com/#/?page=1&query=Zombie&type=Motion%2CMotionPack)

[Zombie Dying](https://www.mixamo.com/#/?page=1&query=Zombie&type=Motion%2CMotionPack)

[Zombie Dead](https://www.mixamo.com/#/?page=1&query=Zombie&type=Motion%2CMotionPack)

3. Create a folder in Assets for the Unity project named Zombie, and drag the model and animations we obtained in step 2 here:

![image](https://github.com/user-attachments/assets/dd081153-5833-4fa2-9e4e-ebdd44a44f82)

4. Select the model in the folder, click Rig, and change Animation Type to Humanoid. Click apply to save the changes.

5. Select all the animations (should have 7 total), click Rig, and change Avatar Definition to Copy From Other Avatar. Make the source the model we downloaded earlier, and ensure it changes the animation type for all of animations to Humanoid. Click apply to save the changes.

6. For each animation, click the arrow button and hover over the animation (the triangle logo) and hit CTRL+D to duplicate the animation outside of the prefab. After this is done we can delete the original animation prefabs. You should be left with this:

![image](https://github.com/user-attachments/assets/c7b00934-ed99-4c79-9375-00bb3ba3801a)

7. Enable Loop Time (check the box) for the Walking, Attack, Idle, and Run animations. Dying and reactions should not loop. 

8. For each animation that has Loop Time enabled, do the following:
    * Check Loop Pose
    * Check Bake Into Pose for all
    * Change Based Upon to Original for all

It should look like these when you are done:

![image](https://github.com/user-attachments/assets/a0080afc-2351-42e4-b369-ef48142c29eb)

9. Change Based Upon to Original for all fields on all animations, even if they don't have Loop Time enabled!

10. Create a new folder inside Assets-->Zombie named Textures

11. Click on the model-->Materials-->Extract Textures and select the Textures folder
    * Click on Fix Now for creating the Normals with with textures that have issues

12. Drag the Zombie model into your scene and notice that it should now have all the proper textures!

13. Unpack the Zombie Model Prefab and rename it to Zombie
    * Change the scale to whatever looks best, I'm using 1.5 for now
    * Tag the Zombie with the Zombie tag
    * Add the Zombie script
    * Add the Click to Move script
    * Add a Nav Agent
    * Add a Capsule Collider

14. Add the following settings for the Nav Mesh Agent and Capsule Collider (or do whatever looks good to you)

![image](https://github.com/user-attachments/assets/a06ee8b6-cff7-4334-9258-4903224e70d1)

15. Delete the Enemy object

16. Mike said with the next video we are going to be creating a state machine, but for now we just want to trigger a walking animation. 

Add a reference to the Nav Mesh Agent at the start of the Zombie script:

![image](https://github.com/user-attachments/assets/e8e2dc86-e335-4182-8d26-acf30801929a)

Get a reference to the NavMeshAgent in `Start()`: 

![image](https://github.com/user-attachments/assets/18072692-3f3b-437a-9b2d-341b828efe7e)

Also implement the `Update()` method:

![image](https://github.com/user-attachments/assets/91817e19-addf-4f51-a1f3-f8361bc7c87c)

17. In the Zombie folder, create a new Animation Controller named Zombie
    * On the Zombie Model, drag this Animation Controller into the Controller spot for the Animator

18. Double click on the Animation Controller to open it in the Animator
    * Drag the Zombie Idle animation in

19. Drag the Walking animation in, and create a transition between Zombie Idle and Walking
    * Make the condition for Zombie Idle --> Walking be a boolean named `isWalking` (from the script!)
    * Do the same with the transition the other way but change the condition to `isWalking` being false
    * Uncheck Has Exit Time for both transitions
    * Set the transition duration from Zombie Idle to Walking to be 0.2, and uncheck Fixed Duration
    * Set the transition duration from Walking to Zombie Idle to be 0.1, and uncheck Fixed Duration
    * Increase the Speed of the walking animation to 2

20. On the Zombie's Nav Mesh Agent, change the Speed to 1.5 and the Accerleration to 20. Angular Speed should also be 2000 for now.

21. Create the following triggers:

![image](https://github.com/user-attachments/assets/ed09db95-372a-435b-b5be-38da0e49cd89)

22. Drag both Dying animations and the Reaction Hit animation into the Animator
    * Create transitions from Any State to the 2 death animations and the Reaction Hit animation
    * Set the triggers accordingly
    * Remove exit time for all of the transitions
    * Change the Transition Duration for all new transitions to 0.2
    * Change the speed of Zombie Reaction Hit to 2

22. In the Zombie script, make the following changes to ensure a random death animation is selected each time:

![image](https://github.com/user-attachments/assets/ad617a28-6c82-41bf-856f-ff2a61a790d3)

23. Disable the Click To Move script

24. Create a transition from Zombie Reaction Hit back to Idle so the Zombie doesn't freeze up after being shot:

![image](https://github.com/user-attachments/assets/4ab2d710-32a8-481d-aace-af8a314cec95)

25. Disable to Zombie's Collider and Nav Agent after death to prevent weird behavior:

![image](https://github.com/user-attachments/assets/7ac39ae7-bceb-494f-8e2e-9655faa51da7)

26. Mike starts doing throwable logic, but since I skipped that video for now it will not be covered here. Watch his video at 15:00 if you want to see how to do it.

27. Rename the Zombie script to Enemy. Make sure you also create a tag called Enemy and use that instead. Basically everywhere you previously referred to Zombie change to Enemy, since the stuff we did is general to all enemies, not just Zombies.

## Enemies: State Machine

1. Rename the Zombie Idle Animation to be Idle_State and the Walking Animation to Patrolling_State
2. Create Empty States named Chase_State and Attack_State
3. Make the following transitions between Idle_State, Patrolling_State, Chase_State, and Attack_State:

![image](https://github.com/user-attachments/assets/a350bb7f-b813-48f5-88ac-62a09683eb40)

4. Disable Exit Time for all the transitions and the Transition Duration to 0.2 (for the transitions we just made)

5. Create 2 new booleans named `isChasing` and `isAttacking`. Rename `isWalking` to `isPatrolling`

6. Set the conditions for these transitions accordingly using the booleans we just created.

7. Go into the Zombie folder and add the Zombie Run for the Chase_State and Zombie Attack for the Attack_State (for the Motion field)

8. Increase the speed of the Zombie Attack animation to 2

9. For each state create a new script named after the state it is on (Idle_State --> ZombieIdleState, for example) Do this for the idle, patrolling, chase, and attack states.

10. In `ZombieIdleState`, uncomment the the `OnStateEnter`, `OnStateUpdate`, and `OnStateExit` methods. Delete the rest.
    * Open the other state scripts and do the same thing

These scripts are best understood by reading through them. Here they are:

11. `ZombieIdleState`

```C#
using UnityEngine;

public class ZombieIdleState : StateMachineBehaviour
{
    float timer;
    public float idleTime = 0;

    // reference to the player
    Transform player;

    // how far the zombie can see the player
    public float detectionAreaRadius = 18f;

    // OnStateEnter is called when a transition starts and the state machine starts to evaluate this state
    override public void OnStateEnter(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    {
       // reset timer
       timer = 0;

       // get reference to the player
       player = GameObject.FindGameObjectWithTag("Player").transform;

    }

    // OnStateUpdate is called on each Update frame between OnStateEnter and OnStateExit callbacks
    override public void OnStateUpdate(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    {
        // increase the timer
        timer += Time.deltaTime;

        // start patrolling if we've been idle for long enough
        if (timer > idleTime) 
        {
            animator.SetBool("isPatrolling", true);
        }

        // Is the player inside the detection area? Chase them!
        float distanceFromPlayer = Vector3.Distance(player.position, animator.transform.position);
        if (distanceFromPlayer < detectionAreaRadius)
        {
            animator.SetBool("isChasing", true);
        }
    }
}
```

12. `ZombiePatrollingState`

```C#
using System.Collections.Generic;
using System.Numerics;
using NUnit.Framework;
using UnityEngine;
using UnityEngine.AI;
using Vector3 = UnityEngine.Vector3;

public class ZombiePatrollingState : StateMachineBehaviour
{
    float timer;
    public float patrollingTime = 10f;

    // reference to the player and zombie agent
    Transform player;
    NavMeshAgent agent;

    public float detectionAreaRadius = 18f; // same as ZombieIdleState
    public float patrolSpeed = 2f; // speed the zombie will patrol at

    // waypoints for the zombie to patrol between
    List<Transform> waypointList = new List<Transform>();


    // OnStateEnter is called when a transition starts and the state machine starts to evaluate this state
    override public void OnStateEnter(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    {
       // initialize the player and agent
       player = GameObject.FindGameObjectWithTag("Player").transform;
       agent = animator.GetComponent<NavMeshAgent>();

       // set agent speed to patrol speed
       agent.speed = patrolSpeed;
       timer = 0; // reset timer

       // get all waypoints and move to the first one
       GameObject waypointCluster = GameObject.FindGameObjectWithTag("Waypoints");
       foreach (Transform t in waypointCluster.transform)
       {
           waypointList.Add(t);
       }
       Vector3 nextPosition = waypointList[Random.Range(0, waypointList.Count)].position;
       agent.SetDestination(nextPosition);
    }

    // OnStateUpdate is called on each Update frame between OnStateEnter and OnStateExit callbacks
    override public void OnStateUpdate(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    {
       // did the zombie reach the waypoint? Go to another one
       if (agent.remainingDistance < agent.stoppingDistance)
       {
        agent.SetDestination(waypointList[Random.Range(0, waypointList.Count)].position);
       }

       // are we dont patrolling? Go back to idle
       timer += Time.deltaTime;
       if (timer > patrollingTime)
       {
        animator.SetBool("isPatrolling", false);
       }

       // Is the player inside the detection area? Chase them!
       float distanceFromPlayer = Vector3.Distance(player.position, animator.transform.position);
       if (distanceFromPlayer < detectionAreaRadius)
       {
        animator.SetBool("isChasing", true);
       }
    }

    // OnStateExit is called when a transition ends and the state machine finishes evaluating this state
    override public void OnStateExit(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    {
       // stop the agent
       agent.SetDestination(agent.transform.position);
    }
}
```

13. `ZombieChaseState`

```C#
using UnityEngine;
using UnityEngine.AI;

public class ZombieChaseState : StateMachineBehaviour
{
    // reference to the player and zombie agent
    Transform player;
    NavMeshAgent agent;

    public float chaseSpeed = 6f; // speed the zombie will chase at
    public float stopChasingDistance = 21; // how close the zombie will get before it stops chasing
    public float attackingDistance = 2.5f; // how close the zombie will get before it attacks


    // OnStateEnter is called when a transition starts and the state machine starts to evaluate this state
    override public void OnStateEnter(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    {
       // initialize the player and agent
       player = GameObject.FindGameObjectWithTag("Player").transform;
       agent = animator.GetComponent<NavMeshAgent>();
       
       agent.speed = chaseSpeed; // the speed of the zombie when chasing
    }

    // OnStateUpdate is called on each Update frame between OnStateEnter and OnStateExit callbacks
    override public void OnStateUpdate(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    {
       // the player is our destination
       agent.SetDestination(player.position);
       animator.transform.LookAt(player); // look at the player when chasing

       // the distance of the zombie from the player
       float distanceFromPlayer = Vector3.Distance(player.position, animator.transform.position);
       
       // should we stop chasing?
       if (distanceFromPlayer > stopChasingDistance)
       {
        animator.SetBool("isChasing", false);
       }

       // should we start attacking?
       if (distanceFromPlayer < attackingDistance)
       {
        animator.SetBool("isAttacking", true);
       }
    }

    // OnStateExit is called when a transition ends and the state machine finishes evaluating this state
    override public void OnStateExit(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    {
       // stop the agent from moving
       agent.SetDestination(agent.transform.position);
    }
}
```

14. `ZombieAttackState`

```C#
using System;
using UnityEngine;
using UnityEngine.AI;

public class ZombieAttackState : StateMachineBehaviour
{
    // reference to the player and zombie agent
    Transform player;
    NavMeshAgent agent;

    // distance to stop attacking
    public float stopAttackingDistance = 2.5f;

    // OnStateEnter is called when a transition starts and the state machine starts to evaluate this state
    override public void OnStateEnter(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    {
       // initialize the player and agent
       player = GameObject.FindGameObjectWithTag("Player").transform;
       agent = animator.GetComponent<NavMeshAgent>();
    }

    // OnStateUpdate is called on each Update frame between OnStateEnter and OnStateExit callbacks
    override public void OnStateUpdate(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    {
        // make the zombie always look at the player 
        LookAtPlayer();
        
        // the distance of the zombie from the player
       float distanceFromPlayer = Vector3.Distance(player.position, animator.transform.position);
       
       // should we stop attacking?
       if (distanceFromPlayer > stopAttackingDistance)
       {
        animator.SetBool("isAttacking", false);
       }
    }

    private void LookAtPlayer()
    {
        // rotate the agent to face the player (look rotation - x axis)
        Vector3 direction = player.position - agent.transform.position;
        agent.transform.rotation = Quaternion.LookRotation(direction);

        // apply y rotation as well
        var yRotation = agent.transform.rotation.eulerAngles.y;
        agent.transform.rotation = Quaternion.Euler(0, yRotation, 0);
    }
}
```

15. Add a Player tag to the Player

16. Remove the Walking animation logic from the Enemy script since it is covered by the State Machine now:

![image](https://github.com/user-attachments/assets/02003801-fcfa-44b8-84ef-235773ff9113)

17. Create an empty object named WaypointsCluster

18. Create a Waypoints Tag and add it to WaypointsCluster

19. Add a Sphere to the WaypointsCluster
    * scale it to (0.5, 0.5, 0.5)
    * remove the Mesh Renderer and Sphere Collider (may want to do this after you position them in next step)

20. Duplicate the Spheres and place them around the map

21. Change the Idle Time for Idle_State to 4

22. Change the Patrol Speed for Patrolling_State to 1.5

23. Create the following method in the Enemy Script to see the different ranges of Zombie states (`OnDrawGizmos()` is a Unity built-in):

![image](https://github.com/user-attachments/assets/e7ab2cd7-4121-4981-bbf0-4622da358b84)

Now you should be able to see the Gizmos we are drawing. You can also turn on Gizmos in the Game window to see them there too if desired.

24. We don't want to clip through the Zombie when it is attacking us. Change the Clipping Planes Near on the Main Camera to be 0.01 to fix this.

25. Now we want to make the Zombie able to kill the Player. We need to find the right hand the Zombie is swiping with when attacking. Mine was buried in the Zombie component:

![image](https://github.com/user-attachments/assets/9391f820-abc6-4355-a1f8-3fceb3be800b)

26. Add a sphere to this hand and make the scale (0.1, 0.1, 0.1). Move the sphere to the end of the hand and rename it to ZombieHand. On the Sphere Collider, check Is Trigger. Add a tag named ZombieHand.

27. Create a script named Player. If you already have a Player script on your player for handling the movement rename that one to PlayerMovement. Add the Player script to the body of the player and add this to it:

```C#
using UnityEngine;

public class Player : MonoBehaviour
{
    public int HP = 100;

    public void TakeDamage(int damageAmount)
  {
    // decrease the HP of the enemy by the damage amount
    HP -= damageAmount;

    // check if the player is dead
    if (HP <= 0)
    {
        print("Player Dead");
    }
    else
    {
        print("Player Hit");
    }
  }

  private void OnTriggerEnter(Collider other)
  {
    // check if the ZombieHand hit us
    if (other.CompareTag("ZombieHand"))
    {
        TakeDamage(25); // take 25 damage on hit
    }
  }
}
```
28. Create 2 more scripts: `Zombie` and `ZombieHand`. Drag the `ZombieHand` script on the ZombieHand, and the `Zombie` script on the actual zombie.

**Zombie Script**

```C#
using UnityEngine;

public class Zombie : MonoBehaviour
{
    // reference to the zombie hand
    public ZombieHand zombieHand;

    // damage the zombie will inflict on the player
    public int zombieDamage;

    public void Start()
    {
        zombieHand.damage = zombieDamage; // the zombie hand will inflict the zombie damage
    }
}

```

** ZombieHand Script **

```C#
using UnityEngine;

public class ZombieHand : MonoBehaviour
{
    public int damage; // the damage this hand will inflict on the player
}
```
29. Inside the Player script, you can now make the Player take non constant damage based on the amount decided by the ZombieHand script:

```C#
private void OnTriggerEnter(Collider other)
  {
    // check if the ZombieHand hit us
    if (other.CompareTag("ZombieHand"))
    {
        // get the damage amount from the ZombieHand script
        TakeDamage(other.gameObject.GetComponent<ZombieHand>().damage);
    }
  }
```

Now different Zombies can deal different amounts of damage! For now my Zombie just does 25 damage.

30. Now drag the ZombieHand object to the appropriate place in the Zombie script:

![image](https://github.com/user-attachments/assets/930cfbcb-9d3d-4846-9c95-21773cd7ead5)

31. It looks like he wound up moving the Player script back on the actual Player rather than the Body. I like this better anyways, so I removed the one on Body. It seems like it works on Player far better than on the Body.

32. Don't forget to disable the Sphere Renderer on the ZombieHand so you can't see it in game.

## Adding Fog

Go to Window-->Rendering-->Lighting and make the following changes:

![image](https://github.com/user-attachments/assets/0b6951dc-5568-4345-b351-70b84aa4aa31)

On the Main Camera do the following:

![image](https://github.com/user-attachments/assets/ca0ea0da-8595-4c0e-980d-0ae8d5b8cb6e)

1. Delete the Directional Light in the scene

2. Download the following packages from Andrew:

[Package 1](https://drive.google.com/file/d/1-vDw8N0GLSYUsLF5IHBgr8he_vObTmao/view)

## Player Death

1. Down the [BloodOverlay](https://drive.google.com/file/d/1mDiEqxkH4nMVQLikFhhyFU4PQDyQUQwd/view) from Mike's video and add it to Assets-->Art
    * Change the Texture Type to Sprite

2. Add the following reference to the bloodyScreen at the top of the Player script:

![image](https://github.com/user-attachments/assets/7995f30e-56a5-4bd1-8b97-413d7fbb8c82)

3. When the Player is hit start a Coroutine to show the BloodyScreenEffect:

![image](https://github.com/user-attachments/assets/1057e975-6cba-439e-bdbf-18d9e96fa62b)

Here is the `BloodyScreenEffect()` Method (before adding code from Pastebin):

```C#
private IEnumerator BloodyScreenEffect()
  {
    if (!bloodyScreen.activeInHierarchy)
    {
      bloodyScreen.SetActive(true);
    }

    // delay for 4 seconds
    yield return new WaitForSeconds(4f);

    if (bloodyScreen.activeInHierarchy)
    {
      bloodyScreen.SetActive(false);
    }
  }
```
4. Since we want to create a nice fade effect rather than instantly disabling the image we will use the following code Mike provided from [Pastebin](https://pastebin.com/srcTSEF0):

EDIT: I'm really not a fan of the way he explained this part. The code from pastebin is completely different and although I understand in general what he is doing here I wish he explained it more rather than just dumping magic code into the file. Don't use Pastebin, instead just make the method look like this and read through the comments to understand it. If I'm able to I'll add more comments later but at the moment I am sick and trying to get this done ASAP as my assignment is due tomorrow:

EDIT AGAIN: I think I may have looked at the wrong pastebin link originally and thats why I was getting frustrated. Regardless, the code below is correct.

```C#
private IEnumerator BloodyScreenEffect()
  {
    if (!bloodyScreen.activeInHierarchy)
    {
      bloodyScreen.SetActive(true);
    }

    var image = bloodyScreen.GetComponentInChildren<Image>();
    
    // set the initial alpha value to 1 (fully visible)
    Color startColor = image.color;
    startColor.a = 1f;
    image.color = startColor;

    float duration = 3f;
    float elapsedTime = 0f;

    while (elapsedTime < duration)
    {
      // calculate the new alpha value using Lerp
      float alpha = Mathf.Lerp(1f, 0f, elapsedTime / duration);

      // Update the color with the new alpha value
      Color newColor = image.color;
      newColor.a = alpha;
      image.color = newColor;

      // increment the elapsed time
      elapsedTime += Time.deltaTime;

      // wait for the next frame
      yield return null;
    }
    
    if (bloodyScreen.activeInHierarchy)
    {
      bloodyScreen.SetActive(false);
    }
  }
```

5. Move all the Canvas Objects to an empty game object called UI. I must have skipped the video where he started organizing the scene a little bit. We will organize the rest later if there is time.

6. Create a new Canvas in UI with an Image in it. Rename the Image to BloodyScreen
    * Click on the anchor presets, hold ALT and select stretch so that it fills the screen (should be bottom right)
    * Drag the BloodyScreen from Art to the Source Image (if you're having issues with this make sure the Sprite Mode of the BloodyScreen is set to single)

7. Drag the BloodyScreen into the Player:

![image](https://github.com/user-attachments/assets/21046fc9-e959-4b07-beeb-50893ec39828)

8. Make BloodyScreen invisible to start off. Now if you test the game you should see it appear when you get hit.

9. Select the Main Camera, click on the Animation tab, and create a new animation in the animation folder named playerDeath
    * For this animation, at the 60th frame lower the Y position and rotate 90 degrees about the Z axis. This will make it look like you are falling on your side

10. Click on the Player Death animation in the Animations folder and disable Loop Time. Keep the Main Camera's Animator disabled, as we will enable it through the Player script when we die, which will cause the death animation to play:

![image](https://github.com/user-attachments/assets/c0741a73-1d74-47f3-ba67-49e1eaf4f800)

Go back and make sure the Animator is not selected!

11. Inside the Canvas with the BloodyScreen, create a TMP named PlayerHealth and anchor it to the top left. Make sure you position it in the top left as well and give it the default text "Health". I also changed the font size to 20.

12. Get a reference to the PlayerHealth TMP in the Player script

![image](https://github.com/user-attachments/assets/2919bfa2-e5b9-4bbc-a677-b1f6953b6609)

13. Set the player health accordingly on `Start()` and update it when we take damage:

![image](https://github.com/user-attachments/assets/98bae09c-43fc-4a41-950e-580bbf5b11a5)

![image](https://github.com/user-attachments/assets/468f8981-3a1b-48ba-bf7b-526ff4c55a31)

We also want to hide the Player health when we die:

![image](https://github.com/user-attachments/assets/6c8da910-5a3e-4c66-b28a-690cac951f0d)

14. Drag the PlayerHealth TMP to the Player Health UI for the Player script:

![image](https://github.com/user-attachments/assets/9ea47629-b9aa-4698-b2cd-4c75551d647e)

15. Change the duration of the BloodyScreenEffect to be 2 in the Player script

16. Create another image in the Canvas we've been editing and name it Blackout
    * make it stretch to fit the screen in the anchor presets by holding ALT and selecting stretch in the bottom right corner
    * change the color to be black and the alpha to be 0 so that it is transparent in the beginning

17. Create a new script named ScreenBlackout. This is also from [pastebin](https://pastebin.com/0fRfiqYb):

```C#
using UnityEngine;
using UnityEngine.UI;
using System.Collections;
 
public class ScreenFader : MonoBehaviour
{
    public Image fadeImage;
    public float fadeDuration = 7.0f;
 
    public void StartFade()
    {
        StartCoroutine(FadeOut());
    }
 
    private IEnumerator FadeOut()
    {
        float timer = 0f;
        Color startColor = fadeImage.color;
        Color endColor = new Color(0f, 0f, 0f, 1f); // Black with alpha 1.
 
        while (timer < fadeDuration)
        {
            // Interpolate the color between start and end over time.
            fadeImage.color = Color.Lerp(startColor, endColor, timer / fadeDuration);
            timer += Time.deltaTime;
            yield return null;
        }
 
        // Ensure the image is completely black at the end.
        fadeImage.color = endColor;
    }
}
```

Make sure you rename the script to ScreenFader since that's what he called the class.

18. Drag the script on the Player and make sure you set the Blackout Image:

![image](https://github.com/user-attachments/assets/9b9b2a92-b79d-4cda-b67a-81ab3d425481)

19. Call the `StartFade` method when the Player dies:

![image](https://github.com/user-attachments/assets/6c963c21-d930-4ad7-811e-33ae451c81a2)

20. Now we want to add a message when the player dies:

![image](https://github.com/user-attachments/assets/d09c47aa-8dc6-4315-a7bc-84502caa09ce)

![image](https://github.com/user-attachments/assets/d039429a-aa90-4deb-919b-a71921d8c7ef)

21. Add a TMP to the same Canvas we have been editing and name it gameOverUI:

Make it look as desired by making it stretch, centering it vertically and horizontally, and increasing the font size as desired

![image](https://github.com/user-attachments/assets/0c4cf132-6353-41c9-976a-659124a6151f)

22. Drag gameOverUI to the proper place on the Player script:

![image](https://github.com/user-attachments/assets/17f58147-e8cf-4f23-b315-0dfa9c8f896e)

23. Disable the relevant TMP so they are not visible off Start:

![image](https://github.com/user-attachments/assets/199a4052-11b6-4c50-b6c9-b91a74af3149)

24. Make sure you now activate the fadeImage in `StartFade()`

![image](https://github.com/user-attachments/assets/bed21552-8bea-4fe2-a686-14d5153c5f1a)

25. Set the Fade Duration for the ScreenFader script to be 3 seconds

26. Make the following changes to the Player script to check if we are dead and prevent infinitely dying.

![image](https://github.com/user-attachments/assets/50126720-949e-4ad3-9e8c-b52b71cbe4ff)

![image](https://github.com/user-attachments/assets/d757cb74-3745-464e-827e-0c7a0de47ba7)

![image](https://github.com/user-attachments/assets/b44f4aa0-e50f-4d4d-82b7-6fc7385154fa)

27. I lowered the Zombie Damage to 10 since the Player was dying in 4 hits which is undesirable

28. Add the following to `SoundManager` for Player sound effects.

![image](https://github.com/user-attachments/assets/c13ca673-3756-483c-8443-d8de39a7b1b6)

29. On the SoundManager component, add a new Audio Source and make sure Play on Awake is disabled. Also lower the Volume to 0.7

30. Download the [Player sounds zip file](https://drive.google.com/file/d/186Vq7emhqx2jjKGp_L3dHlpzDiVsEtDc/view) from Mike's video:
    * Drag them in the Sounds folder, and rename Male Pain to Player Pain

31. Drag these sounds and the Audio Source to the proper spots on the SoundManager script:

![image](https://github.com/user-attachments/assets/cd0f7456-fad4-4aae-88ce-c739d78ac79b)

32. Now play they sounds in the proper locations in the Player script:

![image](https://github.com/user-attachments/assets/7389f2e8-e9c9-4774-b0bb-9c392a860717)

33. Now we can add death music when the player dies. Add this to the SoundManager so we can use it:

![image](https://github.com/user-attachments/assets/51bc97a4-a707-4c8e-a223-82aeda4c574e)

34. Drag the Game Over Music you want to use to the appropriate place on the script. I'm using the song Horizon from Dying Light because it fit the theme and is one of my favorite games.

We then set the clip to the gameOverMusic and play it after a slight delay:

![image](https://github.com/user-attachments/assets/668718e2-fd14-41a3-a1fa-8c8e41d7e1ff)

## Enemies: Zombie Spawn

1. Create an empty object named ZombieSpawner
    * Add a Cube to the ZombieSpawner so we can see where they will spawn from, and drag it to the desired location
    * Make sure the Cube touches the ground so the NavMesh agent can be instantiated properly
    * Add a script to the ZombieSpawner called ZombieSpawnController

2. Add the boolean for checking if an enemy is dead in the Enemy script:

![image](https://github.com/user-attachments/assets/abcc4cbb-b211-44d7-bbf5-cf3a893079ba)

Update it accordingly if the Enemy dies:

![image](https://github.com/user-attachments/assets/d910a425-901a-465e-ab9a-0938cec4d611)

3. Now create the Zombie Spawn Controller script:

```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class ZombieSpawnController : MonoBehaviour
{
    public int initialZombiesPerWave = 5; // initial zombies per wave
    public int currentZombiesPerWave; // the current zombies per wave (increases each round)

    public float spawnDelay = 0.5f; // delay between spawning each zombie in the wave

    public int currentWave = 0; // the current wave we are on
    public float waveCooldown = 10.0f; // time in seconds between waves

    public bool inCooldown;
    public float cooldownCounter = 0; // only used for testing and the UI

    // a list of all the currently alive zombies (to know when wave is over and how many zombies are left)
    public List<Enemy> currentZombiesAlive;

    // reference to the Zombie prefab
    public GameObject zombiePrefab;

  private void Start()
  {
    currentZombiesPerWave = initialZombiesPerWave; // set the initial zombies per wave

    StartNextWave(); // start the first wave
  }

  private void StartNextWave()
  {
    currentZombiesAlive.Clear(); // clear the list of zombies (since we are starting a new wave)
    currentWave++; // increase the current wave
    StartCoroutine(SpawnWave()); // start spawning the zombies
  }

  private IEnumerator SpawnWave()
  {
    for (int i=0; i<currentZombiesPerWave; i++)
    {
      // generate a random offset from the spawner
      Vector3 spawnOffset = new Vector3(Random.Range(-1.0f, 1.0f), 0f, Random.Range(-1.0f, 1.0f));
      Vector3 spawnPosition = transform.position + spawnOffset; // apply the offset to the spawner's position

      // instantiate the zombie prefab at the spawn position
      var zombie = Instantiate(zombiePrefab, spawnPosition, Quaternion.identity);

      // get the Enemy script
      Enemy enemyScript = zombie.GetComponent<Enemy>();

      // track this zombie by adding it to the list of zombies
      currentZombiesAlive.Add(enemyScript);

      yield return new WaitForSeconds(spawnDelay); // wait for the spawn delay before spawning the next zombie
    }
  }

  private void Update()
  {
    // get all the dead zombies
    List<Enemy> zombiesToRemove = new List<Enemy>();
    foreach (Enemy zombie in currentZombiesAlive)
    {
        if (zombie.isDead)
        {
            // cannot change a list while iterating over it, so we do this instead
            zombiesToRemove.Add(zombie);
        }
    }

    // remove all the dead zombies
    foreach (Enemy zombie in zombiesToRemove)
    {
        currentZombiesAlive.Remove(zombie);
    }

    // clear the list of zombies to remove
    zombiesToRemove.Clear();

    // Start cooldown if all zombies are dead
    if (currentZombiesAlive.Count == 0 && inCooldown == false)
    {
        // cooldown for the next wave
        StartCoroutine(WaveCooldownRoutine());
    }

    // run the cooldown counter
    if (inCooldown)
    {
        cooldownCounter += Time.deltaTime;
    }
    else
    {
        cooldownCounter = waveCooldown;
    }
  }

  private IEnumerator WaveCooldownRoutine()
  {
    // we are in cooldown
    inCooldown = true;

    // create the delay
    yield return new WaitForSeconds(waveCooldown);

    // we are no longer in cooldown
    inCooldown = false;

    currentZombiesPerWave *= 2; // increase the zombies per wave (double each wave)

    StartNextWave(); // start the next wave
  }
}
```

4. Create a prefab of the Zombie by dragging the one in the scene to the Prefabs folder
    * Now delete the zombie from the scene, since they will be spawned

5. On the Zombie Spawn Controller, add the drag the Zombie Prefab to the appropriate place:

6. Inside the UI, create a new UI TMP called WaveCleared and set it to say "Wave Cleared". Add another TMP inside that called CooldownCounter and set it to 0:00.
    * Make sure both of these are horizontally and vertically centered

7. Add another TMP named CurrentWave and set the default text to 1. This will mimic COD zombies with displaying the rounds.

8. Add the following to `ZombieSpawnController()`:

![image](https://github.com/user-attachments/assets/fcfc779e-5f14-4aa9-a582-7d18043faf5a)

9. Drag the appropriate fields to the ZombieSpawnController script in the inspector:

![image](https://github.com/user-attachments/assets/91a7a648-fc37-42e4-bc09-7dde88df0c03)

10. Change ZombieSpawnController to set when the text should be visible and updated:

```C#
using System.Collections;
using System.Collections.Generic;
using TMPro;
using UnityEngine;

public class ZombieSpawnController : MonoBehaviour
{
    public int initialZombiesPerWave = 5; // initial zombies per wave
    public int currentZombiesPerWave; // the current zombies per wave (increases each round)

    public float spawnDelay = 0.5f; // delay between spawning each zombie in the wave

    public int currentWave = 1; // the current wave we are on (start with 1 for ui)
    public float waveCooldown = 10.0f; // time in seconds between waves

    public bool inCooldown;
    public float cooldownCounter = 0; // only used for testing and the UI

    // a list of all the currently alive zombies (to know when wave is over and how many zombies are left)
    public List<Enemy> currentZombiesAlive;

    // reference to the Zombie prefab
    public GameObject zombiePrefab;


    // reference to the UI text meshes
    public TextMeshProUGUI waveOverUI;
    public TextMeshProUGUI cooldownCounterUI;
    public TextMeshProUGUI currentWaveUI;

  private void Start()
  {
    currentZombiesPerWave = initialZombiesPerWave; // set the initial zombies per wave
    currentWaveUI.text = currentWave.ToString(); // set the current wave to 1 for the UI
    StartNextWave(); // start the first wave
  }

  private void StartNextWave()
  {
    currentZombiesAlive.Clear(); // clear the list of zombies (since we are starting a new wave)
    currentWave++; // increase the current wave
    currentWaveUI.text = currentWave.ToString(); // update the UI text
    StartCoroutine(SpawnWave()); // start spawning the zombies
  }

  private IEnumerator SpawnWave()
  {
    for (int i=0; i<currentZombiesPerWave; i++)
    {
      // generate a random offset from the spawner
      Vector3 spawnOffset = new Vector3(Random.Range(-1.0f, 1.0f), 0f, Random.Range(-1.0f, 1.0f));
      Vector3 spawnPosition = transform.position + spawnOffset; // apply the offset to the spawner's position

      // instantiate the zombie prefab at the spawn position
      var zombie = Instantiate(zombiePrefab, spawnPosition, Quaternion.identity);

      // get the Enemy script
      Enemy enemyScript = zombie.GetComponent<Enemy>();

      // track this zombie by adding it to the list of zombies
      currentZombiesAlive.Add(enemyScript);

      yield return new WaitForSeconds(spawnDelay); // wait for the spawn delay before spawning the next zombie
    }
  }

  private void Update()
  {
    // get all the dead zombies
    List<Enemy> zombiesToRemove = new List<Enemy>();
    foreach (Enemy zombie in currentZombiesAlive)
    {
        if (zombie.isDead)
        {
            // cannot change a list while iterating over it, so we do this instead
            zombiesToRemove.Add(zombie);
        }
    }

    // remove all the dead zombies
    foreach (Enemy zombie in zombiesToRemove)
    {
        currentZombiesAlive.Remove(zombie);
    }

    // clear the list of zombies to remove
    zombiesToRemove.Clear();

    // Start cooldown if all zombies are dead
    if (currentZombiesAlive.Count == 0 && inCooldown == false)
    {
        // cooldown for the next wave
        StartCoroutine(WaveCooldownRoutine());
    }

    // run the cooldown counter
    if (inCooldown)
    {
        cooldownCounter -= Time.deltaTime;
    }
    else
    {
        // reset the cooldown counter
        cooldownCounter = waveCooldown;
    }
    cooldownCounterUI.text = cooldownCounter.ToString();
  }

  private IEnumerator WaveCooldownRoutine()
  {
    // we are in cooldown
    inCooldown = true;
    waveOverUI.gameObject.SetActive(true); // show the wave over UI
    cooldownCounterUI.gameObject.SetActive(true);

    // create the delay
    yield return new WaitForSeconds(waveCooldown);

    // we are no longer in cooldown
    inCooldown = false;
    waveOverUI.gameObject.SetActive(false); // disable show the wave over UI
    cooldownCounterUI.gameObject.SetActive(false);

    currentZombiesPerWave *= 2; // increase the zombies per wave (double each wave)

    StartNextWave(); // start the next wave
  }
}
```

11. Disable WaveCleared and CooldownCounter in the inspector since they will be set by a script. Leave currentWave enabled because we always want to see it.

12. Change the coolDownCounterUI to this so that we round to the nearest whole number. This makes things look cleaner:

![image](https://github.com/user-attachments/assets/d503394a-3e65-4354-836c-b56b380e3381)

13. We want the Zombies to be able to detect the Player from further away so they are chasing more often, since we are trying to emulate COD Zombies:

Change the gizmos in the Enemy script, then change the actual values in the Zombie Animator for the State scripts to be the same:

![image](https://github.com/user-attachments/assets/4a81f88a-4e57-4d08-833c-5400f574f90a)

Make sure the Stop Chasing Distance is higher than the Detection Area!

14. On the ZombieSpawner, disable the Box Collider and Mesh Renderer so we don't see it and can't collide with it. Now turn the ZombieSpawner into a prefab by dragging it into the Prefabs folder

## Adding Multiple Spawners

If I get the chance I will fix this and add a more detailed description, but if not simply look back at my commit regarding adding multiple ZombieSpawners. It's very simple but basically all you do is create a ZombieSpawner tag and put it on all the cubes inside ZombieSpawner, then change the ZombieSpawner script accordingly to chose one of these locations to spawn the Zombies. You could do a random location for each Zombie (inside loop) or for each wave (outside loop) if you wanted each horde to spawn in a different area. Here's what the script looks like:

```C#
using System.Collections;
using System.Collections.Generic;
using TMPro;
using UnityEngine;

public class ZombieSpawnController : MonoBehaviour
{
    public List<Transform> zombieSpawners; // list of possible zombie spawners

    public int initialZombiesPerWave = 5; // initial zombies per wave
    public int currentZombiesPerWave; // the current zombies per wave (increases each round)

    public float spawnDelay = 0.5f; // delay between spawning each zombie in the wave

    public int currentWave = 1; // the current wave we are on (start with 1 for ui)
    public float waveCooldown = 10.0f; // time in seconds between waves

    public bool inCooldown;
    public float cooldownCounter = 0; // only used for testing and the UI

    // a list of all the currently alive zombies (to know when wave is over and how many zombies are left)
    public List<Enemy> currentZombiesAlive;

    // reference to the Zombie prefab
    public GameObject zombiePrefab;


    // reference to the UI text meshes
    public TextMeshProUGUI waveOverUI;
    public TextMeshProUGUI cooldownCounterUI;
    public TextMeshProUGUI currentWaveUI;

  private void Start()
  {
    // Get a list of all the zombie spawners
    zombieSpawners = new List<Transform>();
    foreach (GameObject go in GameObject.FindGameObjectsWithTag("ZombieSpawner"))
    {
        zombieSpawners.Add(go.transform);
    }

    currentZombiesPerWave = initialZombiesPerWave; // set the initial zombies per wave
    currentWaveUI.text = currentWave.ToString(); // set the current wave to 1 for the UI
    StartNextWave(); // start the first wave
  }

  private void StartNextWave()
  {
    currentZombiesAlive.Clear(); // clear the list of zombies (since we are starting a new wave)
    currentWave++; // increase the current wave
    currentWaveUI.text = currentWave.ToString(); // update the UI text
    StartCoroutine(SpawnWave()); // start spawning the zombies
  }

  private IEnumerator SpawnWave()
  {
    for (int i=0; i<currentZombiesPerWave; i++)
    {
      // generate a random offset from the spawner
    //   Vector3 spawnOffset = new Vector3(Random.Range(-1.0f, 1.0f), 0f, Random.Range(-1.0f, 1.0f));
    //   Vector3 spawnPosition = transform.position + spawnOffset; // apply the offset to the spawner's position

      // Pick a random spawner from the list
      Transform chosenSpawner = zombieSpawners[Random.Range(0, zombieSpawners.Count)];

      // Generate a small offset to avoid stacking zombies exactly on each other
      Vector3 spawnOffset = new Vector3(Random.Range(-1.0f, 1.0f), 0f, Random.Range(-1.0f, 1.0f));
      Vector3 spawnPosition = chosenSpawner.position + spawnOffset;


      // instantiate the zombie prefab at the spawn position
      var zombie = Instantiate(zombiePrefab, spawnPosition, Quaternion.identity);

      // get the Enemy script
      Enemy enemyScript = zombie.GetComponent<Enemy>();

      // track this zombie by adding it to the list of zombies
      currentZombiesAlive.Add(enemyScript);

      yield return new WaitForSeconds(spawnDelay); // wait for the spawn delay before spawning the next zombie
    }
  }

  private void Update()
  {
    // get all the dead zombies
    List<Enemy> zombiesToRemove = new List<Enemy>();
    foreach (Enemy zombie in currentZombiesAlive)
    {
        if (zombie.isDead)
        {
            // cannot change a list while iterating over it, so we do this instead
            zombiesToRemove.Add(zombie);
        }
    }

    // remove all the dead zombies
    foreach (Enemy zombie in zombiesToRemove)
    {
        currentZombiesAlive.Remove(zombie);
    }

    // clear the list of zombies to remove
    zombiesToRemove.Clear();

    // Start cooldown if all zombies are dead
    if (currentZombiesAlive.Count == 0 && inCooldown == false)
    {
        // cooldown for the next wave
        StartCoroutine(WaveCooldownRoutine());
    }

    // run the cooldown counter
    if (inCooldown)
    {
        cooldownCounter -= Time.deltaTime;
    }
    else
    {
        // reset the cooldown counter
        cooldownCounter = waveCooldown;
    }
    cooldownCounterUI.text = cooldownCounter.ToString("F0"); // F0 = round to nearest whole number
  }

  private IEnumerator WaveCooldownRoutine()
  {
    // we are in cooldown
    inCooldown = true;
    waveOverUI.gameObject.SetActive(true); // show the wave over UI
    cooldownCounterUI.gameObject.SetActive(true);

    // create the delay
    yield return new WaitForSeconds(waveCooldown);

    // we are no longer in cooldown
    inCooldown = false;
    waveOverUI.gameObject.SetActive(false); // disable show the wave over UI
    cooldownCounterUI.gameObject.SetActive(false);

    currentZombiesPerWave *= 2; // increase the zombies per wave (double each wave)

    StartNextWave(); // start the next wave
  }
}
```

As long as you add the cubes and tag them with ZombieSpawner, then add them to the list in the inspector, things should work out well!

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

**Reloading the Weapon**

https://www.youtube.com/watch?v=gGBcpElHbIc&list=PLtLToKUhgzwm1rZnTeWSRAyx9tl8VbGUE&index=9

**Picking Up and Switching Weapons**

https://www.youtube.com/watch?v=5Q850HGytkQ&list=PLtLToKUhgzwm1rZnTeWSRAyx9tl8VbGUE&index=10

**Fixing Weapong Clipping & Adding Basic UI**

https://www.youtube.com/watch?v=ccEKFQ6p0L4&list=PLtLToKUhgzwm1rZnTeWSRAyx9tl8VbGUE&index=11

**Picking Up Ammo**

https://www.youtube.com/watch?v=p0xzU-l4NDQ&list=PLtLToKUhgzwm1rZnTeWSRAyx9tl8VbGUE&index=12

**Aiming Down Sights (ADS)**

https://www.youtube.com/watch?v=t4I1SPEjnK4&list=PLtLToKUhgzwm1rZnTeWSRAyx9tl8VbGUE&index=13

**Enemies: Nav Agent**

https://www.youtube.com/watch?v=Mcs7Ykxe6Ko&list=PLtLToKUhgzwm1rZnTeWSRAyx9tl8VbGUE&index=16

**Enemies: Zombie Model**

https://www.youtube.com/watch?v=jw-7m6dIPt4&list=PLtLToKUhgzwm1rZnTeWSRAyx9tl8VbGUE&index=17

**Enemies: State Machine**

https://www.youtube.com/watch?v=qE2IAsU_mKg&list=PLtLToKUhgzwm1rZnTeWSRAyx9tl8VbGUE&index=18

**Player Death**

https://www.youtube.com/watch?v=uCm9UzD4prI&list=PLtLToKUhgzwm1rZnTeWSRAyx9tl8VbGUE&index=20

**Enemies: Zombie Spawn**

https://www.youtube.com/watch?v=woOU6ltYdbQ&list=PLtLToKUhgzwm1rZnTeWSRAyx9tl8VbGUE&index=21
