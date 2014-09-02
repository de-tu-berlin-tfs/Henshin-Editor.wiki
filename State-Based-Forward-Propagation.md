## Execution

<table border="1">
  <tr>
    <td><img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/State%20Based%20Forward%20Propagation%20Button.png" alt="State Based Forward Propagation Button"></td>
    <td>State Based Forward Propagation Button</td>
    <td>Selecting this button causes the start of a State Based Forward Propagation. (You can find a detailed
        description of the effect below.)</td>
  </tr>
</table>

## Effect

Assume, you have a triple graph with source component, correspondence component and target component. But you changed the source component and you want to re-establish the consistence by transmitting the changes into the Target Component. Then, this tool generates a completed graph considering the given rules in an State Based Forward Propagation Process. 

## Closer Demonstration  

<p><b>1. Starting Position:</b> <br />
<p>Consistent Graph</p>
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
       <li>Click the button described in <b>"Execution".</b> (above)</li>
       <li><p>The State Based Forward Propagation is divided in two phases:
              The consistency check, where the graph is checked on it's inconsistent parts
              and the State Based Propagation where the target components are adapted on the source 
              component </p>
           <p></p>
           <img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Source%20Consistency%20Check.png" alt="Source Consistency Check">
           <p>This notification lists the applied rules and whether the Consistency Check has been
              successful.</p>
           <br />
       </li>
   </ol>
<p><b>4. End Stage:</b> <br /></p>
<p>Completed graph with Source Component, Corresponding Component and Target Component.</p>
<img src="https://github.com/de-tu-berlin-tfs/Henshin-Editor/blob/gh-pages/images/henshinTGGManual/Finished%20FT.png" alt="Finished FT">
<br />
<b>Important: The green coloured marks specify all elements that have been translated by the execution.
If an execution is not successful (consistency check fails), then the untranslated elements are marked with "[!tr]" in red colour.</b>

