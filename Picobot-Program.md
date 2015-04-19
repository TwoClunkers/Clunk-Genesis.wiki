Picobot Programs are run by the [Picobot Control Unit(PCU)](Picobot Control Unit(PCU)). They are usually found stored within Picopods.
  
## Variables
* picobotProgramType = Type/Class of program. Some programs cannot run at the same time as other programs of the same class.
* energyNeeded = How much energy it will cost to run the program. This cost is deducted from the Energy stat at the end of loadDuration.
* loadDuration = How long it takes to load the program.
* unloadDuration = (cooldown) How long until this program can be used again.
* duration = How long the program will be active.
 * 0 = No duration, it is a one-time effect.
* typeOverloadDuration = (class cooldown) How long until another program of the same type can be run.
* pcuOverloadDuration = (global cooldown) How long until any other program can be run.