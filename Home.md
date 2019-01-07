# Kalaha Project Design

## Planning & Design
*Used 2 days to plan and design the project*

* **Choosing frameworks**
    * **Spring-boot**: <br><br>
    Spring-boot was used to reduce development, testing and integration time. Spring-boot provides most of the boilerplate code and tedious project configurations which allowed me to focus on the task at hand, instead of spending a lot of time configuring my project. Spring also provides a embedded HTTP server, tomcat. Another big advantage of Spring is that it easily integrates with Maven and Vaadin.
    <br><br>
    * **Maven**: <br><br>
    Maven was used as a project management tool, to simplify dependency management, testing my application and creating the necessary JAR files 
    <br><br>
    **Alternative**: Gradle
    <br><br>
    * **Vaadin**: <br><br>
    Vaadin was used as a web-application framework that allowed me to easily create beautiful UI components, written in java code, runs on the JVM and rendered in HTML. Vaadin also automates all communication between the browser and the server, which saves a lot of boilerplate code.
    <br><br>
    **Alternative**: Blade
    <br><br>
* **High level project design**
    * Design Project structure:
        * Board Objects
        * Service - Binds UI components with actual board objects
        * User Interface - Interface that allows a game to be played
        * Utils - Any utility classes
        * Web - Deploy UI to web endpoint <br><br> ![](https://github.com/iggydv/Kalaha/blob/master/screenshots/high-level-design.png)

    * Board Objects design
        * Define the various board components:
            * Board
            * Pit
            * Kalaha
            * Player
        * Define object relationships <br><br> ![](https://github.com/iggydv/Kalaha/blob/master/screenshots/object-relationship.png)
    
    * UI Object design <br>
    *To keep the UI classes clean and modular the UI was split into custom UI components. Each custom component was created using the builder design pattern: Creating complex objects consisting out of simple UI objects using a step-by-step approach:<br> **init**, **layout**, **setClickerListeners**, **createComponent*** <br><br> Custom Components:
        * Logo Panel
        * Board Panel
        * Player Registration Popup Window
        * Settings Panel <br><br> ![](https://github.com/iggydv/Kalaha/blob/master/screenshots/UI-layout.png)

## Implementation
*Set a hard deadline of 7 days to complete development on this project, after which only refinements were made*

**Implemtation steps:**
* Set up **Git** repositry <br>
Github was used as an online repository, providing safe storage and version control of the project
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
    * Implemented functions within 
    * All tests passed successfully
* Implemented `kalaha-ui` components
    * Using builder pattern the following custom components were created:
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

### Author: Ignatius de Villiers