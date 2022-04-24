# state manager

class for storing and managing all the state in the game.

# methods

### pushState

receive StatePtr which is unique pointer to State object and push it to states stack

### popState

pop the top state from the stack and activate the next state in the stack.

### stop

empty the state stack

### is running 

return true if state stack not empty

# member variables

### bool m_showImGuiGameWindow

whether to show my ImGui window (use to hide the window if you don't use ImGui in you state)

