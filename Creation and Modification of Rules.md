# Creation and Modification of Rules
In the following, we describe editing operations on rule folders and on rules. Options in the context menu of a rule folder or a rule, respectively, that we do not address in this part, are no editing operations.
<br /> 

## Context Menu of a Rule Folder 

In the tree view of HenshinTGG are five kinds of rule folders:
* RuleFolder containing triple rules
* FTRuleFolder containing forward translation rules (FT) 
* BTRuleFolder containing backward translation rules (BT) 
* CCRuleFolder containing consistency checking rules (CC) 
* ITRuleFolder containing integration rules (IT) 

Now, we describe the creation of triple rules. Note: In general, FT, BT, CC and IT rules will be generated. They can be modified similar to triple rules, but the modification is restricted.

In the context menu of the "RuleFolder" there are the following options for the creation of rules and the creation and modification of rule folders.

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/RuleFolder_in_TreeView.png" alt="Context Menu of the RuleFolder in Tree View">

<p>
<table>
       <tr>
           <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/RuleFolder_Create.png" alt="Context Menu Button for the Creation of a Triple Rule"></td>
           <td>Context Menu Button for the Creation of a Triple Rule</td>   
           <td>If you have chosen this context menu entry, a new triple rule will be created. You can find a detailed description below.           
           </td>    
       </tr>

       <tr>
           <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/RuleFolder_Rename.png" alt="Context Menu Button for Renaming a Triple Rule"></td>
           <td>Context Menu Button for Renaming the Rule Folder</td>   
           <td>After selecting this option, you can enter a new name of the rule folder. The name can consist of an arbitrary string (including special characters). You can also edit the rule folder name, if you click on it and press F2. (<b>Note:</b> In general, you do not want to change the name of the given rule folders!)
           </td>    
       </tr>

       <tr>
           <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/RuleFolder_Copy.png" alt="Context Menu Button for Copying a Rule Folder"></td>
           <td>Context Menu Button for Copying a Rule Folder</td>   
           <td>To copy the complete rule folder, select the context menu entry "Copy" after clicking on the rule folder. 
           </td>    
       </tr>

       <tr>
           <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/RuleFolder_Paste.png" alt="Context Menu Button for Pasting a Rule Folder"></td>
           <td>Context Menu Button for Pasting a Rule Folder</td>   
           <td>After performing the "Copy" operation (see option above), you can paste the rule folder in selecting the "Paste" entry in the context menu of the corresponding folder. Attention, the new rule folder will be created with the same name.
           </td>    
       </tr>
</table>
</p>
<br />

## Context Menu of a Rule

In the context menu of each rule there are the following options for the creation and modification of rules.

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Rule_in_TreeView.png" alt="Context Menu of a Rule in Tree View">

<p>
<table>
       <tr>
           <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/RuleFolder_Copy.png" alt="Context Menu Button for Copying a Rule"></td>
           <td>Context Menu Button for Copying a Rule</td>   
           <td>To copy a rule, select the context menu entry "Copy" after clicking on the corresponding rule. 
           </td>    
       </tr>

       <tr>
           <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Rule_Cut.png" alt="Context Menu Button for Cutting a Rule"></td>
           <td>Context Menu Button for Cutting a Rule</td>   
           <td>To cut a rule, select the context menu entry "Cut" after clicking on the corresponding rule. 
           </td>    
       </tr>

       <tr>
           <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/RuleFolder_Paste.png" alt="Context Menu Button for Pasting a Rule"></td>
           <td>Context Menu Button for Pasting a Rule</td>   
           <td>After performing the "Copy" or "Cut" operation (see options above), you can paste the rule in selecting the "Paste" entry in the context menu of the corresponding folder. Attention after copying rules: The new rule will be created with the same name.
           </td>    
       </tr>


       <tr>
           <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/RuleFolder_Rename.png" alt="Context Menu Button for Renaming a Rule"></td>
           <td>Context Menu Button for Renaming a Rule</td>   
           <td>After selecting this option, you can enter a new name of the rule. The name can consist of an arbitrary string (including special characters). You can also edit the rule name, if you click on it and press F2.
           </td>    
       </tr>

       <tr>
           <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Rule_Delete.png" alt="Context Menu Button for Deleting a Rule"></td>
           <td>Context Menu Button for Deleting a Rule</td>   
           <td>In order to delete a rule, select the corresponding rule and press "Delete".
           </td>    
       </tr>

       <tr>
           <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Rule_CreateNAC.png" alt="Context Menu Button for Creating a NAC"></td>
           <td>Context Menu Button for Creating a NAC</td>   
           <td>If you want to create a negative application condition (NAC) for that rule, select this option. Afterwards, a NAC with the default name "NAC1" will be created. You can change the name. Each rule is able to contain 0 to * NACs. All NACs of a rule are combined with the OR operator.
           </td>    
       </tr>

       <tr>
           <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Rule_Validate.png" alt="Context Menu Button for Validating a Rule"></td>
           <td>Context Menu Button for Validating a Rule</td>   
           <td>Each rule can be validated following EMF guidelines in choosing this option. This means, that a rule is valid if all nodes created by this rule have one containment edge to another node. (I.e., Rule that create root nodes will be invalid.)<br />
               The rule validation check is just for your information. It has no influence on any rule application or FT/BT/IT/CC rule generation.
           </td>    
       </tr>

       <tr>
           <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Rule_Parameter.png" alt="Context Menu Button for Creating a Parameter"></td>
           <td>Context Menu Button for Creating a Parameter</td>   
           <td>If parameters should be used within the rule, then select this rule and choose this option. Afterwards, the parameter name can be entered.
           </td>    
       </tr>

       <tr>
           <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Rule_AttrCond.png" alt="Context Menu Button for Creating an Attribute Condition"></td>
           <td>Context Menu Button for Creating an Attribute Condition</td>   
           <td>Rule can be equipped with attribute conditions. For that, click on the rule and select this option from the context menu. In HenshinTGG attribute conditions follow the syntax of JavaScript. An example is presented below.
           </td>    
       </tr>

