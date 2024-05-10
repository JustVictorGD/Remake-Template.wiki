# AreaManager
TO BE DOCUMENTED
# GameState
## Variables
### finish_touched (Bool)
Determines if the player finished the level.
### player_outline (Color8)
This is the color of the player's outline.
### player_filling (Color8)
This is the color of the player's filling.
# GlobalSignal
These are signals that get called when certain events occur.
## Player Actions
### player_death
This gets signaled upon the player dying.
### player_respawn
This gets signaled upon the player respawning.
## Checkpoints
### checkpoint_touched
This gets signaled when the player touches a checkpoint.
### update_checkpoint
Helps the game understand that a checkpoint has been touched.
### finish
This gets signaled when the player finishes the level.
## Collectables
### coin_collected
This gets signaled when the player collects a coin.
### diamond_collected
This gets signaled when the player collects a diamond.
### money_lost
This gets signaled when the player loses money via dying.
### coin_requirement_met
This gets signaled when the player collects all the coins and diamonds in the level.
### coin_requirement_lost
This gets signaled when the player loses money after they collected all the coins and diamonds in the level.
### key_collected(key_id, true_id)
This gets signaled when the player collects a key.
* key_id - The ID of the key collected.
* true_id - The unique key ID of the key generated when the area is loaded. Used for connecting to specific elements in the keys array.
### key_lost(key_id)
This gets signaled when the player loses a key via dying.
* key_id - The ID of the key lost.
## Areas
### area_loaded(area)
This gets signaled when an area is loaded.
* area - The area that is loaded.
### send_current_scene(scene)
Sends the current owner scene object to be stored and accessed in AreaManager.
### open_doors_in_cutscenes
Triggers the door's opening inside of a cutscene.
## Object Related Signals
### paint_collected
This gets signaled upon a paint being collected.
### speed_changed(speed)
This gets signaled when the player's speed gets changed via a speed changer.
* speed - The new player speed.