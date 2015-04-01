## AnimatorController (acRat)
* The _speed_ parameter sets the speed at which movement animations play. If speed < 0.1 an idle animation will play. If speed > 0.1 a walking animation will play. If speed > 0.5 a run animation will play.
* The _sniff_ trigger will play a stationary sniffing animation, speed must be < 0.1.
* The _chomp_ trigger will play a stationary frontal biting attack animation, speed must be < 0.1.
* Setting _isLayingDown_ to true will animate the rat laying down in place, speed must be < 0.1.
* Setting _isFalling_ to true will continuously animate the rat as if it is falling until it is set to false.
* the _die_ trigger will transition the rat into a dead pose.
* The _revive_ trigger is for debugging.
* _isDead_ is currently unused.  
  
![](https://cloud.githubusercontent.com/assets/4841483/6883920/751741ba-d584-11e4-89ee-5ab021fbd88b.png)