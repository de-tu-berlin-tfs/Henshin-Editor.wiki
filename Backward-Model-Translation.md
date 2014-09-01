## Execution

<table border="1">
  <tr>
    <td><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Backward%20Transformation.png" alt="Backward Transformation"></td>
    <td>Backward Transformation Button</td>
    <td>Selecting this button causes the start of the Backward Transformation. (You can find a detailed 
        description of the effect below.)</td>
  </tr>
</table>

## Effect
Assume, you have a target model (This means that you have an incomplete triple graph with elements in the target component only) and you want to create a consistent graph with source component, correspondence component and target component. This tool generates a completed graph 
considering the given rules in an Backward Transformation Process. 

## Closer Demonstration  The green colored marks are just for the illustration of the initial situation.

<p><b>1. Starting Position:</b> <br />
<p>Incomplete graph without correspondence and source component.</p>
 <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Backward%20Tranformation%20Start.png" alt="Backward Transformation Start"></p>
<br />

<b>2. Backward Transformation</b>  
<p>Execution and generation of a complete triple graph.</p>
   <ol>
       <li>Click the button described in <b>"Execution".</b> (above)</li>
       <li><p>If the transformation succeedes the following window will pop up:</p>
           <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Target%20Consistency%20Check.png" alt="Target Consistency Check"></p>
           <p>This notification lists the applied rules and whether the Consistency Check has been
              successful.</p>
           <br />
       </li>
   </ol>
<p><b>3. End Stage:</b> <br /></p>
<p>Complete graph with Source Component, Correspondence Component and Target Component.</p>
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Finished%20BT.png" alt="Finished BT">
<br />
<b>Important: The green coloured marks specify all elements that have been translated by the execution. If an execution is not successful (consistency check fails), then the untranslated elements are marked with "[!tr]" in red colour.</b>