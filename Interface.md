### Using Containers in Controller objects

The container script has an easy interface that allows the player to move objects among any open objects and their own inventory. We probably can expand on its functionality more, but already it allows easy interaction between the object and the player. 

***

**Members**

These are important to set in the awake or start of the controller script:

var **containerName** : String  //this is the displayed text starting in top left of container.  
var **size**                    //integer total number of slots (max 12 right now).  
var **width**                   //integer number of slots per row.  
var **originPos** : Vector3     // this origin should be used as a common point for multiple containers/displays.  
var **offsetPos** : Vector3     // the offset should give the relative position (top, left) of this container.  
In the Furnace Controller I update the origins of each component in the display (controller, and both containers) and so the whole unit moves relative to this.

To control when the container is displayed you use:

var **isOpen** : boolean   
var **show** : boolean   

Both must be true to display the container GUI. This allows a separate "open / close" state that can be static. I use this to hide the container when the player walks out of range, but when it the object is selected again the container will be in the same state. 

The following members should not be used directly, as we want to use member functions. But here they are:  
var **contents**: InventoryItem[] = new InventoryItem[12]; //this holds the item data  
var **empty**= 0;  

***

**Member functions (so far)**

function **subtractItem**(itemstack : InventoryItem)   
//subtract a single item stack from this container, return amount we could not subtract  
Note that we are using an InventoryItem, which has both the id and quantity. Only an int (quantity) is returned. 

function **addItem**(itemstack : InventoryItem)   
//add a single item stack to this container, return amount we were not able to add  
Similar to subtract.

function **pollOutputMultiple**(checkRecipe : Split)   
//checks to see if given recipe can fit in available space and returns true if it can, false if it cannot  
A split holds multiple Inventory Items. This will make sure every one can fit. If true, you can then add each of these stacks and be sure they will fit.

function **pollInputSingle**(process : ProcessTypes)   
//checks for a single stack that can be broken by the given process  returns true if recipe is available, or false if no stacks can be broken with this process  
If a recipe is found, the member **pollRecipe** is set to the Split. This is checking the "product" side of the recipe, and then the process needed to split it out. If true, you can then subtract the "product" inventory item (id and quantity) that you see in the pollRecipe from this container.