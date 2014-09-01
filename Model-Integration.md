## Execution

<table border="1">
  <tr>
    <td><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Integration%20Button.png" alt="Integration Button"></td>
    <td>Integration Button</td>
    <td>Selecting this button causes the start of the Integration Process. (You can find a detailed 
        description of the effect below.)</td>
  </tr>
</table>

## Effect

Assume, you have a source model and a target model (This means that you have an incomplete triple graph without any element in the correspondence component) and you want to create a consistent graph with source component, correspondence component and target component. This tool generates a complete graph 
considering the given rules in an Backward Transformation Process. 

## Closer Demonstration  

<p><b>1. Starting Position:</b> <br />
<p>Incomplete graph without Correspondence Component.</p>
 <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Integration%20Start.png" alt="Integration Start"></p>
<br />

<b>2. Integration</b>  
<p>Execution and generation of a complete triple graph.</p>
   <ol>
       <li>Click the button that is described in <b>"Execution".</b> (above)</li>
       <li><p>If the Integration succeedes the following window will pop up:</p>
           <img src="https://github.com/de-tu-berlin-tfThe green colored marks are just for the illustration of the initial situation.s/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Consistency%20Check%20Integration.png" alt="Source-Target Consistency Check"></p>
           <p>This notification lists the applied rules and whether the Consistency Check has been
              successful.</p>
           <br />
       </li>
   </ol>
<p><b>3. End Stage:</b> <br /></p>
<p>Completed triple Graph with Source Component, Corresponding Component and Target Component.</p>
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/End%20Graph%20Integration.png" alt="Finished BT">
<br />
<b>Important: Important: The green coloured marks specify all elements that have been processed by the execution. If an execution is not successful (consistency check fails), then the unprocessed elements are marked with "[!tr]" in red colour.</b>