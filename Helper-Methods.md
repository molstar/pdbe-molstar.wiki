## Helper Methods

**Helper functions are useful to programatically control the plugin. **[Check here the example to see how the helper function can be used](https://embed.plnkr.co/wPqv77XyojXIOrpWokaz/)**

**The plugin/ web-component instance provides helper functions for categories below**

### Canvas/ layout methods
|No.|Function|Parameters|Description|
|---|---|---|---|
|1|setBgColor|`json`<br>`{r:number, g:number, b:number}`|Set Canvas background color<br>Example:`Instance.canvas.setBgColor({r:255, g:255, b:255})` <br>will set the background to white
|2|toggleControls|`boolean`<br>`true\|false`|Toggle controls menu<br>Example:`Instance.canvas.toggleControls(true)`<br>will make the controls visible|
|3|toggleExpanded|`boolean`<br>`true\|false`|Toggle full-screen<br>Example:`Instance.canvas.toggleExpanded(true)`<br>will switch to full-screen|

### Visual methods
|No.|Function|Parameters|Description|
|---|---|---|---|
|1|visibility|`json`<br>`{polymer: boolean, het: boolean, water: boolean, carbs: boolean, density: boolean}`|Change the visual entities visibility<br>Example:`Instance.visual.visibility({het:false, water:false})` <br>will hide the HET and water visuals|
|2|toggleSpin|`boolean`<br>`true\|false`|Toggle visual rotation<br>Example:`Instance.visual.toggleSpin(true)`<br>will rotate the visual|
|3|focus|`json`<br>`{entity_id: string, struct_asym_id: string, start_residue_number: number, end_residue_number: number}[]`|Focus on a particular visual section <br>Example:`Instance.visual.focus([{entity_id: '1', struct_asym_id: 'A', start_residue_number: 10, end_residue_number: 15}])`<br>will focus on residue range 10-15 of Chain 'A' of Entity 1|
|4|selection|`{entity_id: string, struct_asym_id: string, start_residue_number: number, end_residue_number: number, color: any}[], defaultColor:{r:number, g:number, b:number}, focus:boolean`|Color and focus on a specific visual section  <br>Example:`Instance.visual.selection([{entity_id: '1', struct_asym_id: 'A', start_residue_number: 10, end_residue_number: 15, color:{r:255,g:0,b:0}], {r:255,g:255,b:0}, true)`<br>will color residue range 10-15 of Chain 'A' of Entity 1 in red and other residues with the provided default yellow color. The last boolean param is for focus, if set to `true`, the visual will get focused on the given selection|
|5|resetTheme|-|Reset theme to default coloring<br>Example:`Instance.visual.resetTheme()`<br>This method can be used to clear a selection|

### Interactivity methods
|No.|Function|Parameters|Description|
|---|---|---|---|
|1|highlight|`json`<br>`{entity_id: string, struct_asym_id: string, start_residue_number: number, end_residue_number: number}[]`|Trigger highlight<br>Example:`Instance.interactivity.highlight([{entity_id: '1', struct_asym_id: 'A', start_residue_number: 10, end_residue_number: 15}])`|
|2|clearHighlight|-|Clear highlight<br>Example:`Instance.interactivity.clearHighlight()`|
|1|select|`json`<br>`{entity_id: string, struct_asym_id: string, start_residue_number: number, end_residue_number: number}[]`|Trigger Selection<br>Example:`Instance.interactivity.select([{entity_id: '1', struct_asym_id: 'A', start_residue_number: 10, end_residue_number: 15}])`|
|2|clearSelection|-|Clear selection<br>Example:`Instance.interactivity.clearSelection()`|