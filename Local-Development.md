**This side is under construction and incomplete. If something doesn't work, chances are good the mistake isn't yours. If you encounter any problems, please open an issue and we'll have a look at it.**

Follow these steps to prepare your local environment for the development of Getaviz. Currently, they do not work for Windows Home. 

# Generator Development
1. Install [maven](https://maven.apache.org/)
2. Go to the directory `generator2/org.getaviz.generator/` and run `mvn install` to build the generator.
3. Run `docker-compose down` in the root directory to stop all Getaviz containers.
4. Open the file `docker-compose.yml` in the root directory and uncomment all lines marked with `uncomment only for generator development`. This will mount the local files into the respective container. This means that not all containers have to be rebuilt after local changes have been made.
5. Run `docker-compose up` to start the containers again

After you make changes to the generator you have to run `mvn package` (or use the preconfigured `Build Generator` Eclipse configuration). Then your changes will be applied when starting the generator through http://localhost:8083/

# UI Development
1. Run `docker-compose down` in the root directory to stop all Getaviz containers.
2. Open the file `docker-compose.yml` in the root directory and uncomment all lines marked with `uncomment only for ui development`. This will mount the local files into the respective container. This means that not all containers have to be rebuilt after local changes have been made.
4. Install [Node.js](https://nodejs.org/en/)
5. Run `npm install` in the ui directory
6. Run `docker-compose up` from the root directory to start the containers again

You can now make changes to the user interface that will be applied immediately when accessing http://localhost:8082/ui/index.php

# General Hints
* When you just need the generator and the ui you can safely comment out the `db` service and the `eval` service from `docker-compose.yml`. This will reduce the starting time of the containers.