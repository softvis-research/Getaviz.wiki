This scenario describes how to visualize a Java application with Getaviz. Make sure you have successfully finished the [Installation](../Installation) guide.

## Generating a visualization

1. Go to the root directory of the repostiory and open the settings.properties file. Add a link to a jar or war file to to line starting with `input.files = `, e.g., `input.files = http://central.maven.org/maven2/junit/junit/4.12/junit-4.12.jar`

2. Go to http://localhost:8083 to start the generation process

3. Done. Once the generation is finished you will be redirected automatically to the user interface to work with the visualization.

<!--
## Preparing the user interface

This step has to be done manually but will be automated in the near future.

1. Copy the generated files from the `generator2/output` directory to `ui/data/City bank aframe/model`
2. Open http://localhost:8082/ui/aframe.html
3. Done-->
