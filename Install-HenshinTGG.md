# Install HenshinTGG

## Install Eclipse

* Install Eclipse Modeling Tools (current version: [Eclipse Modeling Tools Luna](http://www.eclipse.org/downloads/packages/eclipse-modeling-tools/lunar))

* Install GIT-plugin in Eclipse (if not already available in your Eclipse version; Eclipse Luna contains EGit):
  * Goto Help -> Install New Software -> In the following dialog add this URL in the "Work with" field: http://download.eclipse.org/egit/updates -> Install EGit

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Install_EGIT.PNG" alt="Install New Software Dialog">

* Install Zest (similar to the installation of git, Eclipse update site: http://download.eclipse.org/tools/gef/updates/releases/) 

* _Optional:_ Install Xtext, in case you want to execute examples (similar to the installation of git, Eclipse update site: http://download.eclipse.org/modeling/tmf/xtext/updates/composite/releases/) 


## Install HenshinTGG

* Clone the following github repository into your workspace (using the master branch): https://github.com/de-tu-berlin-tfs/Henshin-Editor/
* Check out all projects
* Import these projects into your workspace
* Build all projects

### Troubleshoot

In case errors occur during build:
* API Baseline not set: Set API Baseline: Window-> Preferences-> Plug-in Development-> API Baseline -> Add Baseline... -> In the following dialog:
  * Add a name
  * Press Reset Button
  * Press Finish Button
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Install_Baseline.PNG" alt="Dialogs for Setting API Baseline">

* Problems during build can often be solved in cleaning all projects and rebuilding them: Project -> Clean... -> Select option "Clean all projects" -> OK, A rebuild will be started automatically after clean operation is finished
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Install_Clean.PNG" alt="Dialog for Cleaning Projects">

* Problem: _Access Restriction_
  * _Cause_: The default Java version of the corresponding project is set to a version which is not installed on the machine.
  * _Solution_: Reset the default Java version used in this project.
  * _How to do this?_: 

<table border="1">
  <tr>
    <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/JRESystemLibrary1.png" alt="JRE System Library Screenshot 1"></td>
  </tr><tr>
    <td>Go to the corresponding project -> right click on the entry "JRE System Library" -> Select "Build Path" -> "Select "Configure Build Path"</td>
  </tr>
  <tr>
    <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/JRESystemLibrary2.png" alt="JRE System Library Screenshot 2"></td>
  </tr><tr>
    <td>In the following dialog select the "JRE System Library" entry and click on the button "Edit..."</td>
  </tr>
  <tr>
    <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/JRESystemLibrary3.png" alt="JRE System Library Screenshot 3"></td>
  </tr><tr>
    <td>In the next dialog select an "Alternate JRE" (you can also choose one in clicking the button "Installed JREs..."</td>
  </tr>
</table>

## Use HenshinTGG:
* After build: Go to Run -> Run as Eclipse Application
* A new HenshinTGG instance will open
* Import project "de.tub.tfs.henshin.tgg.examples" into your workspace (see next image)
* Open a henshin-file with right-click -> Open With -> TGG Editor (see image after next image)

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Install_Run_Example.PNG" alt="Project Explorer with Examples in de.tub.tfs.henshin.tgg.examples">

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Install_Run_Example2.png" alt="Open With TGG Editor">
