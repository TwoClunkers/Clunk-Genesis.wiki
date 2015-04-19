We will probably want this stored in a more accessible medium like an XML database or something, just wanted to put a sample of general concepts here. Keep in mind a bio mob that has a PCU belt can also run Picobot Programs.
  
# Progression Examples  
**Rudimentary Repair**  
* picobotProgramType: Heal1
* energyCost: 10
* loadDuration: 2
* unloadDuration: 0.5
* duration: 0
* typeOverloadDuration: 0.5
* pcuOverloadDuration: 0
* **effects**
 * awareness: +5
  
**Minor Repair**  
* picobotProgramType: Heal1
* energyCost: 20
* loadDuration: 2
* unloadDuration: 0.5
* duration: 0
* typeOverloadDuration: 0.5
* pcuOverloadDuration: 0
* **effects**
 * awareness: +10
  
**Competent Repair**  
* picobotProgramType: Heal2
* energyCost: 40
* loadDuration: 2
* unloadDuration: 0.5
* duration: 0
* typeOverloadDuration: 0.5
* pcuOverloadDuration: 0
* **effects**
 * awareness: +20
  
**Repair**  
* picobotProgramType: Heal2
* energyCost: 80
* loadDuration: 2
* unloadDuration: 0.5
* duration: 0
* typeOverloadDuration: 0.5
* pcuOverloadDuration: 0
* **effects**
 * awareness: +40
  
# Buff Examples
**Rudimentary Active Repairs**  
* picobotProgramType: HealOverTime1
* energyCost: 40
* loadDuration: 3
* unloadDuration: 0.25
* duration: 10 minutes
* typeOverloadDuration: 0.25
* pcuOverloadDuration: 0.25
* **effects**
 * _frequency(5)_ awareness: +1
  
**Rudimentary Awareness Enhancement**  
* picobotProgramType: AwarenessBuff1
* energyCost: 60
* loadDuration: 3
* unloadDuration: 1.0
* duration: 10 minutes
* typeOverloadDuration: 0.5
* pcuOverloadDuration: 0.5
* **effects**
 * awarenessMax: +10
  
# High Level Examples
Imagine high level actors with resource pool maximums in the 10,000 range. Also, keep in mind other factors that will be in play like other buffs and advanced equipment that will let them run programs faster and reduce costs. A well equipped actor with high level gear, buffs, and full Fluid level could cut a 10 second loadDuration in half.  
  
**Kassin's Proactive Shielding**  
* picobotProgramType: ReactiveShield10
* energyCost: 990
* fluidCost: 200
* loadDuration: 10
* unloadDuration: 5 minutes
* duration: 30 minutes
* typeOverloadDuration: 1.0
* pcuOverloadDuration: 1.0
* **effects**
 * _frequency(5)_ energy: -70
 * _frequency(5)_ awareness: +5
 * _onStruck:_ attacker.buff(awarenessGimpChance,percent=10,duration=3)
 * _onStruck:_ attacker.damageAwareness(50)
 * _onStruck:_ energy: -100
  
**Onshuu's Invasive Fluid Conversion**  
* picobotProgramType: Converter10
* fluidCost: 500
* awarenessCost: 50
* loadDuration: 5
* unloadDuration: 15
* duration: 0
* typeOverloadDuration: 0.5
* pcuOverloadDuration: 0.0
* **effects**
 * energy: +410
 * gimp(fluid, amount=2)
 * gimp(awareness, amount=1)