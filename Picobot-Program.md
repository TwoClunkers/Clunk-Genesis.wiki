Picobot Programs are run by the [Picobot Control Unit(PCU)](Picobot Control Unit(PCU)). They are usually found stored within Picopods.
  
## Variables
* picobotProgramType = Type/Class of program. Some programs cannot run at the same time as other programs of the same class.
* Execution Cost:
 * awarenessCost = Initial Awareness cost to run the program.
 * energyCost = Initial Energy cost to run the program.
 * fluidCost = Initial Fluid cost to run the program.
* execRequirements = List of requirements to run the program including Stat requirement and any other conditions.
* loadDuration = How long it takes to load the program.
* unloadDuration = (cooldown) How long until this program can be used again.
* duration = How long the program will be active.
 * 0 = No duration, it is a one-time effect.
* typeOverloadDuration = (class cooldown) How long until another program of the same type can be run.
* pcuOverloadDuration = (global cooldown) How long until any other program can be run.
* effects = List of all effects.