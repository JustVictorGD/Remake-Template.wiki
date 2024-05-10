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
(Victor, please help me out on what this one does -PoeDev)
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
* true_id - (Victor, I don't know what this does. - PoeDev)
### key_lost(key_id)
This gets signaled when the player loses a key via dying.
* key_id - The ID of the key lost.
## Areas
### area_loaded(area)
This gets signaled when an area is loaded.
* area - The area that is loaded.
### send_current_scene(scene)
(Victor, please document this. - PoeDev)
### open_doors_in_cutscenes
Opens the doors in the cutscene queue? (Victor, could you document this correctly please? - PoeDev)
## Object Related Signals
### paint_collected
This gets signaled upon a paint being collected.
### speed_changed(speed)
This gets signaled when the player's speed gets changed via a speed changer.
* speed - The new player speed.