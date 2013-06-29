**The Player Interface**
The player will be controlling their droid in 2d space, primarily with the keyboard and targeting with the mouse. A small number of items or blocks can be held, and this will show in player inventory, allowing selection of item to be placed. 

Done! - Player can move left, right, and jump.

Done! - Player can damage blocks with mining beam.

Done! - allow inventory items to be selected and dropped into containers.

to do - allow inventory items to be dropped into playing field as physics objects.

to do  - create an “info” window that can toggle on and off, showing data and story content for currently selected item.

idea - toggle or set “modes” with hotkeys. this would allow the beam to switch from “mine” to “select” to “place”. 

to do - develop player health concept (component based vs. single health bar)

to do - revise block placement functionality for previewing placement

to do - soften camera movement, this will require some modification to the InputController and/or CharacterMotor to make sure camera movement changes don’t interfere with character control. (I believe inputs are being normalized against main camera rotation)
