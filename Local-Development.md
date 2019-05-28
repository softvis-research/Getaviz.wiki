**This side is under construction and incomplete. If something doesn't work, chances are good the mistake isn't yours. If you encounter any problems, please open an issue and we'll have a look at it.**

Follow these steps to prepare your local environment for the development of Getaviz. Currently, they do not work for Windows Home. 

# Generator Development
1. Install [maven](https://maven.apache.org/)
2. Go to the directory `generator2/org.getaviz.generator/` and run `mvn install` to build the generator.
3. Run `docker-compose down` in the root directory to stop all Getaviz containers.
3. Open the file `docker-compose.yml` in the root directory and uncomment all lines marked with `uncomment only for generator development purposes`. This will mount the local files into the respective container. This means that not all containers have to be rebuilt after local changes have been made.
4. Run `docker-compose up` to start the containers again

After you make changes to the generator you have to run `mvn package` (or use the preconfigured `Build Generator` Eclipse configuration). Then your changes will be applied when starting the generator through http://localhost:8083/

# UI Development
3. Run `docker-compose down` in the root directory to stop all Getaviz containers.
3. Open the file `docker-compose.yml` in the root directory and uncomment all lines marked with `uncomment only for ui development purposes`. This will mount the local files into the respective container. This means that not all containers have to be rebuilt after local changes have been made.
4. Run `docker-compose up` to start the containers again

You can now make changes to the user interface that will be applied immediately when accessing http://localhost:8082/ui/index.php

# General Hints
* When you just need the generator and the ui you can safely uncomment the `db` service and the `eval` service from `docker-compose.yml`. This will reduce the starting time of the containers.