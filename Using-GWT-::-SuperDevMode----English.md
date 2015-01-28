Using the SuperDevMode is quite different because of a particularity that the SuperDevMode Can't support the `<script>` tag in the *gwt.xml files, you must import the specific module add these lines into the HTML host file:

## In you gwt.xml Module file

On lower version of 1.3.0:
```xml
<inherits name='fr.vekia.VkGraph.VkGraphNoScript' />
```

On version 1.3.0 and higher:
```xml
<inherits name='fr.vekia.vkgraph.VkGraphNoScript' />
```

## In you HTML file
```html
<script src="[your_module_name]/jqplot/plugins/jqplot.dateAxisRenderer.min.js"></script>
<script src="[your_module_name]/jqplot/plugins/jqplot.logAxisRenderer.min.js"></script>
<script src="[your_module_name]/jqplot/plugins/jqplot.canvasAxisLabelRenderer.min.js"></script>
<script src="[your_module_name]/jqplot/plugins/jqplot.categoryAxisRenderer.min.js"></script>
<script src="[your_module_name]/jqplot/plugins/jqplot.canvasAxisTickRenderer.min.js"></script>
<script src="[your_module_name]/jqplot/plugins/jqplot.canvasTextRenderer.min.js"></script>
<script src="[your_module_name]/jqplot/plugins/jqplot.cursor.min.js"></script>
<script src="[your_module_name]/jqplot/plugins/jqplot.highlighter.min.js"></script>
<script src="[your_module_name]/jqplot/plugins/jqplot.dragable.min.js"></script>
<script src="[your_module_name]/jqplot/plugins/jqplot.trendline.min.js"></script>
<script src="[your_module_name]/jqplot/plugins/jqplot.pieRenderer.min.js"></script>
<script src="[your_module_name]/jqplot/plugins/jqplot.donutRenderer.min.js"></script>
<script src="[your_module_name]/jqplot/plugins/jqplot.blockRenderer.min.js"></script>
<script src="[your_module_name]/jqplot/plugins/jqplot.pyramidRenderer.min.js"></script>
<script src="[your_module_name]/jqplot/plugins/jqplot.pyramidAxisRenderer.min.js"></script>
<script src="[your_module_name]/jqplot/plugins/jqplot.pyramidGridRenderer.min.js"></script>
<script src="[your_module_name]/jqplot/plugins/jqplot.bubbleRenderer.min.js"></script>
<script src="[your_module_name]/jqplot/plugins/jqplot.ohlcRenderer.js"></script>
<script src="[your_module_name]/jqplot/plugins/jqplot.barRenderer.min.js"></script>
<script src="[your_module_name]/jqplot/plugins/jqplot.BezierCurveRenderer.min.js"></script>
<script src="[your_module_name]/jqplot/plugins/jqplot.meterGaugeRenderer.min.js"></script>
<script src="[your_module_name]/jqplot/plugins/jqplot.canvasOverlay.min.js"></script>
<script src="[your_module_name]/jqplot/plugins/jqplot.enhancedLegendRenderer.min.js"></script>
<script src="[your_module_name]/fr/vekia/js/extendedThemes.js"></script>
<script src="[your_module_name]/fr/vekia/js/exportImg.js"></script>
```

Note that is important to remove this in production mode and use the production integration.