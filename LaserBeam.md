#### SUMMARY  
Uses LineRenderer to draw a laser using `material`, starting from `laserStartPoint` towards the `towardsPoint` for a distance of `laserRange`. If the beam continues to hit a block without interruption, at the end of each `tickDuration` it will run the hit block's RPC:"DamageBlock" passing `damagePerTick` as the amount to subtract from the block's health. The beam will exist for `lifeTime` duration starting when `FireLaser()` is called, the object will then destroy itself.  
#### USE  
After using `Network.Instantiate()` to create the object, use `InitLaser()` to set all parameters. Then use `FireLaser()` to fire the laser.

##### Functions
* InitLaser(laserStartPoint : Vector3, towardsPoint : Vector3, damagePerTick : int, laserRange : float, tickDuration : float, lifeTime : float, material : Material)
* FireLaser()

##### Variables
* n/a