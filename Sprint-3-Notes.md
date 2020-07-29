### Team 'Interaction'

#### Coding Achievements

* Added VIM functionality ':' to bring up text box to enter further VIM commands
* When ':' pressed all game controls are disabled
* When ':' is removed text box disappears and game controls are reenabled
* ':q' command exits the game and redirects to start screen
* ':h' brings up help screen when 'Enter' is hit

#### Challenges in Feature Implementation

* When VIM reaches an interactive tile, dialogue should appear in the box to the left of the game map. In progress.

### Team 'Blockers & Starting Position'

#### Coding Achievements

* VIM now blocked by any tile that has a property of {blocked: true}
* Vim's starting position to be determined by an object, StartingPoint{x:, y:}, that is sent from the backend. The coordinates to determine where Vim starts at each level.

#### Challenges in Feature Implementation
* The blockers took some understanding of Redux in order to access the stored data to determine whether the accessible tile is blocked or not.
* For the same reason as above, setting the starting point has proven tricky, especially when the initialState, which includes the startingPoint, is set in the player reducer, which in turn is a constituent part of the store object, alongside the stored data from the API. This makes the stored data inaccessible in the player reducer, as it is an infinite loop.

### Team 'API'

#### Coding Achievements
* Backend data now transmits levelData which includes a startingPosition object, and a mapArray object.
* The backend data has be reconfigured to only load the level data requested from the front end, which makes the load quicker and more scalable.

#### Challenges in Feature Implementation
* It requires some amending of the frontend receipt of data, as it has changed the format of the JSON data.

### Group Work

#### Coding Achievements

* Having hit a blocker at the end of Sprint 2 in trying to implement collision detection we decided as a group to implement a large refactor of our code using Redux and reducers to store state.
* This was a big decision but we managed to get the code changed and working again by lunch time.
* As a result we found it much easier to access information stored in state and manipulate the data to create the features we wanted.

#### Small things to think about in Future Sprints

* Still working on the interaction element and currently unable to get new ADD_SCRIPT payload to render on the screen when VIM hits interactive character square
* If time permits, it would be great to have a 'w' command that jumps to the next non-blocked tile. 