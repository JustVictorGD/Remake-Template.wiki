# Collectable
Collectable is the class for handling collectables. Obviously you can make collectables with this class as the base.
## Variables
### save_state
This variable determines the state the collectable is in.
* 0 - Uncollected
* 1 - Collected
* 2 - Saved

Collected means that it is collected, but it will be uncollected when the player dies.

Saved means that it is collected, but it will always remain collected no matter what.
## Callbacks
### touched_by_player()
This gets called when the player collides with the collectable. By default, this collects it and sets its save_state to 1.
### player_respawn()
This function gets called when the player respawns. By default, this will set its save_state to 0 if collected and drop it.
### checkpoint_touched()
This gets called when the player touches a checkpoint. By default, this will set its save_state to 2 if collected and saves the collectable.
## Functions
### collect()
This function makes the collectable disappear.
### drop()
This function respawns the collectable and "uncollects" it.
### save()
This function saves the collectable.
### stay_collected()
This function makes the collectable stay collected.