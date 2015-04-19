Picobot Programs are run by the [Picobot Control Unit(PCU)](Picobot Control Unit(PCU)). They are usually found stored within Picopods.  
* [Pico Program Examples](Pico Program Examples)
  
## Variables
* picobotProgramType = Type/Class of program. Some programs cannot run at the same time as other programs of the same class.
* executionCost = List of initial costs to begin executing the program. Can include resource pools, inventory items. Common costs: energyCost, awarenessCost, fluidCost
* execRequirements = List of requirements to run the program including any Stat, resource pool, inventory item, or world objects. (ie. minimum Energy, special item in inventory, minimum Intelligence)
* loadDuration = How long it takes to load the program.
* unloadDuration = (cooldown) How long until this program can be used again.
* duration = How long the program will be active.
 * 0 = No duration, it is a one-time effect.
* typeOverloadDuration = (class cooldown) How long until another program of the same type can be run.
* pcuOverloadDuration = (global cooldown) How long until any other program can be run.
* effects = List of all effects.