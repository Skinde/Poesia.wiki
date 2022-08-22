Handles keyboard events (aka Keypress and Keyrelease)

# References 

## reference_to_conf

Reference to the config object

## reference_to_game

Reference to the game object

# Maps

## mapped_key_press

Map of pygame.key to a function that should run when the key is pressed down
example:

mapped_key_press = {
    pygame.K_w: move_player_up
}

## mapped_key_release

Map of pygame.key to a function that should run when the key is released 
example:

mapped_key_released = {
    pygame.K_w: stop_moving_player_up
}

# Functions

## __init__(self, ref_to_conf, ref_to_game)

Simply copies the references from to the config and game from the parameters to it's respective values

## handle_key_press(self, key)

checks if the key is mapped and then calls the function it's mapped to

## handle_key_release(self, key)

checks if the key is mapped and then calls the function it's mapped to

## map_key_press(self, key, function)

takes two arguments key and function
maps said key press to said function
example:

poesia.keyboard_handler.map_key_press(pygame.K_w, move_player_up)

## map_key_release(self, key, function)

takes two arguments key and function 
maps said key release to said function
example:

poesia.keyboard_handler.map_key_release(pygame.K_w, stop_moving_player_up)