#Creation and Modification of Graphs
<br /> 

## Selection of Elements
There are two options given in the sidebar for the selection of elements in the Graph:
<p>
<table>
       <tr>
           <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Select%20Button.png" alt="Select Button"></td>
           <td>Select Button</td>   
           <td>
               If you have chosen this Button, you are able to select any element in the Graph by
               clicking on it. You can select several elements by holding the Ctrl-Key and clicking on
               the favoured Elements. 
           </td>    
       </tr>
       <tr>
           <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Nodes%20Only%20Select%20Button.png" alt="Nodes Only Select Button"></td>
           <td>Nodes Only Select Button</td>   
           <td>
               If you have chosen this Button, you are able to select nodes only. You can select
               several elements by holding the Ctrl-Key and clicking on the favoured Elements.
           </td>    
       </tr>
</table>
</p>
<br />
## Creation of Nodes, Edges and Attributes
<p>
Nodes, edges and attributes can be integrated in the graph by selecting the desired element in the sidebar and inserting it in the favoured position. <b>The previously designed and imported metamodels determine whether elements are available and in which component they can be placed.</b>
</p>
### Creation of a Node
<p>
<table>
       <tr>
           <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Node%20Creation%20Button.png" alt="Node Creation Button"></td>
           <td>Node Creation Button</td>   
           <td>
               With this button selected, you are able to create nodes in the graph by clicking in
               one of the three components.
               Whether the creation at the chosen position is or is not possible will be shown by:
               <ul>
                   <li>a small white cross if it is not possible, or</li>
                   <li>by a small rectangle with a plus in the middle of it if it is possible.</li>
               </ul>  
           </td>    
       </tr>
</table>
</p>
<p>
After adding the node, the following window will pop up:
</p>
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Node%20Type%20Selection%20Window.png" alt="Node Type Selection Window">
<p>
In this window, you will specify the nodes' type. In the list shown at the beginning, all the existing types are listed up. You are able to search for the desired type with typing in the name in the row on top of the window. <b> All the types beginning with an "E" are pre-defined types from 
<a href="http://eclipse.org/modeling/emf/">EMF.</a></b>
</p>

### Creation of an Edge

<table>
       <tr>
           <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Edge%20Button.png" alt="Edge Button"></td>
           <td>Edge Creation Button</td>   
           <td>
               With this button selected, you are able to create edges between nodes.
               In order to connect the nodes click with this button selected on one node. Following, click
               on the node you would like to connect with the other. You can <b>only</b> connect nodes 
               with each other.<br>
               Whether the creation of the connection between the two nodes is or is not possible will be
               shown by: 
               <ul>
                   <li>a small white cross if it is not possible, or</li>
                   <li>by a small rectangle with a plus in the middle of it if it is possible.</li>
               </ul> 
           </td>    
       </tr>
</table>
<b>In which directions the connections can exist and whether they can exist is defined in the previously designed and imported metamodels.</b>
<br />
### Creation of an Attribute

<table>
       <tr>
           <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Attribute%20Creation%20Button.png" alt="Attribute Creation Button"></td>
           <td>Attribute Creation Button</td>   
         How many attributes can exist and whether they can exist  <td>
               In order to create attributes for nodes in the graph, you need to select the button that is
               described above. Afterwards, click on a node to insert an attribute.<br>
               Whether the creation of the attribute is or is not possible will be
               shown by: 
               <ul>
                   <li>a small white cross if it is not possible, or</li>
                   <li>by a small rectangle with a plus in the middle of it if it is possible.</li>
               </ul> 
           </td>    
       </tr>
</table>
<p>After adding an attribute, a window like shown below will pop up: </p>
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Attribute%20Definition.png" alt="Attribute Definition">
<p>In this window, you can select the type of the Attribute and which value it should include.</p>
<b>Which attributes exist and where they can be placed is defined in the previously designed and imported metamodels.</b>
