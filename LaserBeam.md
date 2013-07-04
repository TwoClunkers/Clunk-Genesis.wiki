#### SUMMARY  
Uses LineRenderer to draw a laser using `material`, starting from `laserStartPoint` towards the `towardsPoint` for a distance of `laserRange`. If the beam continues to hit a block without interruption, at the end of each `tickDuration` it will run the hit block's RPC:"DamageBlock" passing `damagePerTick` as the amount to subtract from the block's health. The beam will exist for `lifeTime` duration starting when `FireLaser()` is called, the object will then destroy itself.  
#### USE  
After using `Network.Instantiate()` to create the object, use `InitLaser()` to set all parameters. Then use `FireLaser()` to fire the laser.

##### Functions
* InitLaser(laserStartPoint : Vector3, towardsPoint : Vector3, damagePerTick : int, laserRange : float, tickDuration : float, lifeTime : float, material : Material)
* FireLaser()

##### Variables
* n/a

##### Examples
Fires a laser beam from {0,0,0} towards {3,4,0} doing 30 damage every 0.2 seconds. The laser ends where it collides with a block or when it reaches 3.0 units on the defined vector. It exists for 0.6 seconds and is rendered using `laserMaterial`.  

    var laserBeamOne : LaserBeam;
    laserBeamOne.InitLaser(Vector3(0,0,0), Vector3(3,4,0), 30, 3.0, 0.2, 0.6, laserMaterial);
    laserBeamOne.FireLaser();