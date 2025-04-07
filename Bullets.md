We instantiate a bullet rather than using a ray cast. To do this, we instantiate the bullet in the weapon script, and then despawn it after some time.
* This will make bullets fall after some distance (projectile) rather than being hitscan like a ray cast! 

## Creating the Bullet in Unity
* Create a capsule with very small scale 
* Give this capsule a Rigidbody. This Rigidbody should have:
    * A small mass (we use 0.3)
    * No rotation (freeze the X, Y, and Z rotation in Constraints tab)
    * Interpolation on! This smoothly guesses the position between the last two physics updates, preventing the bullet from using raw physics and looking jittery
    * Collision Detection: Continuous Dynamic (modes explained on Collision Detection page)

