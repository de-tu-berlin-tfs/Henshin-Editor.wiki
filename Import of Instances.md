# Import of Instances

In HenshinTGG it is possible to import instance graphs typed over the source, the target model or the whole triple type graph (source <- correspondence -> target). 

<table>
<tr>
<td>
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Import_Instance_Button.png" alt="Import Instance Button">
</td>
<td>
Import Instance Button
</td>
<td>
To import instances from an external file, select this option from the context menu of the folder <i>Graphs</i>. (For a detailed description see below.)
</td>
</tr>
</table>

## Effect

In the context menu of the folder <i>Graphs</i> in the tree view, the button "Import an Instance Model" is available. <br />

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Import_Instance_TreeView.png" alt="Context Menu of the Graph Folder in Tree View">

After clicking the button, the following dialog will open in which you have to browse to the instance XMI file. You can select to browse in the current workspace or in the whole file system. <br />

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Import_Instance_Dialog.png" alt="Import Instance Dialog">

After selecting a valid XMI file, it will be imported a a graph. The XMI file is valid if it can be typed over the source, target or the whole triple type graph. In the following we illustrate two examples.

### Example Person2Person: Import Instance on the Source Component

For our running example <i>Person2Person</i> we would like to import the following instance XMI file which is typed over the source model:

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Example_Import_Instance_LeftXMI.png" alt="Example Instance File Left2.xmi">

Details about this XMI file <i>Left2.xmi</i>:
* The first line contains default xml-definitions.
* Lines 2-7 defines the root node <code>World</code> and some specific definitions.
* Lines 8-9 and 10-11 define two <code>Person</code> nodes as children from <code>World</code>. 
* The <code>Person</code> in lines 8-9 is called "Bob" and is 0 years old.
* The <code>Person</code> in lines 10-11 is called "Alice" and is 25 years old.
* Line 12 contains the close tag of node <code>World</code>.

After importing this file, the following triple graph is created which corresponds to the XMI file:

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Example_Import_Instance_Left.png" alt="Example Graph Left2.xmi">

Note: Due to the attribute condition <code>a!=0</code> for attribute <code>age=a</code> in rule <i>Age2Nothing</i>, person Bob has no age attribute in the graph.

### Example Person2Person: Import Instance on the Target Component

For our running example <i>Person2Person</i> we would like to import the following instance XMI file which is typed over the target model:

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Example_Import_Instance_RightXMI.png" alt="Example Instance File Right2.xmi">

Details about this XMI file <i>Right2.xmi</i>:
* The first line contains default xml-definitions.
* Lines 2-7 defines the root node <code>World</code> and some specific definitions.
* Line 8 defines a <code>Person</code> called "Bob" as child from <code>World</code>. 
* Line 9 defines a <code>Person</code> called "Alice" as child from <code>World</code>. 
* Line 10 contains the close tag of node <code>World</code>.

After importing this file, the following triple graph is created which corresponds to the XMI file:

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Example_Import_Instance_Right.png" alt="Example Graph Right2.xmi">


