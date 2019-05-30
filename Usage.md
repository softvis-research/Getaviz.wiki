This scenario describes how to visualize a Java application with Getaviz. Make sure you have successfully finished the [Installation](../wiki/Installation) guide.

## Generating a visualization from the User Interface (Linux)

1. Go to the http://localhost:8082/ui/index.php. You see a small Recursive Disk visualization that is shipped together with Getaviz.

2. To visualize any other system, open the generation dialog via Visualizations → New visualization

3. In the field input.files enter a link to a jar or war file, e.g.`http://central.maven.org/maven2/com/android/tools/build/gradle/0.1/gradle-0.1.jar`, choose a visualization metaphor (City or Recursive Disk) and submit the form

4. Please wait, depending on your machine and the size of the system the generation process can take several minutes. Once the generation is finished you will be redirected automatically to the user interface to work with the visualization.

## Generating a visualization manually (all platforms)

1. Follow these steps described [here](../wiki/Local%20Development) to prepare your local environment for the development of Getaviz
2. The file `settings.properties` in the directory `generator2/org.getaviz.generator` configures the generation process. The configuration options are described [here](Settings). Add `http://central.maven.org/maven2/com/android/tools/build/gradle/0.1/gradle-0.1.jar` to the option `input.files`
3. Set `output.path` to `/var/lib/jetty/output/`
4. Go to http://localhost:8083 to start the generation process. The output directory is `generator2/output`

<!--
## Preparing the user interface

This step has to be done manually but will be automated in the near future.

1. Copy the generated files from the `generator2/output` directory to `ui/data/City bank aframe/model`
2. Open http://localhost:8082/ui/aframe.html
3. Done-->