</table>
</p>
<br />

### Example for Adding an Attribute Condition

The following images illustrate an example for adding an attribute condition. The first image shows the rule in the tree view. The second image in the visual editor. Rule <code>Age2Nothing</code> has one attribute <code>a</code> which is used as parameter for attribute <code>age</code>. The attribute condition <code>a!=0</code> means that the rule will be applied to nodes where the age is set to a value that is not 0.
<br />
<table>
<tr><td>
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Rule_Example.PNG" alt="Example Rule part 1">
</td></tr>
<tr><td>
Example Rule Age2Nothing, tree view
</td></tr>
<tr><td>
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Rule_example2.PNG" alt="Example Rule part 2">
</td></tr>
<tr><td>
Example Rule Age2Nothing, visualisation
</td></tr>
</table>

## Workflow for Creating a Rule

Follow the following steps for creating a rule:

* <b>Create</b> a rule using the context menu of the rule folder (see above).

* <b>Edit</b> the rule according to the description in [Creation and Modification of Graphs](https://github.com/de-tu-berlin-tfs/Henshin-Editor/wiki/Creation-and-Modification-of-Graphs)

* For nodes, attributes or edges, respectively, which should be created, add the <code><++></code> <b>marker</b> ([see subsection below](https://github.com/de-tu-berlin-tfs/Henshin-Editor/wiki/Creation-and-Modification-of-Rules#special-operations-for-editing-triple-rules)).

* If you need <b>negative application conditions (NACs)</b>, add the number of desired NACs and edit each NAC according to the description in [Creation and Modification of Graphs](https://github.com/de-tu-berlin-tfs/Henshin-Editor/wiki/Creation-and-Modification-of-Graphs). Afterwards, add mappings from the rule to the NAC ([see subsection below](https://github.com/de-tu-berlin-tfs/Henshin-Editor/wiki/Creation-and-Modification-of-Rules#special-operations-for-editing-triple-rules)).

* If desired, add a <b>parameter</b>. In the rule, you can use the parameter in assigning its name to an attribute value. An example is illustrated in the following image, where the parameter <code>in_name</code> is used in triple rule <i>Name2Name</i>.<br />
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Example_Parameter.png" alt="Example Parameter in_name in Rule Name2Name">

* If you need an <b>attribute condition</b>, add one using JavaScript syntax. For an example see the following screenshot. An attribute condition can be entered in the following ways:
  * Enter the attribute condition directly after creating the condition, or click on the attribute condition and press F2.
  * Enter the attribute condition in the <i>Properties</i> view of the attribute condition element. To open this view, click on the condition and go to tab "Properties". (In case this view is not open, go to Eclipse -> Window -> Show View -> Properties). In the Properties view, the following information can be entered:
    * <code>name</code> - name of the condition (String, optional)
    * <code>description</code> - detailed description of a condition (String, optional)
    * <code>conditionText</code> - attribute condition using JavaScript notation (mandatory)

  <br />
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Example_AttributeCondition.png" alt="Example Attribute Condition a!=0 in Rule Age2Nothing">

### Special operations for editing triple rules

In the palette, there are two entries for editing triple rules: one option for adding <code><++></code>-markers and one for adding mappings.

<p>
<table>
       <tr>
           <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Marking_Button.png" alt="Palette Entry for Marking Rule Elements with <code>++</code>"></td>
           <td>Palette Entry for Marking Rule Elements with <code>++</code></td>   
           <td>In order to mark nodes, attributes or edges, respectively, which should be added by this rule, use the <code>++</code> option from the <i>Palette</i>.
           </td>
       </tr>

       <tr>
           <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Mapping_Button.png" alt="Palette Entry for Mapping between NAC and Rule"></td>
           <td>Palette Entry for Mapping between NAC and Rule</td>   
           <td>If a triple rule has (one or more) NACs, mappings are often necessary between nodes of the rule and nodes in the NAC(s) of the triple rule. For that select the mapping option from the <i>Palette</i>. Then, the mapping can be added according to the example shown in the following images.
            </td>    
       </tr>
</table>
</p>

### Example for Mapping

In the example, we added a NAC to triple rule <i>Name2Name</i> preventing the creation of two persons having the same name.

<table>
<tr>
<td>
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Example_Mapping1.png" alt="Example Mapping Part 1">
</td>
<td>
Start with the mapping in a node in the triple rule.
</td>
</tr>
<tr>
<td>
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Example_Mapping2.png" alt="Example Mapping Part 2">
</td>
<td>
Finalize the mapping in clicking on the corresponding node in the NAC.
</td>
</tr>
<tr>
<td>
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Example_Mapping3.png" alt="Example Mapping Part 3">
</td>
<td>
After finishing the mapping, numbers are added indicating which nodes are mapped with each other.
</td>
</tr>
</table>

