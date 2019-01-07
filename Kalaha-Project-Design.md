# Table of Contents
1. [Planning & Design](#design)
    <br> a. [Chosen frameworks](#frameworks)
    <br> b. [High level project design](#project-design)
2. [Implementation](#implementation)
    <br> a. [Implemtation steps](#steps)
3. [Project structure & API specification](#api)
    <br> a. [Kalaha-model](#model)
    <br> b. [kalaha-service](#service)
    <br> c. [Kalaha-ui](#ui)
    <br> d. [kalaha-utils](#utils)
    <br> e. [kalaha-web](#web)
# Planning & Design <a name="design"></a>
*The purpose of this section is to give a bit of insight into the design process that was followed to plan the structural design and execution of the Kalaha project.* <br><br>
<sup>Time-to-completion: 2 days</sup>

## Choosen frameworks <a name="frameworks"></a>
### Spring-boot:
Spring-boot was used to reduce development, testing and integration time. Spring-boot provides most of the boilerplate code and tedious project configurations which allowed me to focus on the task at hand, instead of spending a lot of time configuring my project. Spring also provides a embedded HTTP server, tomcat. Another big advantage of Spring is that it easily integrates with Maven and Vaadin.
    <br><br>
### Maven:
Maven was used as a project management tool, to simplify dependency management, testing my application and creating the necessary JAR files.
<br><br>
**Alternative**: Gradle
<br><br>
### Vaadin:
Vaadin was used as a web-application framework that allowed me to easily create beautiful UI components, written in java code, runs on the JVM and rendered in HTML. Vaadin also automates all communication between the browser and the server, which saves time and reduces boilerplate code.
<br><br>
**Alternative**: Blade
<br><br>
## High level project design <a name="project-design"></a>
### Design Project structure:
* Kalaha Board Objects - Lower level board objects
* Kalaha Board Service - Binds UI components with actual board objects
* Kalaha Board User Interface - Interface that allows a game of kalaha to be played
* Kalaha Board Utils - Any utility classes
* Kalaha Web application - Deploys the UI to web endpoint <br><br> ![](https://github.com/iggydv/Kalaha/blob/master/screenshots/high-level-design.png)

### Board Objects design
* Define the various board components:
    * Board
    * Pit
    * Kalaha
    * Player
* Define object relationships <br><br> ![](https://github.com/iggydv/Kalaha/blob/master/screenshots/object-relationship.png)
    
### UI Objects design 
*To keep the UI classes clean and modular the UI was split into custom UI components. Each custom component was created using the builder design pattern: Creating complex objects consisting out of simple UI objects using a step-by-step approach.* <br><br>
**Custom Components**:
* Logo Panel
* Board Panel
* Player Registration Popup Window
* Settings Panel <br><br> ![](https://github.com/iggydv/Kalaha/blob/master/screenshots/UI-layout.png)

# Implementation <a name="implementation"></a>
*The purpose of this section is to give a bit of insight into the development process of the Kalaha project.* <br><br>
<sup>Time-to-completion: 7 days</sup>

## Implemtation steps <a name="steps"></a>
* Set up **Git** repository <br>
Github was used as an online repository, providing safe storage and version control for this project
* Defined skeleton project structure
    * Create Maven project with all the necessary dependencies: *Spring*, *Vaadin*
    * **Project Structure**:
        * `Kalaha-model`
        * `kalaha-service`
        * `kalaha-ui`
        * `kalaha-utils`
        * `kalaha-web`
* Implemented logging with `SL4J`
* Implemented `kalaha-web` 
    * Ensured the Web application is launched correctly without any exceptions
    * Ensured the Web application is available on http://localhost:8080
* Implemented `Kalaha-model` objects:
    * Kalaha internal objects:
        * `Board`
        * `Kalaha`
        * `Pit`
        * `Player`
    * **Test Driven Development** *(TDD)* was used to define object functionality & relationships
    * Defined all unit tests
    * All tests failed on first execution as expected
    * Implemented functions within each class
    * All tests passed successfully
* Implemented `kalaha-ui` components
    * Using the builder pattern components were created with a step-by-step approach:<br> **init**, **layout**, **setClickerListeners**, **createComponent***
    * The following custom components were created:
        * `KalahaBoardLayoutFactory`
        * `KalahaLogoLayoutFactory`
        * `KalahaRegisterPlayerLayoutFactory`
        * `KalahaSettingsLayoutFactory`
        * Main UI component `KalahaUI`
    * Ensured the Web application is still launched correctly without any exceptions
    * Ensured the Web application is available on http://localhost:8080/kalaha
    * Ensured that all components are rendered correctly and looks appealing
* Implemented `kalaha-service`
    * Bound all `kalaha-ui` components with their corresponding `Kalaha-model` components
    * Added Unit tests to ensure components function as expected
* Implemented `kalaha-utils` as a general utility class
    * `BoardStringUtils` was created to cater for a change in language requirements
* Added additional integration & edge-case tests
* Extensive manual testing was performed to ensure functionality
* Dockerization of the **Kalaha** project
    * Added a `Dockerfile` containing the web-application JAR file
    * Built the container
    * Extensive manual testing was performed to ensure functionality
    * Pushed the `Docker image` to `dockerhub` for easy access
* Added User documentation

# Project structure & API specification <a name="api"></a>
*The purpose of this section is to give a small description of each module present in the Kalaha project.* <br><br>
## Kalaha-model <a name="model"></a>
The `Kalaha-model` module provides the fundamental building blocks of the Kalaha board game.<br>The module consists of the following classes:<br> `Board`, `Kalaha`, `Pit`, `Player`
#### Board
A typical kalaha Board consists of 12 Pits & 72 stones, each side of the board has 1 Kalaha and 6 pits, which is filled with 6 stones each. Each Player may only pick up stones from its own pits and add stones to
its own kalaha.

<details><summary>List of Board functions</summary>
<p>

* `initializeBoard()`
    ```
    /**
     * Initialize all the pits & kalahas to have their initial stones
     */
    ```
* `emptyPit(int pitIndex)` <br>
    ```
    /**
     * @param pitIndex The index of the Pit that should be emptied
     */
    ```
* `getStonesInPit(int pitIndex)` <br>
    ```
    /**
     * @param pitIndex The index of the @{@link Pit} requested pit
     * @return amount of stones in the requested pit
     */
    ```
* `addToPit(int pitIndex, int stonesAmount)` <br>
    ```
    /**
     * @param pitIndex     The index of the Pit that should be edited
     * @param stonesAmount The amount of stones that should be added to the Pit
     */
    ```
* `getPit(int index)` <br>
    ```
    /**
     * @param index of the required Pit
     * @return the Pit at the specific index
     */
    ```
* `getPits()` <br>
    ```
    /**
     * @return the Pit  array associated with this board
     */
    ```
* `addToKalaha(Player player, int stonesAmount)` <br>
    ```
    /**
     * @param player       The player to which's kalaha we need to add stones
     * @param stonesAmount The amount of stones that needs to be added to the Players link Kalaha
     */
    ```
* `getKalaha(Player player)` <br>
    ```
    /**
     * @param player who's Kalaha is required to be returned
     * @return the players Kalaha
     */
    ```
* `endGameCondition()` <br>
    ```
    /**
     * @return true:    if any player's pits are all empty
     *         false:   if both player's pits aren't all empty
     */
    ```
* `winnigPlayer()` <br>
    ```
    /**
     * Compares the players Kalahas to determine the winner
     *
     * @return the BoardStringUtils enum associated with the winning player
     */
    ```
* `setPlayer1(Player player)` <br>
    ```
    /**
     * Sets the player1 variable to reference a specific Player Object
     *
     * @param player the player object to be associated with player1
     */
    ```
* `setPlayer2(Player player)` <br>
    ```
    /**
     * Sets the player1 variable to reference a specific Player Object
     *
     * @param player the player object to be associated with player2
     */
    ```
</p>
</details>

#### Pit
A Board Object consists of multiple Pit objects, which are editable by the Player associated with that side
<details><summary>List of Pit functions</summary>
<p>

* `emptyPit()`
    ```
    /**
     * Sets the amount of stones in the pit to zero
     */
    ```
* `receiveStones(int amountStones)`
    ```
    /**
     * Allows a pit to receive a certain amount of stones
     * @param amountStones The amount of stones to be added to the specific pit
     */
    ```
* `getStones()`
    ```
    /**
     * @return The amount of stones allocated to a pit
     */
    ```
* `setStones(int stones)`
    ```
    /**
     * @param stones Hard set the amount of stones to a certain amount
     */
    ```
</p>
</details>

#### Kalaha
A Special type of pit element that does not allow for it's contents to be emptied. Initialized with no stones<br>
Extends the **Pit** class 

#### Player
Each user is assigned a player name at the start of the game, which is used to keep track of the amount of stones a certain player has in their kalaha
<details><summary>List of Player functions</summary>
<p>

* `setKalaha(Kalaha kalaha)`
    ```
    /**
     * @param kalaha a reference of the kalaha the player will be associated with
     */
    ```
* `getKalaha()`
    ```
    /**
     * @return Kalaha that is associated with this player
     */
    ```
* `getPlayerName()`
    ```
    /**
     * @return this Player's name
     */
    ```
* `setPlayerName(String playerName)`
    ```
    /**
     * @param playerName set the player name
     */
    ```
</p>
</details>

## kalaha-service <a name="service"></a>
The `Kalaha-service` module acts as a binding agent between the UI and functional game objects that provides the UI with game logic.<br>The module consists of the following classes:<br> `BoardService`, `BoardRestService`
#### BoardService
Acts as a link between the Kalaha Board objects and the Kalaha Web Application's UI.
<details><summary>List of BoardService functions</summary>
<p>

* `reset()`
    ```
    /**
     * Resets the game by creating a new Board Object
     */
    ```
* `assignPlayerName(String playerName)`
    ```
    /**
     * Instantiate the player to either player-1 or player-2
     *
     * @param playerName the player's name
     */
    ```
* `assignPlayerOne(String playerName)`
    ```
    /**
     * Instantiate Player-1
     *
     * @param playerName Create a new Player object with playerName
     */
    ```
* `assignPlayerTwo(String playerName)`
    ```
    /**
     * Instantiate Player-2
     *
     * @param playerName Create a new Player object with playerName
     */
    ```
* `startGame()`
    ```
    /**
     * @return true:   Both Players instances have been instantiated
     *         false:  One or Both Players still need to be instantiated
     */
    ```
* `play(int pitIndex)`
    ```
    /**
     * Possible Scenarios:
     * ===================
     * - The selected pit is empty the player will stay the active player
     * - The player picks a pit, containing x amount of stones, the pit is emptied and distributed to the players right
     * - The player distributes 1 stone to each pit, including it's own Kalaha
     * - The last stone is distributed to the players Kalaha, the player will stay the active player
     * - The last stone is distributed to one of the players own pits the player collects all the stones from that pit
     *   and and the directly opposite pit and places it in its kalaha
     * - The game ends when all the pits of one player is empty
     * - The winner is the player with the most stones in it's kalaha
     *
     * @param pitIndex The Pit which has been selected by the Player
     */param playerName Create a new Player object with playerName
    ```
* `getNextPlayer()`
    ```
    /**
     * @return Player object representation of the non-active player
     */
    ```
* `endGameCondition()`
    ```
    /**
     * @return true:    Any player's pits are all empty
     *         false:   Both player's pits aren't all empty
     */
    ```
* `setGameOver()`
    ```
    /**
     * Set the gameOver flag
     */
    ```
* `isGameOver()`
    ```
    /**
     * @return true:    @endGameCondition has been met
     *         false:   otherwise
     */
    ```
* `collectOppositeStones(int index)`
    ```
    /**
     * A player has distributed a stone into one of its own empty pits, all the stones
     * from their own pit, plus the opposite pit, will be placed in their own kalaha
     *
     * @param index the pit index for which the opposite pit needs to be emptied
     */
    ```
* `getPlayer1()`
    ```
    /**
     * @return the Player object representation for player-1
     */
    ```
* `getPlayer2()`
    ```
    /**
     * @return the Player object representation for player-2
     */
    ```
* `setActivePlayer(Player activePlayer)`
    ```
    /**
     * @param activePlayer Player who's introducing change to the board
     */
    ```
* `getActivePlayer()`
    ```
    /**
     * @return the Player who's introducing change to the board
     */
    ``` 
* `getActivePlayerEnum()`
    ```
    /**
     * @return BoardStringUtils that represents the active player
     */
    ``` 
* `getBoard()`
    ```
    /**
     * @return Board, that is represented by the UI Board component
     */
    ``` 
* `getKalahaStones(Player player)`
    ```
    /**
     * @return the amount of stones in the Player's kalaha        
     */
    ``` 
</p>
</details>

#### BoardRestService
This REST API consists of a single REST endpoint, that reads from the help.txt file, to be used as guidance for the players.

<details><summary>List of BoardRestService functions</summary>
<p>

* `help()`
    ```
    /**
     * @return String copy of the content found in help.txt at http://localhost:8080/help
     */
    ```
* `convertStreamToString(InputStream inputStream)`
    ```
    /**
     * @param inputStream to be converted to string
     * @return String representation of the InputStream
     * @throws IOException
     */
    ```
</p>
</details>

## Kalaha-ui <a name="ui"></a>
The `Kalaha-ui` module provides all functional and non-functional vaadin UI components.<br>The module consists of the following classes:<br> `KalahaBoardLayoutFactory`, `KalahaLogoLayoutFactory`, `KalahaRegisterPlayerLayoutFactory`, `KalahaSettingsLayoutFactory`, `KalahaUI`

#### KalahaBoardLayoutFactory
Board UI component.
<details><summary>List of KalahaBoardLayoutFactory functions</summary>
<p>

* `init()`
    ```
    /**
    * Initializes each component on the BoardLayout
    *
    * @return an initialized BoardLayout Component
    */
    ```
* `layout()`
    ```
    /**
    * Arranges each component on the BoardLayout
    *
    * @return an arranged BoardLayout Component
    */
    ```
* `setClickerListeners()`
    ```
    /**
    * Adds ClickListeners to Buttons to provide functionality to this component
    *
    * @return a BoardLayout with functional buttons
    */
    ```
* `updateUI()`
    ```
    /**
    * Acts as a refresh for UI components
    *
    * @return a new view of the board, with updated values
    */
    ```
* `updatePitButtons()`
    ```
    /**
    * Update the button captions to reflect it's Pit counterpart
    */
    ```
* `disablePlayer2Pits()`
    ```
    /**
    * Disable all the Buttons on Player-2's side
    * Pit index [6] -> [11]
    */
    ```
* `disablePlayer1Pits()`
    ```
    /**
    * Disable all the Buttons on Player-1's side
    * Pit index [0] -> [5]
    */
    ```
* `createWinnerPopUp()`
    ```
    /**
    * Creates a popup window that displays the winning Player's name
    * @param winner is the BoardStringUtils enum received from the BoardService
    *               PLAYER 1:  Player-1 is the winner
    *               PLAYER 2:  Player-2 is the winner
    *               TIE:       The game is tied
    */
    ```
* `createNotification()`
    ```
    /**
    * Creates a Notification on the UI, indicating that the reset button needs to be clicked
    * to reset the game.
    */
    ```
* `createImage(String imagePath)`
    ```
    /**
    * @param imagePath where the logo can be found
    * @return an Image that can be used on a UI
    */
    ```
* `createComponent()`
    ```
    /**
    * @return a BoardLayout component
    */
    ```
</p>
</details>

#### KalahaLogoLayoutFactory
Logo UI component.
<details><summary>List of KalahaLogoLayoutFactory functions</summary>
<p>

* `init()`
    ```
    /**
    * Initializes each component on the LogoLayout
    *
    * @return an initialized LogoLayout Component
    */
    ```
* `layout()`
    ```
    /**
    * Arranges each component on the LogoLayout
    *
    * @return an arranged LogoLayout Component
    */
    ```
* `createImage(String imagePath)`
    ```
    /**
    * @param imagePath where the logo can be found
    * @return an Image that can be used on a UI
    */
    ```
* `createComponent()`
    ```
    /**
    * @return a LogoLayout component
    */
    ```

</p>
</details>

#### KalahaRegisterPlayerLayoutFactory
Player Registration UI component.
<details><summary>List of KalahaRegisterPlayerLayoutFactory functions</summary>
<p>

* `init()`
    ```
    /**
    * Initializes each component on the RegisterPlayerLayout
    *
    * @return an initialized RegisterPlayerLayout Component
    */
    ```
* `layout()`
    ```
    /**
    * Arranges each component on the RegisterPlayerLayout
    *
    * @return an arranged RegisterPlayerLayout Component
    */
    ```
* `setClickerListeners()`
    ```
    /**
    * Adds ClickListeners to Buttons to provide functionality to this component
    *
    * @return a RegisterPlayerLayout with functional buttons
    */
    ```
* `createComponent()`
    ```
    /**
    * @return a RegisterPlayerLayout component
    */
    ```
</p>
</details>

#### KalahaSettingsLayoutFactory
Settings UI component.
<details><summary>List of KalahaSettingsLayoutFactory functions</summary>
<p>

* `init()`
    ```
    /**
    * Initializes each component on the SettingsLayout
    *
    * @return an initialized SettingsLayout Component
    */
    ```
* `layout()`
    ```
    /**
    * Arranges each component on the SettingsLayout
    *
    * @return an arranged SettingsLayout Component
    */
    ```
* `setClickerListeners()`
    ```
    /**
    * AddsClickListeners toButtons to provide functionality to this component
    *
    * @return a SettingsLayout with functional buttons
    */
    ```
* `createPopUpView()`
    ```
    /**
    * Create a popup view containing stating Game Rules. These rules are acquired through a REST API call to:
    * http://localhost:8080/help
    *
    * @return a PopupView that can be added to a component
    */
    ```
* `createComponent()`
    ```
    /**
    * @return a KalahaSettingsLayoutFactory component
    */
    ```
</p>
</details>

#### KalahaUI
Main UI component.

<details><summary>List of KalahaSettingsLayoutFactory functions</summary>
<p>

* `init(VaadinRequest vaadinRequest)`
    ```
    /**
     * Initialize all the required UI Components
     *
     * @param vaadinRequest
     */
    ```
* `createPlayerRegistrationWindow()`
    ```
    /**
     * Creates an initial window to allow for player initialization
     */
    ```

</p>
</details>

## kalaha-utils <a name="utils"></a>
The `Kalaha-utils` module provides general utilities to the other modules in the project.<br>The module currently consists of the following classes:<br> `BoardStringUtils`
#### BoardStringUtils
String Enums for UI components, to be altered if language requirements change.<br>
<details><summary>List of BoardStringUtils enums</summary>
<p>


    QUIT = "Quit"
    REGISTER_PLAYER_NAMES = "Players Names"
    PLAYER_1 = "Player 1"
    PLAYER_2 = "Player 2"
    LOCK = "Lock"
    START_GAME = "Start Game"
    KALAHA = "kalaha"
    PIT = "pit"
    WINNER = "WINNER"
    TIE = "IT'S A TIE!"
    RESET = "Reset"
    PLEASE_CLICK_RESET = "Please click 'reset' play again"
    RESET_BUTTON_CLICKED = "Kalaha board reset!"
</p>
</details>

    
## kalaha-web <a name="web"></a>
The `Kalaha-web` module generates the kalaha web-application that exposes the UI on http://localhost:8080/kalaha<br>
The module consists of the following classes:<br> 
`KalahaWebApplication`, `KalahaWebApplicationRestResource`
#### KalahaWebApplication
Creates a the kalaha Web application at http://localhost:8080/kalaha
<details><summary>List of KalahaWebApplicationRestResource fuctions</summary>
<p>

* `onShutDown()`
    ```
    /**
     * Adds an "closing" log event, pre-destroy of the web application
     */
    ```
</p>
</details>

#### KalahaWebApplicationRestResource
Rest API for Web Application related tasks.
<details><summary>List of KalahaWebApplicationRestResource fuctions</summary>
<p>

* `quit()`
    ```
    /**
     * Closes the Application and enables the application to shut down gracefully
     *
     * http://localhost:8080/quit
     */
    ```
</p>
</details>

### Author: Ignatius de Villiers