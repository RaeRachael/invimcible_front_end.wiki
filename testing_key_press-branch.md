#### Coding Achievements

* Have test for how key press detection is used in player code.
* Tests check all current cases, interactions with NPC's and blocking tiles for example

#### Challenges in Feature Implementation

* Required a little bit of thinking for the best way to mock the level data in question, solved by directly manipulating the data in the store rather than mocking the response of the API. 
* Currently the testing sequences start after the key press detection, so the eventListener isn't checked, but the function called by that listener is

#### Small things to think about in Future Sprints

* Extending this approach into the other non-react files
* Looking into how to go about testing similar code that is currently in files that also have a react component. This may require extracting that code into a separate file to allow easier exporting of them into a test file  