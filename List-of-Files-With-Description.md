**Build.sh:** is a build system build script
**Run.sh:** is a run script which is used to run the compiled program

**Contributor.txt:** contains the name of the members who are the contributor to the project Battleship

**Lib** folder contains all the libraries required for the program to run. 

**out.log** is the log file

**README.md** contains the instructions for building and running the project

**Resource folder contains all the resources required for the program**

* animations contains SwinGame splash and Startup text files
* Bundles Splash.txt - This loads all of the resourced used by the splash screen
* FileDialog.txt 32x32 images for files and folders
* Highscore.txt contains high score of players
* Fonts folder - contains all fonts required in the game
* Image -  contains all the image files required by the program
* panels -  Load Fonts for labels before creating panels.
* Sounds - Sound files required by the game

**src folder - contains all the codes of files**

* DeploymentController: The DeploymentController controls the players actions
* DiscoveryController: Handles battle phase 
* EndingGameController: responsible for managing the interactions at the end of a game
* GameController: esponsible for controlling the game, managing user input, and displaying the current state of the game.
* GameLogic: Handles the logic of the game
* GameResources: Loads resources for the program
* GameState: represent the state of the Battleships game play
* HighScoreController: displays and collects high score data.
* MenuController: handles the drawing and user interactions from the menus in the game
* UtilityFunctions: number of utility methods for drawing and interacting with the Mouse
* AIHardPlayer: know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit.
* AIMediumPlayer: AI player will try and destroy a ship if it has found a ship
* AIOption: Different AI Levels
* AIPlayer: AI player randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles
* AttackResult: gives the result after a shot has been made
* BattleShipsGame: add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.
* Direction: direction the ship can be oriented.
* ISeaGrid: allows each player to see and attack their opponents grid
* Player: can see an _EnemyGrid, can also check if all ships are deployed and if all ships are destroyed. A Player can also attach
* ResultOfAttack: result of an attack.
* SeaGrid: grid upon which the ships are deployed
* SeaGridAdapter: allows for the change in a sea grid view
* Ship: Ship has all the details about itself i.e ship name, number of hits taken, location
* ShipName: names of all of the ships
* Tile: Tile knows its location on the grid, if it is a ship and if it has been shot before
* TileView: Values that are visible for a given title