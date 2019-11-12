## PDBe Molstar as Web-component
**PDBe Molstar is also available as a web-component (custom HTML Element)**

* [Steps to include PDBe Molstar Web-component in a web-application](#steps-to-include-pdbe-molstar-as-a-web-component-in-a-web-application)
* [Web-component attributes](#web-component-attributes)

### Steps to include PDBe Molstar as a web-component in a web application

**1. Include the library style and script files in your web page**

```html
<!-- Required for IE11 -->
<script src="https://cdn.jsdelivr.net/npm/babel-polyfill/dist/polyfill.min.js"></script>
<!-- Web component polyfill (only loads what it needs) -->
<script src="https://cdn.jsdelivr.net/npm/@webcomponents/webcomponentsjs/webcomponents-lite.js" charset="utf-8"></script>
<!-- Required to polyfill modern browsers as code is ES5 for IE... -->
<script src="https://cdn.jsdelivr.net/npm/@webcomponents/webcomponentsjs/custom-elements-es5-adapter.js" charset="utf-8"></script>

<!-- CSS -->
<link rel="stylesheet" type="text/css" href="https://www.ebi.ac.uk/pdbe/pdb-component-library/v1.0/css/pdbe-molstar-0.0.1.css">

<!-- For Light Theme include this css file instead of above -->
<!--<link rel="stylesheet" type="text/css" href="https://www.ebi.ac.uk/pdbe/pdb-component-library/v1.0/css/pdbe-molstar-light-0.0.1.css">-->
<!--
Tip: Set background color to white for light theme
-->

<!-- JS -->
<script type="text/javascript" src="https://www.ebi.ac.uk/pdbe/pdb-component-library/v1.0/js/pdbe-molstar-component-0.0.1.js"></script>
```
*Until web components are natively supported by all browsers, it is necessary to use polyfills

**2. Include PDBe Molstar as HTML Element**
```html
<pdbe-molstar molecule-id="1cbs"></pdbe-molstar>
```
**[Check here the example demonstrating all the steps](https://embed.plnkr.co/QHwyhrajvVr9tuPfkgzA/)**

### Web-component attributes
|No.|Attribute|Details|
|---|---|---|
|01|molecule-id|Load PDB Data<br>Example:<br>`<pdbe-molstar molecule-id="1cbs"></pdbe-molstar>`|
|02|`custom-data-url`<br>`custom-data-format`|Load Custom Data<br>Example:<br>`<pdbe-molstar custom-data-url="https://www.ebi.ac.uk/pdbe/coordinates/1cbs/cartoon" custom-data-format="pdb"></pdbe-molstar>`|
|03|`ligand-label-comp-id`<br>`ligand-auth-asym-Id`<br>`ligand-auth-seq-id`<br>`ligand-hydrogens`|Load PDBe Ligand view<br>[Example (REA)](https://www.ebi.ac.uk/pdbe/entry/pdb/1cbs/bound/REA)<br>Example:<br>`<pdbe-molstar ligand-label-comp-id="REA" ligand-auth-asym-Id="A" ligand-auth-seq-id="200" ligand-hydrogens="true"></pdbe-molstar>`<br><br>*** `ligand-auth-asym-Id` and `ligand-hydrogens` are optional and atleast one is required of `ligand-label-comp-id` and `ligand-auth-seq-id`|
|04|`assembly-id`|Specify Assembly<br>Example:<br>`<pdbe-molstar molecule-id="1cbs" assembly-id="1"></pdbe-molstar>`|
|05|`bg-color-r`<br>`bg-color-g`<br>`bg-color-b`|Background color<br>Example:<br>`<pdbe-molstar molecule-id="1cbs" bg-color-r="255" bg-color-g="255" bg-color-b="255"></pdbe-molstar>`<br><br>This will load structure for '1cbs' and set background color to white|
|06|`highlight-color-r`<br>`highlight-color-g`<br>`highlight-color-b`|Highlight color<br>Example:<br>`<pdbe-molstar molecule-id="1cbs" highlight-color-r="255" highlight-color-g="102" highlight-color-b="153"></pdbe-molstar>`<br><br>This will set the default color appearing on mouse-over|
|07|`select-color-r`<br>`select-color-g`<br>`select-color-b`|Selection color<br>Example:<br>`<pdbe-molstar molecule-id="1cbs" select-color-r="255" select-color-g="102" select-color-b="153"></pdbe-molstar>`<br><br>This will set the default selection appearing on Shift key + mouse-click|
|08|`visual-style`|Visual styling<br>Example:<br>`<pdbe-molstar molecule-id="1cbs" visual-style="spacefill"></pdbe-molstar>`<br><br>***Accepted values - `'cartoon' \| 'ball-and-stick' \| 'carbohydrate' \| 'distance-restraint' \| 'ellipsoid' \| 'gaussian-surface' \| molecular-surface' \| 'point' \| 'putty' \| 'spacefill'`|
|09|`hide-polymer`<br>`hide-water`<br>`hide-het`<br>`hide-carbs`|Hide visuals<br>Example:<br>`<pdbe-molstar molecule-id="1cbs" hide-water="true" hide-het="true"></pdbe-molstar>`<br><br>***will not render HET and water visual in the 3D view|
|10|pdbe-url|Url for PDB data<br>Example:<br>`<pdbe-molstar molecule-id="1cbs" pdbe-url="https://www.ebi.ac.uk/pdbe/"></pdbe-molstar>`<br><br>***This option is to set the default base url for the data source. Mostly used internally to test the plugin on different environments|
|11|`load-maps`|Load Electron Density Maps from the Volume Server<br>Example:<br>`<pdbe-molstar molecule-id="1cbs" load-maps="true"></pdbe-molstar>`<br><br>**default - false|
|12|`validation-annotation`|Load Validation Report Annotation<br>Example:<br>`<pdbe-molstar molecule-id="1cbs" validation-annotation="true"></pdbe-molstar>`<br><br>This will add 'Annotations' control in the menu. **default - false|
|13|`domain-annotation`|Load Domain Annotation<br>Example:<br>`<pdbe-molstar molecule-id="1cbs" domain-annotation="true"></pdbe-molstar>`<br><br>This will add 'Annotations' control in the menu. **default - false|
|14|`low-precision`|Load low precision coordinates from the Model server<br>Example:<br>`<pdbe-molstar molecule-id="1cbs" low-precision="true"></pdbe-molstar>`<br><br>**default - true|
|15|`expanded`|Display full-screen by default on load<br>Example:<br>`<pdbe-molstar molecule-id="1cbs" expanded="true"></pdbe-molstar>`<br><br>**default - false|
|16|`hide-controls`|Hide controls menu<br>Example:<br>`<pdbe-molstar molecule-id="1cbs" hide-controls="true"></pdbe-molstar>`<br><br>**default - false|
|17|`landscape`|Set landscape view. The controls will similar to the full-screen view.<br>Example:<br>`<pdbe-molstar molecule-id="1cbs" landscape="true"></pdbe-molstar>`<br><br>**default - false|
|18|`load-cartoons-only`|Load only cartoon coordinates from the Model server<br>Example:<br>`<pdbe-molstar molecule-id="1cbs" load-cartoons-only="true"></pdbe-molstar>`<br><br>**default - false|
|19|`select-interaction`|Switch off the default selection interaction behaviour. This option is used while rendering the 'ligandView'<br>Example:<br>`<pdbe-molstar molecule-id="1cbs" select-interaction="false"></pdbe-molstar>`<br><br>**default - true|
|20|`pdbe-logo`|Display PDBe entry link in top right corner of the canvas<br>Example:<br>`<pdbe-molstar molecule-id="1cbs" pdbe-link="false"></pdbe-molstar>`<br><br>**default - true|
|21|`subscribe-events`|Display PDBe entry link in top right corner of the canvas<br>Example:<br>`<pdbe-molstar molecule-id="1cbs" subscribe-events="false"></pdbe-molstar>`<br><br>**default - true|