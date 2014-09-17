# Import of Meta Models

Each triple graph grammar (TGG) consists of three meta models: The source model, the target model and the correspondence model which links source and target model, i.e., defines the correspondences between nodes in the source and nodes in the target model.

<br />

After creating a new HenshinTGG project, each meta model needs to be imported manually. They need to be created using [Eclipse Ecore](http://www.eclipse.org/modeling/emf/?project=emf). The following figure shows the source ("Left.ext.ecore") and target ("Right.ext.ecore") meta model of our running example "Person2Person".

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Import_MetaModels_Models.PNG" alt="Source and Target Meta Model">

To import a meta model, right click on the folder "Imports". The following context menu will open:

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Import_MetaModels.png" alt="Context Menu of Imports Folder in Tree View">

Select one of the following options:
<table>
<tr>
<td><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Import_Source.png" alt="Import Source"></td>
<td>Import Source Meta Model</td>
</tr>

<tr>
<td><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Import_Target.png" alt="Import Target"></td>
<td>Import Target Meta Model</td>
</tr>

<tr>
<td><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Import_Corr.png" alt="Import Correspondence"></td>
<td>Import Correspondence Meta Model</td>
</tr>
</table>

For each option, the following dialog will open in which you can select the desired meta model.

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Import_MMDialog.png" alt="Dialog for selecting a meta model">

The dialog lists all available meta models. In the field "Select a registered package URI" you can enter the meta model name to limit the amount of available meta models. If you use the "*" character, you can enter only parts of the name, e.g., enter "*left" to limit to all models containing the string "left" in the name. In addition, the source for meta models can be selected from the following options:
* Development Time Version
* Runtime Version
* Workspace (a separate dialog will open in which you can browse to the desired ecore-file)

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Import_MMDialog2.png" alt="Dialog for selecting a meta model">

After importing all meta models, they will be displayed in the folder "Imports", similar to the following image. Now, rules, graphs, etc. can be created and edited.

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Import_MetaModelsFinished.png" alt="All meta models are imported">