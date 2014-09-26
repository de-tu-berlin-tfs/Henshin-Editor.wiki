# Running Example Person2Person

In this section we introduce our running example <i>Person2Person<i>.

## Meta Models

Each triple rule and triple graph is typed over a triple type graph that serves as a "triple meta model". In HenshinTGG, this triple type graph consists of three components, i.e., of three meta models:
* Source ("left") model
* Target ("right") model
* Correspondence model that defines the links between nodes of the source and nodes of the target model

The following image shows the source (on the left) and target (on the right) meta model of our running example.

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Import_MetaModels_Models.PNG" alt="Source and Target Meta Model">

The correspondence model links between nodes of the same name, i.e., 
* <code>World</code> is linked to <code>World</code>
* <code>Person</code> is linked to <code>Person</code>
* <code>AccessKey</code> is linked to <code>AccessKey</code>

**Note**, our meta models are nearly identical on the source and target domain with one difference: In the source domain, node <code>Person</code> has an attribute <code>age</code> that is missing in the target domain.

## Example Triple Graphs

The following screenshot shows a triple graph that is empty on the target and correspondence part.
In the source domain, it consists of a node <code>World</code> containing two <code>Person</code> nodes. The first person has two attributes: <code>name</code> and <code>age</code>, the second person only has a <code>name</code> attribute.

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Running_Example_Graph_Left.PNG" alt="Running Example Graph Left">

This image shows the same example in the target domain. In this domain, the attribute <code>age</code> is not available, so, both persons only have a <code>name</code> each.

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Running_Example_Graph_Right.PNG" alt="Running Example Graph Right">

The following screenshot shows a complete triple graph (containing both previous graphs). Here, the correspondence graph connects the source model and the target model using <code>CORR</code> nodes and edges <code>src</code>, <code>s2c</code>, <code>t2c</code> and <code>tgt</code>.

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Running_Example_Graph_Integrated.PNG" alt="Running Example Graph Integrated">

## Triple Rules

In HenshinTGG we created the following triple rules that are used as basis for our translation.

Triple rule <code>World2World</code> creates a node <code>World</code> in each domain and the correspondence link between both nodes.

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Running_Example_World2World.PNG" alt="Rule World2World">

Triple rule <code>Person2Person</code> needs <code>World</code> nodes linked with each other as context elements. Then, it creates <code>Person</code> nodes in each domain and the link between them.

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Running_Example_Person2Person.PNG" alt="Rule Person2Person">

The following triple rule <code>Name2Name</code> uses an exiting <code>Person</code> node that is linked to a <code>Person</code> in the other domain and simultaneously adds an attribute <code>name</code> to them in both domains.

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Running_Example_Name2Name.PNG" alt="Rule Name2Name">

The triple rule <code>Age2Nothing</code> adds an attribute <code>age</code> to a <code>Person</code> in the source domain. The target domain stays unchanged because this attribute is not available as defined by the target meta model ([see section Meta Models](https://github.com/de-tu-berlin-tfs/Henshin-Editor/wiki/Creation-and-Modification-of-Rules#special-operations-for-editing-triple-rules))).

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Running_Example_Age2Nothing.PNG" alt="Rule Age2Nothing">
