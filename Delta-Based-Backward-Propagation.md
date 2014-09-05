## Execution

<table border="1">
  <tr>
    <td width="150px"> <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Delta%20Based%20Backward%20Propagation%20Button.png" alt="Delta Based Backward Propagation Button"></td>
    <td>Delta Based Backward Propagation Button</td>
    <td>Selecting this button causes the start of a delta based backward propagation. (You can find a detailed
        description of the effect below.)</td>
  </tr>
</table>
 
## Effect

<p>
Assume, you have a consistent triple graph with source component, correspondence component and target component (all elements marked green/ with [tr]). Next you perform some modifications on the target component. Then, this tool propagates the changes to the source component using the generated CC-and BT-rules in a delta based backward propagation process:
Only the elements initially marked green (with [tr]) of the triple graph are used in the first phase (consistency checking).<br>
</p>

Therefore we can observe the following scenarios:
<ul>
    <li>User modification with recreation: a user deletes and adds elements again in the source component. Effect: old elements (corresponding to the recreated elements in the source component) will be deleted in the target component. New elements (corresponding to the elements in the source component) will be created in the target component. </li>
    <li>All other Modifications: additions and deletions that do not overlap (no recreation) are propagated to the target component. Effect: No change for preserved elements.</li>   
</ul>

<p><b>1. Starting Position:</b> <br />
<p><b>Input: </b> Consistent graph (<a href="https://github.com/de-tu-berlin-tfs/Henshin-Editor/wiki/Consistency-Checking">Consistency Check </a> 
already performed)</p>
 <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Concistency%20Check%20Before%20Delta%20Propagation%20.png" alt="Concistency Check Before Delta Propagation"></p>
<br />

<b>2. Modification of the Target Component</b> 
<br />
<br />
<p>
<p>Deletion of a node in the target component:
</p>
<br />
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Delta%20Based%20Backward%20Propagation%20Modification%201.png" alt="State Based Backward Propagation Modification 1">
</p>
<br />
<p>
Creation of a new node in the Target component:
</p>
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Delta%20Based%20Backward%20Propagation%20Modification%202.png" alt="Delta Based Backward Propagation Modification 2">
</p>
<br />
<b>3. Delta Based Backward Propagation</b> 
<p>Execution and generation of an adapted triple graph.</p>
   <ol>
       <li>Click the button described in <b>"Execution"</b> (see above).</li>
       <li>
           <p>
              <ol>
                  <p>
                  <b>The delta based backward propagation is divided into two phases:</b>
                  </p>
                  <li>The<b> consistency check</b> where the consistent parts will be marked
                      green and the inconsistent parts will be marked red (<b>Attention:</b> This
                      consistency check will only be applied on the already green marked parts)  and</li>
                  <li>The <b>backward propagation of changes</b> where the source component is adapted to
                      the target component.</li> 
              </ol>
           </p>
           <br />
           <b>i.The Consistency Check</b>
           <br />
           <p>
              After the consistency check has finished, a window like the one below will pop up:
          </p>
           <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Delta%20Based%20Backward%20Propagation%20Consistancy%20Check%20Second.png" alt="Delta Based Backward Propagation Consistancy Check Second">
           <p>This notification lists the applied rules and whether the consistency check has been
              successful.</p>
           <p>After the finished consistency check, the inconsistent parts which were marked green before
              are marked red, the unmarked (new) part remains unmarked.<br>
              It should look like shown in the following picture:</p>
            <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Delta%20Based%20Backward%20Propagation%20Second%20CC%20Graph.png" alt="Delta Based Backward Propagation Second CC Graph">  
           <br />
             <b>ii.F<ul>
    <li>User Modification: a user deletes and adds elements again in the target component. Effect: Old elements (corresponding to the elements in the target component) will be deleted in the source component. New elements (corresponding to the elements in the target component) will be created in the source component.</li>
    <li>Modification: a user does not change some elements in the target component. Effect: No change for these elements.</li>   
</ul>Backward Propagation of Changes</b>
           <br />
            <p>
               In this step, the inconsistent parts in the correspondence component and the source component
               will be deleted and the modified elements from the target side will be transmitted using the
               generated CC- and BT-rules for a delta based backward propagation process. After this process a
               window like the one below will pop up:
            </p> 
         <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Delta%20Based%20Backward%20Propagation%20Third%20CC.png" alt="Delta Based Forward Propagation Third CC">
       </li>
   </ol>
<p><b>4. End Stage:</b> <br /></p>
<p>Completed graph with source component, correspondence component and adapted target component.</p>
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Delta%20Based%20Backward%20Propagation%20Third%20CC%20Graph.png" alt="Delta Based Backward Propagation Third CC Graph">
<br />
<b>Important: If there are no elements in the source component and the correspondence component at the beginning of the process, the delta based backward propagation has the same effects as the backward model translation. </b>