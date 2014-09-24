# Generation of Operational Rules

In HenshinTGG the following kinds of operational rules exist:
* Forward Translation Rules (FT)
* Backward Translation Rules (BT)
* Consistency Checking Rules (CC)
* Integration Rules (IT)

They can be generated using the context menu of each triple rule or of the triple rule folder.

<table>
<tr>
<td>
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Generate_Operational_RuleFolder_in_TreeView.png" alt="Context Menu of the RuleFolder in Tree View">
</td>
<td>Context menu with options for generation of operational rules of a triple rule</td>
</tr>

<tr>
<td>
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Generate_Operational_Single_Rule_in_TreeView.png" alt="Context Menu of a Rule in Tree View">
</td>
<td>Context menu with options for generation of operational rules of the triple rule folder <i>RuleFolder</i></td>
</tr>
</table>

## Execution

In the following, we list all options that are available for the generation operational rules.

<table>
  <tr>
    <td>
      <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Button_Generate_FT_Rules.png" alt="Generate All FT Rules Button">
    </td>
    <td> Generate All FT Rules Button</td>
    <td>
      In order to generate all FT Rules out of all rules in the <i>RuleFolder</i>, select this context menu option of the <i>RuleFolder</i>.
    </td>
  </tr>

  <tr>
    <td>
      <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Button_Generate_FT_Rule.png" alt="Generate one FT Rule Button">
    </td>
    <td> Generate one FT Rule Button</td>
    <td>
      In order to generate one FT Rule out of the selected rule, choose this context menu option of the corresponding rule.
    </td>
  </tr>

  <tr>
    <td>
      <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Button_Generate_BT_Rules.png" alt="Generate All BT Rules Button">
    </td>
    <td> Generate All BT Rules Button</td>
    <td>
      In order to generate all BT Rules out of all rules in the <i>RuleFolder</i>, select this context menu option of the <i>RuleFolder</i>.
    </td>
  </tr>

  <tr>
    <td>
      <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Button_Generate_BT_Rule.png" alt="Generate one BT Rule Button">
    </td>
    <td> Generate one BT Rule Button</td>
    <td>
      In order to generate one BT Rule out of the selected rule, choose this context menu option of the corresponding rule.
    </td>
  </tr>

  <tr>
    <td>
      <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Button_Generate_CC_Rules.png" alt="Generate All CC Rules Button">
    </td>
    <td> Generate All CC Rules Button</td>
    <td>
      In order to generate all CC Rules out of all rules in the <i>RuleFolder</i>, select this context menu option of the <i>RuleFolder</i>.
    </td>
  </tr>

  <tr>
    <td>
      <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Button_Generate_CC_Rule.png" alt="Generate one CC Rule Button">
    </td>
    <td> Generate one CC Rule Button</td>
    <td>
      In order to generate one CC Rule out of the selected rule, choose this context menu option of the corresponding rule.
    </td>
  </tr>

  <tr>
    <td>
      <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Button_Generate_IT_Rules.png" alt="Generate All IT Rules Button">
    </td>
    <td> Generate All IT Rules Button</td>
    <td>
      In order to generate all IT Rules out of all rules in the <i>RuleFolder</i>, select this context menu option of the <i>RuleFolder</i>.
    </td>
  </tr>

  <tr>
    <td>
      <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Button_Generate_IT_Rule.png" alt="Generate one IT Rule Button">
    </td>
    <td> Generate one IT Rule Button</td>
    <td>
      In order to generate one IT Rule out of the selected rule, choose this context menu option of the corresponding rule.
    </td>
  </tr>
</table>

## Effect

The screenshot show the <i>Person2Person</i> example project without any generated operational rules, i.e., the rule folders <i>FTRuleFolder</i>, <i>BTRuleFolder</i>, <i>CCRuleFolder</i> and <i>ITRuleFolder</i> are empty.

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Example_Generate_Operational_Rules_Before.PNG" alt="Example: Generate Operational Rules, State Before Any Generation Was Executed">

