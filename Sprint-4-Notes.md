### Team ‘Vim starts in the correct position, and can jump on command’

#### Coding Achievements

* Vim now starts on different tiles on level one and two.
* Accessed the starting position outside the reducer, which will make scaling the game easier in the future.
* Gave Vim the ability to jump to the right across a tile upon the command ‘w’ in level two.

#### Challenges in Feature Implementation

* Finding a way to access Vim’s starting position in the stored state in redux.
* Setting that state outside of the player reducer, to allow Vim to start at different points on different levels.
* Correcting Vim’s animation whilst moving, so he faces the correct position he is being moved in.

#### Small things to think about in Future Sprints

* Implement the ‘b’ command to jump to the left of a word

### Team ‘DB and interactions'

#### Coding Achievements

* Text appears when Vim lands on an interaction with another character in the side bar.
* The text is added rather than replaced when Vim has a new interaction.
* The framework to allow a game status to be stored in DB set up on the front end. 

#### Challenges in Feature Implementation

* Deploying the App with the DB on heroku.
* Storing the API information as an entry into the table.
* Retrieving information back out of the tables.

#### Small things to think about in Future Sprints

* Look at the connection between the API and DB, making sure we have the correct name for the DB on Heroku.
* Format the text displayed in the side bar after an interaction is made.


### Team ‘Design'

#### Coding Achievements

* Level 1 layout completed.
* Level 2 layout and matching size to level 1.
* Help menu now displays within the side bar.
* Message appears above the game to indicate a user can access the help menu.

#### Challenges in Feature Implementation

* Using custom tiles created in photoshop became difficult to fit onto a grid to fit the tile sizes used.

#### Small things to think about in Future Sprints

* Getting level 2 layout completed.
* Adding in sprites for interactions on both levels.
* Implement ‘PB’ tiles to allow the use of ‘w’ command.

### Group Work

#### Coding Achievements

* Scalability: Vim can start on any selected tile on any level.
* Level 2 commands: ‘w’ added, structure for ‘b’ added.
* Interactions: Vim can now interact with other characters on both levels.
* Design: Both levels are designed, and have correct sized tiles ready to be used where ever we wish.

#### Small things to think about in Future Sprints

* Test coverage and Test strength that is currently in use.
* Feature to allow users to log into the game to save their progress over multiple visits.
* Add music loop to the game screen.