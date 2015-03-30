![Bot Avatar Limits](https://cloud.githubusercontent.com/assets/4841483/6888340/d0bd3ccc-d62e-11e4-835c-c3f30f1d2741.png)
This Gimp file is here: \Assets\Resources\Planning\Bot Avatar Template.xcf  
The image is split into many layers. Light green is the collision capsule.  
  
## Unity dimensions
Offsets are from the center of the Capsule (x,y,z). The Z axis is perpendicular to the face of the avatar.
  
**Collider Capsule**
* Width: 0.98
* Height: 1.75
  
**Head**
* Height: 0.375
* Origin(Bottom): 0, 0.5, 0
  
**Body**
* Height: 0.875
* Origin(Bottom): 0, -0.375, 0
  
**Drive**
* Height: 0.5
* Origin(Top): 0, -0.375, 0  
  
***
_Ross: The sizing and offsets above are a good starting point. I think it's too limiting to set a static coordinate as a mount position. Each component should have its own parameters that define where it mounts to other components and how other (child) components can mount to it. This way we can have drives, bodies, and heads of any size, varying the appearance of bots greatly. I also want components to influence the collision capsule- if I put together a small bot it should be able to fit in small places. The mount point should be a vector separate from the origin. Hardpoints for mounting child components should have a location and rotation- imagine having a mining laser mounted on the left shoulder of your bot and a Goop launcher held in it's right appendage._