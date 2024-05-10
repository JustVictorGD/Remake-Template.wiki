# Collectable
Collectable is the class for handling collectables. Obviously you can make collectables with this class as the base.
## Variables
### save_state (Integer)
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
# Door
This class is used as a base for door objects.
## Enums
### DoorDirection
This is the edge the door opens to.
Values of this enum include:
* UP
* DOWN
* LEFT
* RIGHT
## Variables
### direction (DoorDirection)
This is the direction the door opens to.
### size (Vector2i)
This is the size of the door in tiles.
### play_cutscene (Bool)
Determines whether or not a cutscene will play when the door opens.
### outline (Sprite2D)
This determines the outline node of the door.
### filling (Sprite2D)
This determines the filling node of the door.
### collision_shape (CollisionShape2D)
This is used to determine the collision of the door.
### closing_speed (Float)
How fast the door closes.
### opening_speed (Float)
How fast the door opens.
### opened (Bool)
This is used to determine whether or not the door is open.
## Functions
### setup_size()
This function resizes the door to the size set by the size variable.
### open()
This will open the door.
### close()
This will close the door.
### stay_open()
This will keep the door in its opened state.