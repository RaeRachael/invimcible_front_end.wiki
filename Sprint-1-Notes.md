### Team 'API connection - level data'

#### Coding Achievements

* Managed to connect to the level data API on the backend
* Can read the data on the backend, and use some parts of it to control the display on the screen (currently only the number of specified tiles)
* Created the CSS that controls the size and grid structure of the tiles
* Started to lay the ground work for selecting the right tile image based on the tile code

#### Challenges in Feature Implementation

* Mocking the API response for testing and creating good tests for the code.

#### Small things to think about in Future Sprints

* Currently the display is in the same, direct, code path as the API request. This should be separated.
* Current the Vim sprite (user character) isn't on the exact same grid as the tiles.
* Stronger tests on the API connection (will be easier after the output is a Tile-matrix in the front-end model) and also in the display to the screen

### Team 'Vim Can Move and Oh A Start Screen'

#### Coding Achievements

* Have a sprite, of Vim, the user can move around on the screen without a refresh
* Vim is animated while moving, and user can control the direction it faces
* Vim is moved by the correct 'hjkl' keys (Vim uses vim)
* App has a functioning start screen with links to the game and an about page.

#### Challenges in Feature Implementation

* Writing good tests in React, which is new to us, for Vim and how he is controlled and moves.

#### Small things to think about in Future Sprints

* Current the Vim sprite isn't on the exact same grid as the tiles.
* Currently there is no code to stop Vim moving if that should be impossible (eg a wall being in the way)
* Currently there is a problem if the user presses a non-'hjkl' key

### Group Work

#### Coding Achievements

* MVP achieved, A basic area that Vim moves around in
* Setting up both frontend and backend apps with jest as the testing framework
* Deploying the backend on Heroku

#### Small things to think about in Future Sprints

* Currently warning on the console about keys, 'Each child in a list should have a unique "key" prop.' Code works fine but can look into finding ways to change the code so this warning doesn't appear 
* Currently the frontend doesn't deploy on Netlify
* Looking into code climate
* Test coverage and Test strength that is currently in use