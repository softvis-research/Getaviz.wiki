## Prerequisites

Please install [docker](https://www.docker.com/get-started) including [docker-compose](https://docs.docker.com/compose/install/) and [JDK 1.8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). 

## Setup

The default setup includes a neo4j database runing on port 7687. If you would like to use your own neo4j database, run the alternative setup.

### Default Setup

Navigate to the root directory of this repository and run `docker-compose up`. Once the process is finished, the   different components of Getaviz can be called at the following addresses:
* UI: http://localhost:8082/ui/index.php
* Generator2: http://localhost:8083 
* Evaluation Server: http://localhost:8081
* Database GUI: http://localhost:7474

### Alternative Setup

This setup assumes you have already running a neo4j database on port 7687, e.g., by running `jqassistant server` on your host. Navigate to the root directory of the Getaviz repository and edit the `docker-compose` file. Uncomment the ten lines of the neo4j service. Then, run `docker-compose up`. Once the process is finished, the   different components of Getaviz can be called at the following addresses:
* UI: http://localhost:8082/ui/index.php
* Generator2: http://localhost:8083 
* Evaluation Server: http://localhost:8081

## Next Step

Please proceed with the instructions under [Usage](https://github.com/softvis-research/Getaviz/wiki/Usage) to visualize your first software system.

## 
<!--
## Extractor (Ruby)
* [Ruby](https://rubyinstaller.org/downloads/) 
* Start Ruby command prompt and install these gems
* `gem install yard`
* `gem install yard-activerecord`
* `gem install git`
* `gem install rdoc` (If there are conflicts with existing files, just enter `YES` to overwrite them)
* `gem install metric_fu-Saikuro`
* `gem install activesupport`

## Evaluation Server
* [Docker](https://www.docker.com/get-docker)
-->