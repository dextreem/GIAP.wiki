This page tries to answer some of the "Where the heck do I find XYZ?" questions.

# API (Back End)

## Wehre can I find a runnable version?
[Here](https://github.com/dextreem/GIAP/blob/master/code/API/versions/API_2.0.tar).
How to run it can be found [here](https://github.com/dextreem/GIAP/wiki/Server-Setup).

## Where can I configure the API?
When running the software contained in the [tar ball](https://github.com/dextreem/GIAP/blob/master/code/API/versions/API_2.0.tar), you will find a java properties file in the *props* folder: settings.properties.

Here you can setup a lot of stuff. Here are the most important settings:

### api.group.distribution
Denotes the participants' distribution among the groups. The more often a individual group appears, the bigger is the participants probability to get assigned to this group.

Example: ``api.group.distribution=design,design,design,TD,none``

A participant has the probability 3/5 to get assigned to *design*, 1/5 to get assigned to *TD* and also 1/5 to get assigned to *none*, respectively.

### api.group.distribution.force
If activated (=yes), it forces the distribution as described in ``api.group.distribution``. This means, participants gets asigned to the group that has the lowest number of participants to fulfill the respective distribution.
If deactivated (!=yes), the probability is simply as explained in ``api.group.distribution`` without looking at the actual number of participants. Hence, this property can assure you , for example, equal group sizes.

### api.db.jdbc.driver
The JDBC driver to use for the DB connection. I only used com.mysql.jdbc.Dribver

### api.db.name
The DB's name to store and get data in/from. ``api.db.usr.name`` and ``api.db.usr.name`` must be configured properly.

### api.ws.*
Those properties are responsible for the *WebSocket* connection.
While starting the back end, the WebSocket server gets started listening to ``ws://[api.ws.host.name]:[api.ws.host.port][api.ws.root.path]``.
If ``api.ws.use.ssl`` is activated (= yes) ``ws://...`` changes to ``wss://...`` and ``api.ws.ssl.pathname`` ``api.ws.ssl.password`` must be provided. Please note that currently only let's encrypt certificates are usable.

### api.img.path
The path to the folder where the images are stores. Please note that the last ``/`` is mandatory!

## Where do I find participant created tags?
They are stored in the database.
There are some **veeeeeery** (!!) basical scripts extracting some information from the database located [here](https://github.com/dextreem/GIAP/tree/master/code/API). Anyway, I would advice you to have a look in the respective SQL files I used to extract our data: [click](https://github.com/dextreem/GIAP/tree/master/code/API/src/main/resources/SQL). The user IDs in those files can get ignored.

## Where do I find the DB structure?
The structure we used can be found [here](https://github.com/dextreem/GIAP/blob/master/code/API/src/main/resources/SQL/reinit_all_tables.sql).

## Okay, but I don't want to use MySQL. Where can I change this?
You have to implement the respective ``DataStoreConnector`` located [here](https://github.com/dextreem/GIAP/tree/master/code/API/src/main/java/com/dextreem/gms/db). Nevertheless, ``MySQLDataStore.java`` would be a good point to start.

# Front End

## I want to translate the front end to another language. Where to start?
All views are located [here](https://github.com/dextreem/GIAP/tree/master/code/frontend/views). The subfolder contain German texts as well.
Currently, there is **no** multi-language support.
The easiest (and by far the fastest) approach would be to simply replace the German texts in those files.
The mustache statements (e.g. ``{{#example}}``) must get retained.

If you want to have multi-language support, you have to introduce a language coding which gets respected everytime a .html gets loaded.
As an example:
``mst_end.html`` is currently located in German. You have to rename this file to ``mst_end_de.html`` and create ``mst_end_en.html``, for example.
The tricky part is to find **all** locations where ``mst_end.html`` gets rendered and adapt the filenames according to the user's selected language.

## Where do I find the game elements?
You can find them [here](https://github.com/dextreem/GIAP/tree/master/code/frontend/js/ge).
This folder contains all concepts we implemented and serve as a good reference point to implement further concepts.

## Where are those game handlers registered?
Everything gets joined together [here](https://github.com/dextreem/GIAP/blob/master/code/frontend/js/ge/game_element_helpers.js). If you want to create a further game concept, you have to "register" it here as well.
So: 1. Define view, 2. Define logic, 3. register the handlers here.

## Where do I register the view?
Currently, it is required to register the view [here] (https://github.com/dextreem/GIAP/blob/master/code/frontend/views/mst_tagging_environment.html). Here, every view has a dedicated mustache section. This approach is outdated and can get changed to simply use a single div for all elements, i.e., remove all ``#id_*`` divs and replace it by a single div (e.g., ``#game_elements``).

## Where can I find the questionnaires?
[Here](https://github.com/dextreem/GIAP/blob/master/code/frontend/js/questionnaires.js). They are in a JSON format to easily render it using Survey.js.

# Questionnaire Analyzer

## Where do I find the questionnaire patterns?
[Here](https://github.com/dextreem/GIAP/blob/master/code/questionnaire_analyzer/patterns.js).
Those need to get adapted when something in the questionnaires got changed, i.e., when questionnaire keys change.

## I have to change something. Where do I do this?
All the magic happens [here](https://github.com/dextreem/GIAP/blob/master/code/questionnaire_analyzer/main.js). Here, you can change, for example, the column separator (currently "|").
The questionnaire patterns are located [here](https://github.com/dextreem/GIAP/blob/master/code/questionnaire_analyzer/patterns.js).

# TagJudge

## I have to change anything. Where do I do this?
A good starting point is [here](https://github.com/dextreem/GIAP/tree/master/code/TagJudge/src/com/dextreem/tj).
But please be aware that - due to time limits - the TagJudge is not that well commented.
All the tag related magic happens in ``Tags.java``. The ``Main.java`` handles things as the help output (good point too look if anything does not work as expected, actually the only point ;-)) and merging rating files.
``gui`` contains the graphical user interface, created using the IntelliJ GUI creator (again, due to time limits...).
