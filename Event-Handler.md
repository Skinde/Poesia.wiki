Handles Events. Note that for keypress and keyrelease the Event Handler uses the Keyboard Handler

# References

## reference_to_conf

Reference to the [config](https://github.com/Skinde/Poesia/wiki/Config) object

## reference_to_game

Reference to the game object 

## keyboard_handler

Reference to the keyboard handler object 

# Functions

## __init__(self, ref_to_conf, ref_to_game, ref_to_keyboard_handler)

copies values from its parameters to their respective variables

## shutdown(self, event)

stops the main loop by setting the is_running value to false

## keydown(self, event)

calls the keyboard_handler to handle a keypress

## keyup(self, event)

calls the keyboard_handler to handle keyup

## handle(self, event)

checks if the event is mapped calls it's respective function using the map

## map_function(self, PygameEvent, Function)

Use it to map a [pygame event](https://www.pygame.org/docs/ref/event.html) to a function

# Maps

## mapped_events = {pygame.QUIT: shutdown, pygame.keydown: keydown, pygame.keyup: keyup}

Map of [pygame event](https://www.pygame.org/docs/ref/event.html) to function
