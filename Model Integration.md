## Execution

<table border="1">
  <tr>
    <td width="100px"><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Integration%20Button.png" alt="Integration Button"></td>
    <td>Integration Button</td>
    <td>Selecting this button causes the start of the integration process. (You can find a detailed 
        description of the effect below.)</td>
  </tr>
</table>

## Effect

Assume, you have a source model and a target model (this means that you have an incomplete triple graph without any element in the correspondence component) and you want to create a consistent graph with source component, correspondence component and target component. This tool generates a complete graph 
using the generated IT-rules in an model integration process. 

## Closer Demonstration  

<p><b>1. Starting Position:</b> <br />
<p><b>Input: </b>Incomplete graph without correspondence component.</p>
 <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Integration%20Start.png" alt="Integration Start"></p>
<br />

<b>2. Integration</b>  
<p>Execution and generation of a complete triple graph.</p>
   <ol>
       <li>Click the button that is described in <b>"Execution"</b> (see above).</li>
       <li><p>If the integration succeedes the following window will pop up:</p>
           <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Consistency%20Check%20Integration.png" alt="Source-Target Consistency Check"></p>
           <p>This notification lists the applied rules and whether the Consistency Check was
              successful.</p>
           <br />
       </li>
   </ol>
<p><b>3. End Stage:</b> <br /></p>
<p>Completed triple graph with source component, corresponding component and target component.</p>
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/End%20Graph%20Integration.png" alt="Finished BT">
<br />
<b>Important: The green coloured marks specify all elements that have been processed by the execution. If an execution is not successful (consistency check fails), then the unprocessed elements are marked with "[!tr]" in red colour.</b>