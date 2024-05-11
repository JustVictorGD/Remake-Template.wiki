# AreaManager
## Constants
### AREA_SIZE (Vector2)
The size of the area in tiles.
## Variables
### player_position (Vector2)
This is the position of the player.
### current_position (Vector2i)
The current area position(?)
### respawn (Dictionary)
The player's respawn position when they die.
* "position" (Vector2) - The position the player spawns at.
* "area_file_path" (String) - The file path of the area the player respawns at.
### current_checkpoint (Dictionary)
The current checkpoint the player will respawn at.
* "id" (Int) - The id of the checkpoint in the area.
* "area_file_path" (String) - The file path of the area the checkpoint is in.
* "can_update" (Bool) - If the checkpoint can update.
### current_level_name (String)
The name of the current level.
### current_area_name (String)
The current name of the area that appears at the bottom of the HUD.
### current_area_file_path (String)
The current area's file path.
### player_currently_dead (Bool)
This is true when the player is dead.
### player_previously_dead (Bool)
???
### money (Dictionary)
The amount of money collected and the max amount of money in the level.
* "amount" (Int) - The current amount of money collected.
* "requirement" (Int) - The total amount of money in the level.
* "satisfied" (Bool) - Whether or not all the coins in the level have been collected.
### object_id_generation (Dictionary)
Used to automatically assign IDs to certain objects.
* "coin" (Int) - Current coin ID.
* "key" (Int) - Current key ID.
* "checkpoint" (Int) - Current checkpoint ID.
### cutscene_info (Dictionary)
TO BE DOCUMENTED
* "key_collected" (Int) - The key ID collected.
* "money_reached" (Int) - The amount of money collected.
### save_data (Dictionary)
This will contain the game's save data.
### coordinates_data (Dictionary)
TO BE DOCUMENTED
### door_info (Dictionary)
TO BE DOCUMENTED
### money_thresholds (Array)
Something related to gold doors. (Will be documented better)
### deaths (Int)
The amount of times the player has died.
### current_scene (Node2D?)
The current scene's object.
### time (Float)
The amount of time passed in the level.
### total_seconds (Int)
The total amount of seconds that has passed in the level.
### hours (Int)
Amount of hours that have passed.
### minutes (Int)
Amount of minutes that have passed.
### seconds (Int)
Amount of seconds that have passed.
### milliseconds (Int)
Amount of milliseconds that have passed.
### time_string (String)
The time shown on the timer on the bottom right.
### millisecond_string (String)
The string separate from time_string that specifically shows the milliseconds.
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