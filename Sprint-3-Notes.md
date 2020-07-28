### Team 'Interaction'

#### Coding Achievements

* Added functionality of ':' top bring up text box to enter VIM commands
* When ':' pressed all game controls are disabled
* When ':' is removed text box disappears and game controls are enabled again
* ':q' command exits the game and redirects to start screen
* ':h' brings up help screen when 'Enter' is hit

#### Challenges in Feature Implementation

* When VIM reaches an interactive tile some text should appear in the box to the left of the game map. Still ongoing......

### Team 'Blockers'

#### Coding Achievements

* VIM now blocked by any tile that has a property of {blocked: true}
* 

### Group Work

#### Coding Achievements

* Having hit a blocker at the end of Sprint 2 in trying to implement collision detection we decided as a group to implement a large refactor of our code using Redux and reducers to store state.
* This was a big decision but we managed to get the code changed and working again by lunch time.
* As a result we found it much easier to access information stored in state and manipulate the date to create the features we wanted.

#### Small things to think about in Future Sprints

* Still working on the interaction element and currently not able to get new ADD_SCRIPT payload to render on the screen when VIM hits interactive character square
* If time permits it would be great to have a 'w' command that jumps to the next non-blocked tile. 