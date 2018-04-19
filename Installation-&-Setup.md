# Installation
In order to use GETAVIZ make sure you have installed the the required software for each component.
## Generator
* [JDK 1.8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* [Eclipse Installer (Oomph)](https://wiki.eclipse.org/Eclipse_Installer)
* [Instant Player](http://www.instantreality.org/downloads/) (Required to view the `.x3d` files) 
* [git](https://git-scm.com/downloads)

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

# Setup
Follow these steps to setup the generator.
* Fork [GETAVIZ](https://github.com/getaviz/Getaviz.git)
* Download [Getaviz Setup](https://raw.githubusercontent.com/getaviz/Getaviz/master/getaviz.setup)
* Change `remoteURI` in generator.setup file to your repository
* Execute the downloaded Eclipse Installer (Oomph)
* Switch to _Advanced Mode..._
![Advanced Mode](https://github.com/getaviz/Getaviz/wiki/img/oomph_advanced_mode.png)
* You don't need to keep the installer in a permanent location, hence, click No in the appearing dialog
* Choose Eclipse Platform, Latest Release (Oxygen), 64 Bit, and a JDK 1.8 VM ? Next   
In the overview you will only find "Eclipse Platform", the "Latest Release (Oxygen)" info can only be seen after clicking aforementioned project!
* Add a new User Project (by clicking the green plus icon) and drag the downloaded getaviz.setup into it. If drag and drop doesn´t work, check "Ressource URI" and "Browse File System" to navigate to your downloaded getaviz.setup file.   
Either way, choose the Eclipse Project catalogue ? Next
* Double click on Getaviz Folder ? Next
* Click Show all variables and check them ? Next
* Check all tasks ? Finish
* After the Eclipse IDE has opened, close the dialog of the Eclipse Installer ? Finish
* Change the repository URL to your forked repository
* Close the welcome page in the Eclipse IDE ? Workbench
* Wait until all Maven tasks are finished (approx. 10 min)
* Change the perspective via Window ? Perspective ? Open perspective ? Java