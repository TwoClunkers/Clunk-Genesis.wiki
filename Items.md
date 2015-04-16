## World Serialization
  
The StorableObject class is the lowest level class for non-block objects that exist within the game world. We will not use it directly, but will use one of the derived classes. These will include mechanical objects, biological growing objects, pickup objects, and articles. **This group of classes should only be used when fixing to the cubegrid is not a workable solution.** 

### StorableObject  
+ int InventoryItem { ID, quantity }  
+ float x  
+ float y  
+ float z  
+ float rotx  
+ float roty  
+ float rotz  

### Pickup
Pickup extends StorableObject by adding anything needed to allow material and component drops to be picked up by the player. 

Serialized:
- float destroyAtThisTime

Non-Serialized:


### Art
Articles are intended to "spice up" the environment. We will not want a collider on some of these as they may just be "eye candy". However, without a collider and physics, we will want to pin to a block so we can destroy or drop if that block changes. 

Serialized:  
- WorldPos attachment


Non-Serialized:
- int detachRule = enumerate { touch, damage, destroy, harvest, static }  

### Bio

### Mech
