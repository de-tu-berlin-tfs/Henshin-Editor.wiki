## Execution

<table border="1">
  <tr>
    <td> <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Delta%20Based%20Forward%20Propagation%20Button.png" alt="Delta Based Forward Propagation Button"></td>
    <td>Delta Based Forward Propagation Button</td>
    <td>Selecting this button causes the start of a delta based forward propagation. (You can find a detailed
        description of the effect below.)</td>
  </tr>
</table>

## Effect

<p>
Assume, you have a consistent triple graph with source component, correspondence component and target component (all elements marked green/ with [tr]). Next you perform some modifications on the source component. Then, this tool propagates the changes to the target component using the generated CC-and BT-rules in a delta based forward propagation process:
Only the elements initially marked green (with [tr]) of the triple graph are used in the first phase (consistency checking).<br>
</p>

Therefore we can observe the following scenarios:
<ul>
    <li>User Modification: a user deletes and adds elements again in the source component. Effect: Old Elements (corresponding to the elements in the source component) will be deleted in the Target Component. New Elements (corresponding to the elements in the source component) will be created in the target component. </li>
    <li>Modification: a user does not change some elements in the source component. Effect: No change for these elements.</li>   
</ul>

## Closer Demonstration  

<p><b>1. Starting Position:</b> <br />
<p><b>Input: </b> Consistent graph (<a href="https://github.com/de-tu-berlin-tfs/Henshin-Editor/wiki/Consistency-Checking">Consistency Check </a> 
already performed)</p>
 <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Concistency%20Check%20Before%20Delta%20Propagation%20.png" alt="Concistency Check Before Delta Propagation"></p>
<br />

<b>2. Modification of the Source Component</b> 
<br />
<br />
<p>
<p>Deletion of a node in the source component:
</p>
<br />
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Delta%20Based%20Propagation%20Modification%201.png" alt="State Based Backward Propagation Change">
</p>
<br />
<p>
Creation of a new node in the source component:
</p>
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Delta%20Based%20Propagation%20Modification%202.png" alt="State Based Backward Propagation Change">
</p>
<br />
<b>3. State Based Backward Propagation</b> 
<p>Execution and generation of a complete triple graph.</p>
   <ol>
       <li>Click the button described in <b>"Execution"</b> (see above).</li>
       <li>
           <p>
              <ol>
                  <p>
                  <b>The state based backward propagation is divided into two phases:</b>
                  </p>
                  <li>The<b> consistency check</b> where the consistent parts will be marked
                      green and the inconsistent parts will be marked red and</li>
                  <li>The <b>propagation of changes</b> where the source component is adapted to
                      the target component</li> 
              </ol>
           </p>
           <br />
           <b>i.The Consistency Check</b>
           <br />
           <p>
              After the consistency check has finished, a window like the one below will pop up:
          </p>
           <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/State%20B.png" alt="State Based Backward Propagation Change">
</p>ased%20Propagation%20Consistency%20Check.png" alt="State Based Propagation Consistency Check">
           <p>This notification <b>lists the applied rules and whether the consistency check has been
              successful. (If the consistency check is successful, no further rules will be applied and the
              state based backward propagation will be finished)</p>
           <br />
             <b>ii.Backward Propagation of Changes</b>
           <br />
            <p>
               In this step, the inconsistent parts in the correspondence component and the source component
               will be deleted and the modified elements from the target side will be transmitted using the
               generated CC- and BT-rules for a state based backward propagation process. A window like the
               one below will pop up:
            </p> 
           <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/State%20Based%20Backward%20Propagation%20Consistancy%20Check%20Second.png" alt="State Based Backward Propagation Consistancy Check"><b>
       </li>
   </ol>
<p><b>4. End Stage:</b> <br /></p>
<p>Completed graph with source component, correspondence component and target component.</p>
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/State%20Based%20Propagation%20Finished.png" alt="State Based Propagation Finished">
<br />
<b>Important: If there are no elements in the target component at the beginning of the process, the state
based propagation has the same effects as the forward model translation </b>
