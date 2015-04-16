## World Serialization
  
The StorableObject class is the lowest level class for non-block objects that exist within the game world. This includes  mechanical objects, biological growing objects, pickup objects, and articles. **This class should only be used when fixing to the cubegrid is not a workable solution.** 

### StorableObject
int InventoryItem { ID, quantity }
*float x  
*float y  
*float z  
*float rotx  
*float roty  
*float rotz  

### Pickup
Pickup extends StorableObject by adding anything needed to allow material and component drops to be picked up by the player.  
*float destroyAtThisTime

