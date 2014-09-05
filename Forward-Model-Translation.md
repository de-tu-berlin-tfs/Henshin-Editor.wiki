## Execution

<table border="1">
  <tr>
    <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Forward%20Tranformation.png" alt="Forward Transformation"></td>
    <td>Forward Transformation Button</td>
    <td>Selecting this button causes the start of the Forward Transformation. (You can find a detailed 
        description of the effect below.)</td>
  </tr>
</table>

## Effect

Assume, you have a source model and you want to create a consistent graph with source component, correspondence component and target component. This means that you have an incomplete triple graph with elements in the source component only. Then, this tool generates a completed graph 
using the generated FT-rules in an forward transformation process. 

## Closer Demonstration  

<p><b>1. Starting Position:</b> <br />
<p><b>Input:</b> Incomplete graph without correspondence and target component.</p>
 <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Start%20Forward%20Transformation.png" alt="Start Forward Transformation"></p>
<br />

<b>2. Forward Transformation</b>  
<p>Execution and generation of a complete triple graph.</p>
   <ol>
       <li>Click the button described in <b>"Execution"</b> (see above).</li>
       <li><p>If the transformation succeeds, the following window will pop up:</p>
           <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Source%20Consistency%20Check.png" alt="Source Consistency Check">
           <p>This notification lists the applied rules and whether the consistency check was
              successful.</p>
           <br />
       </li>
   </ol>
<p><b>3. End Stage:</b> <br /></p>
<p>Completed graph with source component, correspondence component and target component.</p>
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Finished%20FT.png" alt="Finished FT">
<br />
<b>Important: The green coloured marks specify all elements that have been translated by the execution.
If an execution is not successful (consistency check fails), then the untranslated elements are marked with "[!tr]" in red colour.</b>

