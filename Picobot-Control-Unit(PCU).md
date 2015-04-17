## Variables
* podInstallTime = How long it takes to install a pod in seconds.
* podRemoveTime
* loadSpeed = Percentage multiplier; How quickly programs load in this PCU.
* unloadSpeed
* maxPodCount = Maximum number of [Picopod](Picopod) slots this PCU can handle. Checked when upgrading Rack.
  
## Mechanics
The PCU executes [picobot program](Picobot Program)s straight from the [Picopod](Picopod)s that are plugged into it. Each PCU can only have as many Picopods installed as it was designed to hold.  Some Picobot programs require all the PCU's resources to run so new programs will not be able to run until the PCU's resources are available again (global cooldown). Some picobot programs use techniques that can only be effective as long as there is no interference from a similar program running in the same PCU. For example, you can't run two repair programs of the same type at the same time.  
  
## Upgrading
The most basic PCU can hold a single Picopod in it's Rack. The PCU can be upgraded with a higher capacity Rack that allows more Picopods to be installed at one time.