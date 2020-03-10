## Helper Methods

Helper functions are useful to programatically control the visualization.
Check here the example to see how the helper function can be used with -
* **[plugin implementation](https://embed.plnkr.co/wPqv77XyojXIOrpWokaz/)**
* **[web-component implementation](https://embed.plnkr.co/nZnoreVvUI7wl2CJTxBZ/)**


**The plugin/ web-component instance provides helper functions for categories below**

### Canvas/ layout methods
|No.|Function|Parameters|Description|
|---|---|---|---|
|1|setBgColor|`color`<br>Type: `json`<br>`{r:number, g:number, b:number}`|Set Canvas background color<br>Example:`Instance.canvas.setBgColor({r:255, g:255, b:255})` <br>will set the background to white
|2|toggleControls|`isVisible`<br>Type: `boolean`<br>`true\|false`<br><i>Optional</i>|Toggle controls menu<br>Example:`Instance.canvas.toggleControls(true)`<br>will make the controls visible|
|3|toggleExpanded|`isExpanded`<br>Type: `boolean`<br>`true\|false`<br><i>Optional</i>|Toggle full-screen<br>Example:`Instance.canvas.toggleExpanded(true)`<br>will switch to full-screen|

### Visual methods
|No.|Function|Parameters|Description|
|---|---|---|---|
|1|visibility|`data`<br>Type: `json`<br>`{polymer: boolean, het: boolean, water: boolean, carbs: boolean, density: boolean}`|Change the visual entities visibility<br>Example:`Instance.visual.visibility({het:false, water:false})` <br>will hide the HET and water visuals|
|2|toggleSpin|`isSpinning`<br>Type: `boolean`<br>`true\|false`<br><i>Optional</i>|Toggle visual rotation<br>Example:`Instance.visual.toggleSpin(true)`<br>will rotate the visual|
|3|focus|`params`<br>Type: `json`<br>`{entity_id: string, struct_asym_id: string, start_residue_number: number, end_residue_number: number}[]`|Focus on a particular visual section <br>Example:`Instance.visual.focus([{entity_id: '1', struct_asym_id: 'A', start_residue_number: 10, end_residue_number: 15}])`<br>will focus on residue range 10-15 of Chain 'A' of Entity 1|
|4|selection|`params`, `defaultColor`, `focus`<br>Type: `params: {entity_id: string, struct_asym_id: string, start_residue_number: number, end_residue_number: number, color: any}[]`,<br> `defaultColor:{r:number, g:number, b:number}`,<br> `focus:boolean`|Color and focus on a specific visual section  <br>Example:`Instance.visual.selection([{entity_id: '1', struct_asym_id: 'A', start_residue_number: 10, end_residue_number: 15, color:{r:255,g:0,b:0}], {r:255,g:255,b:0}, true)`<br>will color residue range 10-15 of Chain 'A' of Entity 1 in red and other residues with the provided default yellow color. The last boolean param is for focus, if set to `true`, the visual will get focused on the given selection|
|5|reset|`resetCamera`,`resetTheme`<br>Type: `boolean`|Reset theme to default coloring<br>Example:`Instance.visual.reset(true, true)`<br>This method can be used to clear a selection|
|6|update|plugin parameters [Refer here](https://github.com/PDBeurope/pdbe-molstar/wiki/PDBe-Molstar-as-JS-plugin#plugin-parameters-options)|Updates the instance<br>Example:`Instance.visual.update({moleculeId: '1cbs'})`<br>This method particularly used to update the main data(source)|

### Interactivity methods
|No.|Function|Parameters|Description|
|---|---|---|---|
|1|highlight|`params`<br>Type: `json`<br>`{entity_id: string, struct_asym_id: string, start_residue_number: number, end_residue_number: number}[]`|Trigger highlight<br>Example:`Instance.interactivity.highlight([{entity_id: '1', struct_asym_id: 'A', start_residue_number: 10, end_residue_number: 15}])`|
|2|clearHighlight|-|Clear highlight<br>Example:`Instance.interactivity.clearHighlight()`|
|3|select|`params`<br>Type: `json`<br>`{entity_id: string, struct_asym_id: string, start_residue_number: number, end_residue_number: number}[]`|Trigger Selection<br>Example:`Instance.interactivity.select([{entity_id: '1', struct_asym_id: 'A', start_residue_number: 10, end_residue_number: 15}])`|
|4|clearSelection|-|Clear selection<br>Example:`Instance.interactivity.clearSelection()`|