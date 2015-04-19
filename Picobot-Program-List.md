We will probably want this stored in a more accessible medium like an XML database or something, just wanted to put a sample of general concepts here. Trying to name things keeping in mind a bio mob that has a PCU belt can also run Picobot Programs.
  
# Progression Examples
### Rudimentary Fix
* picobotProgramType: Heal1
* energyNeeded: 10
* loadDuration: 2
* unloadDuration: 0.5
* duration: 0
* typeOverloadDuration: 0.5
* pcuOverloadDuration: 0
* **effects**
 * awareness: +5
  
### Minor Fix
* picobotProgramType: Heal1
* energyNeeded: 20
* loadDuration: 2
* unloadDuration: 0.5
* duration: 0
* typeOverloadDuration: 0.5
* pcuOverloadDuration: 0
* **effects**
 * awareness: +10
  
### Competent Fix
* picobotProgramType: Heal2
* energyNeeded: 40
* loadDuration: 2
* unloadDuration: 0.5
* duration: 0
* typeOverloadDuration: 0.5
* pcuOverloadDuration: 0
* **effects**
 * awareness: +20
  
### Fix
* picobotProgramType: Heal2
* energyNeeded: 80
* loadDuration: 2
* unloadDuration: 0.5
* duration: 0
* typeOverloadDuration: 0.5
* pcuOverloadDuration: 0
* **effects**
 * awareness: +40
  
# Buff Examples
### Rudimentary Active Fixing
* picobotProgramType: HealOverTime1
* energyNeeded: 40
* loadDuration: 3
* unloadDuration: 0.25
* duration: 10 minutes
* typeOverloadDuration: 0.25
* pcuOverloadDuration: 0.25
* **effects**
 * _frequency(5)_ awareness: +1
  
### Rudimentary Awareness Enhancement
* picobotProgramType: AwarenessBuff1
* energyNeeded: 60
* loadDuration: 3
* unloadDuration: 1.0
* duration: 10 minutes
* typeOverloadDuration: 0.5
* pcuOverloadDuration: 0.5
* **effects**
 * awarenessMax: +10
  
# High Level Examples
Imagine high level actors with resource pool maximums in the 10,000 range.
### Kassin's Proactive Shielding
* picobotProgramType: ReactiveShield10
* energyCost: 990
* loadDuration: 10
* unloadDuration: 5 minutes
* duration: 30 minutes
* typeOverloadDuration: 1.0
* pcuOverloadDuration: 1.0
* **effects**
 * _frequency(3)_ energy: -80
 * **onStruck:** attacker.damageAwareness(50) ; energy: -100