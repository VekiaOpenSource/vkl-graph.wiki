Using the SuperDevMode is quite different because of a particularity that the SuperDevMode Can't support the `<script>` tag in the *gwt.xml files, you must import the specific module add these lines into the HTML host file:

## In you gwt.xml Module file
```xml
<inherits name='fr.vekia.VkGraph.VkGraphNoScript' />
```

## In you HTML file
```html
<script src="showcase/jqplot/plugins/jqplot.dateAxisRenderer.min.js"></script>
<script src="showcase/jqplot/plugins/jqplot.logAxisRenderer.min.js"></script>
<script src="showcase/jqplot/plugins/jqplot.canvasAxisLabelRenderer.min.js"></script>
<script src="showcase/jqplot/plugins/jqplot.categoryAxisRenderer.min.js"></script>
<script src="showcase/jqplot/plugins/jqplot.canvasAxisTickRenderer.min.js"></script>
<script src="showcase/jqplot/plugins/jqplot.canvasTextRenderer.min.js"></script>
<script src="showcase/jqplot/plugins/jqplot.cursor.min.js"></script>
<script src="showcase/jqplot/plugins/jqplot.highlighter.min.js"></script>
<script src="showcase/jqplot/plugins/jqplot.dragable.min.js"></script>
<script src="showcase/jqplot/plugins/jqplot.trendline.min.js"></script>
<script src="showcase/jqplot/plugins/jqplot.pieRenderer.min.js"></script>
<script src="showcase/jqplot/plugins/jqplot.donutRenderer.min.js"></script>
<script src="showcase/jqplot/plugins/jqplot.blockRenderer.min.js"></script>
<script src="showcase/jqplot/plugins/jqplot.pyramidRenderer.min.js"></script>
<script src="showcase/jqplot/plugins/jqplot.pyramidAxisRenderer.min.js"></script>
<script src="showcase/jqplot/plugins/jqplot.pyramidGridRenderer.min.js"></script>
<script src="showcase/jqplot/plugins/jqplot.bubbleRenderer.min.js"></script>
<script src="showcase/jqplot/plugins/jqplot.ohlcRenderer.js"></script>
<script src="showcase/jqplot/plugins/jqplot.barRenderer.min.js"></script>
<script src="showcase/jqplot/plugins/jqplot.BezierCurveRenderer.min.js"></script>
<script src="showcase/jqplot/plugins/jqplot.meterGaugeRenderer.min.js"></script>
<script src="showcase/jqplot/plugins/jqplot.canvasOverlay.min.js"></script>
<script src="showcase/jqplot/plugins/jqplot.enhancedLegendRenderer.min.js"></script>
<script src="showcase/fr/vekia/js/extendedThemes.js"></script>
<script src="showcase/fr/vekia/js/exportImg.js"></script>
```

Note that is important to remove this in production mode and use the production integration.