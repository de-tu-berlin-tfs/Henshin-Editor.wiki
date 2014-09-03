## Execution

<table border="1">
  <tr>
    <td><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/State%20Based%20Forward%20Propagation%20Button.png" alt="State Based Forward Propagation Button"></td>
    <td>State Based Forward Propagation Button</td>
    <td>SelectinA similar windowg this button causes the start of a state based forward propagation. (You can find a detailed
        description of the effect below.)</td>
  </tr>
</table>

## Effect

Assume, you have a triple graph with source component, correspondence component and target component. But you changed the source component and you want to re-establish consistency by transmitting the changes into the target component. Then, this tool generates a completed graph using the generated CC- and FT- rules in an state based forward propagation process. 

## Closer Demonstration  
<p><b>1. Starting Position:</b> <br />
<p><b>Input:</b> Consistent graph</p>
 <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/State%20Based%20Forward%20Propagation%20Start.png" alt="State Based Forward Propagation Start"></p>
<br />

<b>2. Modification of the Source Component</b> 
<br />
<br />
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/State%20Based%20Forward%20Propagation%20Change.png" alt="Source Consistency Check">
<br />

<b>3. State Based Forward Propagation</b> 
<p>Execution and generation of a complete triple graph.</p>
   <ol>
       <li>Click the button described in <b>"Execution"</b> (see above).</li>
       <li>
           <p>
              <ol>
                  <p>
                  <b>The state based forward propagation is divided into two phases:</b>
                  </p>
                  <li><b>The consistency check</b> where the consistent parts will be marked
                      green and the inconsistent parts will be marked red and</li>
                  <li>The <b>propagation of changes</b> where the elements in the target component are
                      adapted according to the source component</li> 
              </ol>
           </p>
           <br />
           <b>i.The Consistency Check</b>
           <br />
           <p>
           After the consistency check has finished, a window like the one below will pop up:
           </p>
           <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/State%20Based%20Propagation%20Consistency%20Check.png" alt="State Based Propagation Consistency Check">
           <p>This notification lists the applied rules and whether the consistency check has been
              successful. (If the consistency check is successful, no further rules will be applied and the
              state based propagation will be finished at this point)</p>
           <br />
           <b>ii.Forward Propagation of Changes</b>
           <br />
            <p>
               In this step, the inconsistent parts in the correspondence component and the target component
               will be deleted and the modified elements from the source side will be transmitted using the
               generated FT-rules for a state based propagation process. A window like the one below will pop
               up:
           </p> 
           <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/State%20Based%20Consistancy%20Check%20Second.png" alt="State Based Consistancy Check Second">
       </li>
   </ol>
<p><b>4. End Stage:</b> <br /></p>
<p>Completed graph with source component, correspondence component and target component.</p>
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/State%20Based%20Propagation%20Finished.png" alt="State Based Propagation Finished">
<br />
<b>Important: If there are no elements in the target component at the beginning of the process, the state
based propagation has the same effects as the forward model translation </b>