The next screenshot illustrates the state after generating all kinds of operational rules.

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Example_Generate_Operational_Rules_After.PNG" alt="Example: Generate Operational Rules, State After Generation Was Executed">

For each triple rule, an operational rule was created. The name of each operational rule consist of a prefix, e.g., "FT" for the forward translation rule, an underscore "_", and the name of the corresponding triple rule.

## Closer Demonstration

In this section, details are given about the generation of each kind of operational rule by means of the example triple rule <code>Person2Person</code>:

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Example_Person2Person.PNG" alt="Example Triple Rule Person2Person">

This triple rule requires nodes <code>World</code> in the source domain, <code>World</code> in the target domain and a correspondence node <code>CORR</code> that links between them. It adds a node <code>Person</code> and a containment edge to <code>World</code> in the source domain, a <code>Person</code> node with a containment edge to <code>World</code> in the target domain, the node <code>CORR</code> in the correspondence domain and the edges that create the link between them.

### Applying Operational Rules

In the graph, that shall be translated (or checked for consistency, respectively), all available elements (nodes, edges and attributes) are equipped with markers <code>&lt;tr&gt;</code>. All markers are  initially set to <code>false</code>. During translation (or consistency check, respectively), each rule that can be applied sets the markers of the elements in the graph to <code>true</code> that were mapped by the rule.

### Generation of an FT Rule

The forward translation rule <code>FT_Person2Person</code> differs from <code>Person2Person</code> in the source domain. There, the node <code>World</code> got a marker <code>[tr]</code> that means, this node is already translated. Node <code>Person</code> and edge <code>persons</code> got the translation attribute <code>&lt;tr&gt;</code>. The correspondence and target domains stay unchanged.

This means that the nodes marked with <code>&lt;tr&gt;</code> in the source domain shall be translated forward in adding the nodes marked with <code>&lt;++&gt;</code> in the correspondence and target domains using this rule.

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Example_Person2Person_FT.PNG" alt="Example Triple Rule FT_Person2Person">

### Generation of an BT Rule

The backward translation rule <code>BT_Person2Person</code> differs from <code>Person2Person</code> in the target domain. There, the node <code>World</code> got a marker <code>[tr]</code> that means, this node is already translated. Node <code>Person</code> and edge <code>persons</code> got the translation attribute <code>&lt;tr&gt;</code>. The source and correspondence domains stay unchanged.

This means that the nodes marked with <code>&lt;tr&gt;</code> in the target domain shall be translated backward in adding the nodes marked with <code>&lt;++&gt;</code> in the source and correspondence domains using this rule. 

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Example_Person2Person_BT.PNG" alt="Example Triple Rule BT_Person2Person">

### Generation of an CC Rule

The consistency checking rule <code>CC_Person2Person</code> differs from <code>Person2Person</code> in all domains. There, the node previously marked with <code>&lt;++&gt;</code> got the translation attribute <code>&lt;tr&gt;</code>.

This means that during the consistency check, these elements are checked, if they can be translated, i.e., the marker will be set from <code>false</code> to <code>true</code> in the graph that is checked.

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Example_Person2Person_CC.PNG" alt="Example Triple Rule CC_Person2Person">

### Generation of an IT Rule

The integration rule <code>IT_Person2Person</code> differs from <code>Person2Person</code> in the source and target domains. There, the nodes <code>World</code> in source and target domain got markers <code>[tr]</code> that means, these nodes are already translated. Nodes <code>Person</code> and edges <code>persons</code> in source and target domain, got the translation attribute <code>&lt;tr&gt;</code>. The correspondence domain stays unchanged.

This means that the nodes marked with <code>&lt;tr&gt;</code> in the source and target domain shall be integrated in adding the nodes marked with <code>&lt;++&gt;</code> in the correspondence domain using this rule. 

<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Example_Person2Person_IT.PNG" alt="Example Triple Rule IT_Person2Person">

