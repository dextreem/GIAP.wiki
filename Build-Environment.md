On this page, you will learn how to get a solid development and build environment.

### Requirements
* IntelliJ
* WebSockets
* MySQL database (for testing)
* Cloned repository to `target folder`

### Procedure to import to IDE
Besides the code, the repository also contains settings for IntelliJ and WebStorm, such that you only need to start and open the projects.

## Database
This is only needed, when you want to try out your implementation, but it's highly recommended.
1. Start MySQL database
2. Make sure, the database-structure matches the one needed (compare the [hints](https://github.com/dextreem/DBU-MT-repo/wiki/Useful-hints))

## API
1. Run IntelliJ
2. Select `File/Open` and select `target folder/code/API` and open it
3. Wait some minutes until IntelliJ initialized the project (There may be an prompt to update your maven environment in the bottom right corner of the screen. If so, accept.)
4. Adjust the settings.properties such that the `image path` and the `database` settings matches (i.e., user name, password, location, port, ...).
5. Then you can simply run the Main method (should be configured in IntelliJ --> just press 'run').

## Frontend
1. Run WebStorm
2. Select `File/Open` and select `target folder/code/frontend` and open it
3. Wait some minutes until the project is initailized
4. Adjust the file `js/statics.js` such that it matches your settings (websocket port etc)
5. Run `index.html` (Right click --> run)