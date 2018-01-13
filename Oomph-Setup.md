These steps will download the repository and install Eclipse including required plugins. We recommend to use this setup and the adapted Eclipse installation.

## Dependencies ##

* Download and install [JDK 1.8](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* Download [Eclipse Installer (Oomph)](https://wiki.eclipse.org/Eclipse_Installer)
* Download [Generator Setup](https://raw.githubusercontent.com/getaviz/Getaviz/master/getaviz.setup)

## Setup ##
* Fork the repository
* Execute the *Eclipse Installer*
* Switch to *Advanced Mode...*

![advanced_mode.png](img/oomph_advanced_mode.png)

* You don't need to keep the installer in a permanent location, hence, click *No* in the appearing dialog
* Choose *Eclipse Platform*, *Latest Release (Oxygen)*, *64 Bit*, and a *JDK 1.8 VM* → Next
* Add a new User Project and drag the downloaded *getaviz.setup* into it, choose the Eclipse Project catalogue → Next 
* Double click on *Getaviz* Folder → Next
* Click *Show all variables* and check them → Next
* Check all tasks → Finish
* After the Eclipse IDE has opened, close the dialog of the Eclipse Installer → Finish
* Change the repository URL to your forked repository
* Close the welcome page in the Eclipse IDE → Workbench
* Wait until all Maven tasks are finished (approx. 10 min) 
* Change the perspective via Window → Perspective → Open perspective → Java

Getaviz is now ready to use. Have fun! 