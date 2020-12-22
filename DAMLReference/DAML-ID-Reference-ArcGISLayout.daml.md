```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          12/11/2020
ArcGIS Pro:    2.7
Visual Studio: 2017, 2019
```


Click this link to view [ArcGISLayout.daml](../blob/master/DAML/ArcGISLayout.daml.xml).
<ul><li><a href="#controls">controls</a></li>
<ul>
<li><a href="#button">button</a></li>
<li><a href="#combobox">comboBox</a></li>
<li><a href="#checkbox">checkBox</a></li>
<li><a href="#customcontrol">customControl</a></li>
<li><a href="#dynamicmenu">dynamicMenu</a></li>
<li><a href="#editbox">editBox</a></li>
<li><a href="#labelcontrol">labelControl</a></li>
<li><a href="#spinner">spinner</a></li>
<li><a href="#tool">tool</a></li>
</ul>
<li><a href="#categories">categories</a></li>
<li><a href="#conditions">conditions</a></li>
<li><a href="#dockpanes">dockpanes</a></li>
<li><a href="#galleries">galleries</a></li>
<li><a href="#groups">groups</a></li>
<li><a href="#insertsheet">insertsheet</a></li>
<li><a href="#menus">menus</a></li>
<li><a href="#minitoolbars">minitoolbars</a></li>
<li><a href="#modules">modules</a></li>
<li><a href="#palettes">palettes</a></li>
<ul>
<li><a href="#buttonpalette">buttonPalette</a></li>
<li><a href="#toolpalette">toolPalette</a></li>
</ul>
<li><a href="#panes">panes</a></li>
<li><a href="#propertysheets">propertysheets</a></li>
<li><a href="#splitbuttons">splitbuttons</a></li>
<li><a href="#subgroups">subgroups</a></li>
<li><a href="#tabgroups">tabgroups</a></li>
<li><a href="#tabs">tabs</a></li>
<li><a href="#toolbars">toolbars</a></li>
</ul>

<h2><a id="controls">controls</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="button">button</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_layouts_activateMap"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ActivateMapFrame32.png"></span></td><td>Name: Activate<br/>ID: esri_layouts_activateMap</td></tr>
<tr><td></td><td>Name: Add Guide<br/>ID: esri_layouts_addGuide</td></tr>
<tr><td></td><td>Name: Add Guides...<br/>ID: esri_layouts_addGuides</td></tr>
<tr><td><span title="esri_layouts_addToSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodAdd16.png"></span></td><td>Name: Add to Current Selection<br/>ID: esri_layouts_addToSelectionButton<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_addVerticesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAddVertex32.png"></span></td><td>Name: Add<br/>ID: esri_layouts_addVerticesButton</td></tr>
<tr><td><span title="esri_layouts_alignBottom"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignBottom16.png"></span></td><td>Name: Align Bottom<br/>ID: esri_layouts_alignBottom</td></tr>
<tr><td><span title="esri_layouts_alignCenter"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignCenter16.png"></span></td><td>Name: Align Center<br/>ID: esri_layouts_alignCenter</td></tr>
<tr><td><span title="esri_layouts_alignLeft"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignLeft16.png"></span></td><td>Name: Align Left<br/>ID: esri_layouts_alignLeft</td></tr>
<tr><td><span title="esri_layouts_alignMiddle"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignMiddle16.png"></span></td><td>Name: Align Middle<br/>ID: esri_layouts_alignMiddle</td></tr>
<tr><td><span title="esri_layouts_alignRight"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignRight16.png"></span></td><td>Name: Align Right<br/>ID: esri_layouts_alignRight</td></tr>
<tr><td><span title="esri_layouts_alignTop"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignTop16.png"></span></td><td>Name: Align Top<br/>ID: esri_layouts_alignTop</td></tr>
<tr><td></td><td>Name: Align to Page<br/>ID: esri_layouts_alignToPage</td></tr>
<tr><td><span title="esri_layouts_andSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodSelect16.png"></span></td><td>Name: Select From Current Selection<br/>ID: esri_layouts_andSelectionButton<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_backgroundStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_backgroundStyleButton</td></tr>
<tr><td><span title="esri_layouts_borderStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_borderStyleButton</td></tr>
<tr><td><span title="esri_layouts_bringForward"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Bring_Forward32.png"></span></td><td>Name: Bring Forward<br/>ID: esri_layouts_bringForward</td></tr>
<tr><td><span title="esri_layouts_bringToFront"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Bring_To_Front32.png"></span></td><td>Name: Bring To Front<br/>ID: esri_layouts_bringToFront</td></tr>
<tr><td></td><td>Name: To Bezier Curve<br/>ID: esri_layouts_changesegment_ToBezierCurveCommand</td></tr>
<tr><td></td><td>Name: To Circular Arc<br/>ID: esri_layouts_changesegment_ToCircularArcCommand</td></tr>
<tr><td></td><td>Name: To Line<br/>ID: esri_layouts_changesegment_ToLineCommand</td></tr>
<tr><td><span title="esri_layouts_chartOpenButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Generic_Chart32.png"></span></td><td>Name: Open<br/>ID: esri_layouts_chartOpenButton</td></tr>
<tr><td><span title="esri_layouts_clearSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutClearSelected32.png"></span></td><td>Name: Clear Selection<br/>ID: esri_layouts_clearSelectionButton</td></tr>
<tr><td><span title="esri_layouts_clearSketchButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchDiscard32.png"></span></td><td>Name: Cancel<br/>ID: esri_layouts_clearSketchButton</td></tr>
<tr><td><span title="esri_layouts_colorSelectorButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ColorSelector32.png"></span></td><td>Name: More Colors...<br/>ID: esri_layouts_colorSelectorButton</td></tr>
<tr><td><span title="esri_layouts_continueVerticesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditLine32.png"></span></td><td>Name: Continue<br/>ID: esri_layouts_continueVerticesButton<br/>Condition: esri_layouts_elementsSourceCondition</td></tr>
<tr><td></td><td>Name: Convert To Features<br/>ID: esri_layouts_ConvertToFeaturesButton</td></tr>
<tr><td><span title="esri_layouts_ConvertToGraphicsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutConvertToGraphics16.png"></span></td><td>Name: Convert To Graphics<br/>ID: esri_layouts_ConvertToGraphicsButton</td></tr>
<tr><td><span title="esri_layouts_createNewSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodNew16.png"></span></td><td>Name: Create New Selection<br/>ID: esri_layouts_createNewSelectionButton<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_createThumbnail"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ItemThumbnailCreate32.png"></span></td><td>Name: Create Thumbnail<br/>ID: esri_layouts_createThumbnail</td></tr>
<tr><td></td><td>Name: Custom page size...<br/>ID: esri_layouts_customNewLayoutButton</td></tr>
<tr><td></td><td>Name: Custom page size...<br/>ID: esri_layouts_customPageSizeButton</td></tr>
<tr><td></td><td>Name: Select page from printer...<br/>ID: esri_layouts_customPageSizeFromPrinter</td></tr>
<tr><td><span title="esri_layouts_deactivateMap"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutUnfocusDataFrame32.png"></span></td><td>Name: Close Activation<br/>ID: esri_layouts_deactivateMap</td></tr>
<tr><td><span title="esri_layouts_defaultElevationGuideBarStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultElevationGuideBarStyleButton</td></tr>
<tr><td><span title="esri_layouts_defaultLineStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultLineStyleButton</td></tr>
<tr><td><span title="esri_layouts_defaultMapGridStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultMapGridStyleButton</td></tr>
<tr><td><span title="esri_layouts_defaultMeterReferenceStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultMeterReferenceStyleButton</td></tr>
<tr><td><span title="esri_layouts_defaultNorthArrowStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultNorthArrowStyleButton</td></tr>
<tr><td><span title="esri_layouts_defaultPointStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultPointStyleButton</td></tr>
<tr><td><span title="esri_layouts_defaultPolygonStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultPolygonStyleButton</td></tr>
<tr><td><span title="esri_layouts_defaultScaleBarStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultScaleBarStyleButton</td></tr>
<tr><td><span title="esri_layouts_defaultSlopeGuideStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultSlopeGuideStyleButton</td></tr>
<tr><td><span title="esri_layouts_defaultTextStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultTextStyleButton</td></tr>
<tr><td><span title="esri_layouts_defineSeries"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapSeries32.png"></span></td><td>Name: Map Series<br/>ID: esri_layouts_defineSeries</td></tr>
<tr><td><span title="esri_layouts_deleteSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete<br/>ID: esri_layouts_deleteSelectionButton</td></tr>
<tr><td><span title="esri_layouts_DeleteVertexContextMenuItem"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td><td>Name: Delete Vertex<br/>ID: esri_layouts_DeleteVertexContextMenuItem</td></tr>
<tr><td><span title="esri_layouts_deleteVerticesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDeleteVertex32.png"></span></td><td>Name: Delete<br/>ID: esri_layouts_deleteVerticesButton</td></tr>
<tr><td><span title="esri_layouts_distributeHorizontalCenters"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementDistributeHorizontally16.png"></span></td><td>Name: Distribute Horizontal Centers<br/>ID: esri_layouts_distributeHorizontalCenters</td></tr>
<tr><td></td><td>Name: Distribute Horizontally<br/>ID: esri_layouts_distributeHorizontalSpacing</td></tr>
<tr><td><span title="esri_layouts_distributeVerticalCenters"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementDistributeVertically16.png"></span></td><td>Name: Distribute Vertical Centers<br/>ID: esri_layouts_distributeVerticalCenters</td></tr>
<tr><td></td><td>Name: Distribute Vertically<br/>ID: esri_layouts_distributeVerticalSpacing</td></tr>
<tr><td></td><td>ID: esri_layouts_dummyButton<br/>Condition: false</td></tr>
<tr><td><span title="esri_layouts_editTextButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementText32.png"></span></td><td>Name: Edit Text<br/>ID: esri_layouts_editTextButton</td></tr>
<tr><td><span title="esri_layouts_editVerticesContext"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditVertices32.png"></span></td><td>Name: Edit Vertices<br/>ID: esri_layouts_editVerticesContext</td></tr>
<tr><td><span title="esri_layouts_EditVerticesContinue"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditLine32.png"></span></td><td>Name: Continue Feature<br/>ID: esri_layouts_EditVerticesContinue<br/>Condition: esri_layouts_EditingMapCondition</td></tr>
<tr><td><span title="esri_layouts_elevationGuideBarStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_elevationGuideBarStyleButton</td></tr>
<tr><td><span title="esri_layouts_exportMapSeries"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericExport16.png"></span></td><td>Name: Export to File...<br/>ID: esri_layouts_exportMapSeries</td></tr>
<tr><td><span title="esri_layouts_finishSketchButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchFinish32.png"></span></td><td>Name: Finish<br/>ID: esri_layouts_finishSketchButton<br/>Condition: esri_layouts_elementsSourceCondition</td></tr>
<tr><td></td><td>Name: Fit To Margin Height<br/>ID: esri_layouts_fitToMarginHeight</td></tr>
<tr><td></td><td>Name: Fit To Margins<br/>ID: esri_layouts_fitToMargins</td></tr>
<tr><td></td><td>Name: Fit To Margin Width<br/>ID: esri_layouts_fitToMarginWidth</td></tr>
<tr><td><span title="esri_layouts_flipHorizontal"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRotateFlipHorizontal16.png"></span></td><td>Name: Flip Horizontal<br/>ID: esri_layouts_flipHorizontal</td></tr>
<tr><td></td><td>Name: Flip Vertical<br/>ID: esri_layouts_flipVertical</td></tr>
<tr><td><span title="esri_layouts_groupSelectedElementsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementGroup16.png"></span></td><td>Name: Group<br/>ID: esri_layouts_groupSelectedElementsButton</td></tr>
<tr><td></td><td>Name: Import Layout<br/>ID: esri_layouts_importLayout<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: Import<br/>ID: esri_layouts_importLayoutContext<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_layouts_importMap"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapDocumentImport32.png"></span></td><td>Name: Import Map<br/>ID: esri_layouts_importMap<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_layouts_importMapContext"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapDocumentImport32.png"></span></td><td>Name: Import<br/>ID: esri_layouts_importMapContext<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: Import layout file...<br/>ID: esri_layouts_importPAGX</td></tr>
<tr><td><span title="esri_layouts_importThumbnail"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport32.png"></span></td><td>Name: Import Thumbnail<br/>ID: esri_layouts_importThumbnail</td></tr>
<tr><td><span title="esri_layouts_InsertVertexContextMenuItem"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td><td>Name: Add Vertex<br/>ID: esri_layouts_InsertVertexContextMenuItem</td></tr>
<tr><td></td><td>Name: Intersect<br/>ID: esri_layouts_intersectShapes</td></tr>
<tr><td></td><td>Name: Keep the last tool active<br/>ID: esri_layouts_lastToolActive</td></tr>
<tr><td><span title="esri_layouts_layoutPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_layouts_layoutPropertiesButton<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_lineStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_lineStyleButton</td></tr>
<tr><td></td><td>Name: Make Same Height<br/>ID: esri_layouts_makeSameHeight</td></tr>
<tr><td></td><td>Name: Make Same Size<br/>ID: esri_layouts_makeSameSize</td></tr>
<tr><td></td><td>Name: Make Same Width<br/>ID: esri_layouts_makeSameWidth</td></tr>
<tr><td><span title="esri_layouts_mapGridStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_mapGridStyleButton</td></tr>
<tr><td><span title="esri_layouts_mapOpenButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Map32.png"></span></td><td>Name: Open<br/>ID: esri_layouts_mapOpenButton</td></tr>
<tr><td><span title="esri_layouts_mapSeriesPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_layouts_mapSeriesPropertiesButton<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_mapSeriesRefreshButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapSeriesRefresh32.png"></span></td><td>Name: Refresh<br/>ID: esri_layouts_mapSeriesRefreshButton</td></tr>
<tr><td><span title="esri_layouts_meterReferenceStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_meterReferenceStyleButton</td></tr>
<tr><td><span title="esri_layouts_MoveContextMenuItem"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingXYZDeltaContructor32.png"></span></td><td>Name: Move...<br/>ID: esri_layouts_MoveContextMenuItem</td></tr>
<tr><td><span title="esri_layouts_MoveToContextMenuItem"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingXYZAbsoluteContructor32.png"></span></td><td>Name: Move To...<br/>ID: esri_layouts_MoveToContextMenuItem</td></tr>
<tr><td><span title="esri_layouts_moveVerticesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSelectVertexLassoTool32.png"></span></td><td>Name: Normal<br/>ID: esri_layouts_moveVerticesButton</td></tr>
<tr><td><span title="esri_layouts_navigateContext"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNavigateTool32.png"></span></td><td>Name: Navigate<br/>ID: esri_layouts_navigateContext</td></tr>
<tr><td><span title="esri_layouts_newCustomGridButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td><td>Name: New Custom Grid<br/>ID: esri_layouts_newCustomGridButton</td></tr>
<tr><td><span title="esri_layouts_newExtentIndicatorButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Insert_Extent_Indicator16.png"></span></td><td>Name: Extent Indicator<br/>ID: esri_layouts_newExtentIndicatorButton</td></tr>
<tr><td></td><td>Name: Slope Guide<br/>ID: esri_layouts_newSlopeGuideButton<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_northArrowStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_northArrowStyleButton</td></tr>
<tr><td></td><td>Name: Nudge Down<br/>ID: esri_layouts_nudgeDown</td></tr>
<tr><td></td><td>Name: Nudge Left<br/>ID: esri_layouts_nudgeLeft</td></tr>
<tr><td></td><td>Name: Nudge Right<br/>ID: esri_layouts_nudgeRight</td></tr>
<tr><td></td><td>Name: Nudge Up<br/>ID: esri_layouts_nudgeUp</td></tr>
<tr><td></td><td>Name: Selection<br/>ID: esri_layouts_openSelectionSettings</td></tr>
<tr><td></td><td>Name: Import web map or print web map...<br/>ID: esri_layouts_openWebMapFromFileButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_layouts_outlineColorSelectorButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ColorSelector32.png"></span></td><td>Name: More Colors...<br/>ID: esri_layouts_outlineColorSelectorButton</td></tr>
<tr><td><span title="esri_layouts_pageFixedZoomInButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutFixedZoomIn16.png"></span></td><td>Name: Fixed Zoom In<br/>ID: esri_layouts_pageFixedZoomInButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_layouts_pageFixedZoomOutButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutFixedZoomOut16.png"></span></td><td>Name: Fixed Zoom Out<br/>ID: esri_layouts_pageFixedZoomOutButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_layouts_pageNavigate"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementsZoomToSelected16.png"></span></td><td>Name: Navigate to page<br/>ID: esri_layouts_pageNavigate</td></tr>
<tr><td><span title="esri_layouts_pageNextExtentButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomNextExtent16.png"></span></td><td>Name: Next Extent<br/>ID: esri_layouts_pageNextExtentButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_layouts_pagePrevExtentButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomPreviousExtent16.png"></span></td><td>Name: Previous Extent<br/>ID: esri_layouts_pagePrevExtentButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_layouts_pageZoom100PercentButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomTo100Percent16.png"></span></td><td>Name: Zoom 100%<br/>ID: esri_layouts_pageZoom100PercentButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_layouts_pageZoomFullButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomWholePage16.png"></span></td><td>Name: Zoom to Page<br/>ID: esri_layouts_pageZoomFullButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_layouts_pageZoomPageWidthButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomPageWidth16.png"></span></td><td>Name: Page Width<br/>ID: esri_layouts_pageZoomPageWidthButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_layouts_pageZoomToSelected"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementsZoomToSelected16.png"></span></td><td>Name: Zoom To Selected<br/>ID: esri_layouts_pageZoomToSelected<br/>Condition: esri_layouts_selectedElementsCondition</td></tr>
<tr><td><span title="esri_layouts_pointStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_pointStyleButton</td></tr>
<tr><td><span title="esri_layouts_polygonStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_polygonStyleButton</td></tr>
<tr><td><span title="esri_layouts_printMapSeries"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericPrint16.png"></span></td><td>Name: Print...<br/>ID: esri_layouts_printMapSeries</td></tr>
<tr><td><span title="esri_layouts_projectContainer_NewLayout"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNew32.png"></span></td><td>Name: New Layout<br/>ID: esri_layouts_projectContainer_NewLayout</td></tr>
<tr><td><span title="esri_layouts_projectItem_ExportLayout"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericExport32.png"></span></td><td>Name: Export to File...<br/>ID: esri_layouts_projectItem_ExportLayout</td></tr>
<tr><td><span title="esri_layouts_projectItem_LayoutProperties"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_layouts_projectItem_LayoutProperties</td></tr>
<tr><td><span title="esri_layouts_projectItem_OpenLayout"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layout16.png"></span></td><td>Name: Open<br/>ID: esri_layouts_projectItem_OpenLayout</td></tr>
<tr><td><span title="esri_layouts_projectItem_RemoveLayout"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Delete<br/>ID: esri_layouts_projectItem_RemoveLayout</td></tr>
<tr><td></td><td>Name: Remove All Guides<br/>ID: esri_layouts_removeAllGuides</td></tr>
<tr><td><span title="esri_layouts_removeExtentIndicatorButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Remove<br/>ID: esri_layouts_removeExtentIndicatorButton</td></tr>
<tr><td><span title="esri_layouts_removeFromSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodRemove16.png"></span></td><td>Name: Remove From Current Selection<br/>ID: esri_layouts_removeFromSelectionButton<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_removeGridButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Remove<br/>ID: esri_layouts_removeGridButton</td></tr>
<tr><td></td><td>Name: Remove Guide<br/>ID: esri_layouts_removeGuide</td></tr>
<tr><td><span title="esri_layouts_removeLegendItemButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Remove<br/>ID: esri_layouts_removeLegendItemButton</td></tr>
<tr><td></td><td>Name: Remove Overlap<br/>ID: esri_layouts_removeOverlapShapes</td></tr>
<tr><td><span title="esri_layouts_removeTableFrameFieldButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Remove<br/>ID: esri_layouts_removeTableFrameFieldButton</td></tr>
<tr><td></td><td>Name: Create an empty map frame<br/>ID: esri_layouts_reshapeMapFrameSource_Empty<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td></td><td>Name: Create a new map<br/>ID: esri_layouts_reshapeMapFrameSource_New<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td></td><td>Name: Use selected map in project window<br/>ID: esri_layouts_reshapeMapFrameSource_Project<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td></td><td>Name: Show properties after sketching<br/>ID: esri_layouts_reshapeMapFrameSource_Properties<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_layouts_ReverseDirectionContextMenuItem"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingFlipLine32.png"></span></td><td>Name: Reverse Direction<br/>ID: esri_layouts_ReverseDirectionContextMenuItem</td></tr>
<tr><td><span title="esri_layouts_rotateLeft"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/RasterGeoRefRotateLeft16.png"></span></td><td>Name: Rotate Left 90°<br/>ID: esri_layouts_rotateLeft</td></tr>
<tr><td><span title="esri_layouts_rotateRight"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/RasterGeoRefRotateRight16.png"></span></td><td>Name: Rotate Right 90°<br/>ID: esri_layouts_rotateRight</td></tr>
<tr><td><span title="esri_layouts_saveAsDefaultLegendItem"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylesFolderOpenState32.png"></span></td><td>Name: Save As Default<br/>ID: esri_layouts_saveAsDefaultLegendItem</td></tr>
<tr><td><span title="esri_layouts_saveAsDefaultTableFrameField"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylesFolderOpenState32.png"></span></td><td>Name: Save As Default<br/>ID: esri_layouts_saveAsDefaultTableFrameField</td></tr>
<tr><td><span title="esri_layouts_saveAsStyle"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylesFolderOpenState32.png"></span></td><td>Name: Save to Style<br/>ID: esri_layouts_saveAsStyle</td></tr>
<tr><td><span title="esri_layouts_scaleBarStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_scaleBarStyleButton</td></tr>
<tr><td><span title="esri_layouts_selectAllButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectAll32.png"></span></td><td>Name: Select All<br/>ID: esri_layouts_selectAllButton</td></tr>
<tr><td><span title="esri_layouts_selectContext"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectTool32.png"></span></td><td>Name: Select<br/>ID: esri_layouts_selectContext<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td></td><td>Name: Select page from printer...<br/>ID: esri_layouts_selectPageFromPrinter</td></tr>
<tr><td><span title="esri_layouts_sendBackward"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Send_Backward32.png"></span></td><td>Name: Send Backward<br/>ID: esri_layouts_sendBackward</td></tr>
<tr><td><span title="esri_layouts_sendToBack"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Send_To_Back32.png"></span></td><td>Name: Send To Back<br/>ID: esri_layouts_sendToBack</td></tr>
<tr><td></td><td>Name: Set as Default<br/>ID: esri_layouts_setDefaultSymbol<br/>Condition: esri_layouts_singleElementSelectedCondition</td></tr>
<tr><td><span title="esri_layouts_shadowStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_shadowStyleButton</td></tr>
<tr><td><span title="esri_layouts_showBackgroundStyleDockPaneButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Background<br/>ID: esri_layouts_showBackgroundStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showBorderStyleDockPaneButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Border<br/>ID: esri_layouts_showBorderStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showElementDockPaneButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_layouts_showElementDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showElementDockPaneButtonForView"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Element<br/>ID: esri_layouts_showElementDockPaneButtonForView<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_layouts_showElevationGuideBarStyleDockPaneButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Elevation Guide Bar<br/>ID: esri_layouts_showElevationGuideBarStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showExtentIndicatorLeaderButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddLeader16.png"></span></td><td>Name: Show/Hide Leader<br/>ID: esri_layouts_showExtentIndicatorLeaderButton</td></tr>
<tr><td></td><td>Name: Guides<br/>ID: esri_layouts_showHideGuides</td></tr>
<tr><td></td><td>Name: Margins<br/>ID: esri_layouts_showHideMargins</td></tr>
<tr><td></td><td>Name: Rulers<br/>ID: esri_layouts_showHideRulers</td></tr>
<tr><td><span title="esri_layouts_showLeader"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddLeader16.png"></span></td><td>Name: Show/Hide Leader<br/>ID: esri_layouts_showLeader</td></tr>
<tr><td><span title="esri_layouts_showLineSymbolDockPaneButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Symbol<br/>ID: esri_layouts_showLineSymbolDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showMeterReferenceStyleDockPaneButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Meter Reference Guide<br/>ID: esri_layouts_showMeterReferenceStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showNorthArrowStyleDockPaneButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format North Arrow<br/>ID: esri_layouts_showNorthArrowStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showPointSymbolDockPaneButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Symbol<br/>ID: esri_layouts_showPointSymbolDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showPolygonSymbolDockPaneButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Symbol<br/>ID: esri_layouts_showPolygonSymbolDockPaneButton</td></tr>
<tr><td></td><td>Name: Proofing Options<br/>ID: esri_layouts_showProofingDialogButton</td></tr>
<tr><td><span title="esri_layouts_showScaleBarStyleDockPaneButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Scale Bar<br/>ID: esri_layouts_showScaleBarStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showShadowStyleDockPaneButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Shadow<br/>ID: esri_layouts_showShadowStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showSlopeGuideStyleDockPaneButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Slope Guide<br/>ID: esri_layouts_showSlopeGuideStyleDockPaneButton</td></tr>
<tr><td></td><td>Name: Check Spelling<br/>ID: esri_layouts_showSpellCheckPane</td></tr>
<tr><td><span title="esri_layouts_showTextSymbolDockPaneButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Text Symbol<br/>ID: esri_layouts_showTextSymbolDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showTopoNorthArrowStyleDockPaneButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format North Arrow<br/>ID: esri_layouts_showTopoNorthArrowStyleDockPaneButton</td></tr>
<tr><td></td><td>Name: Simulate Overprint<br/>ID: esri_layouts_simulateOverprint</td></tr>
<tr><td><span title="esri_layouts_slopeGuideStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_slopeGuideStyleButton</td></tr>
<tr><td><span title="esri_layouts_slopeGuideStyleDockPaneButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Slope Guide<br/>ID: esri_layouts_slopeGuideStyleDockPaneButton</td></tr>
<tr><td></td><td>Name: Subtract<br/>ID: esri_layouts_subtractShapes</td></tr>
<tr><td><span title="esri_layouts_tableOpenButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDBase32.png"></span></td><td>Name: Open<br/>ID: esri_layouts_tableOpenButton</td></tr>
<tr><td><span title="esri_layouts_textAndGraphicsPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_layouts_textAndGraphicsPropertiesButton</td></tr>
<tr><td><span title="esri_layouts_textColorSelectorButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ColorSelector32.png"></span></td><td>Name: More Colors...<br/>ID: esri_layouts_textColorSelectorButton</td></tr>
<tr><td><span title="esri_layouts_textStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_textStyleButton</td></tr>
<tr><td><span title="esri_layouts_textSymbolDecreaseSizeButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolDecreaseSize16.png"></span></td><td>Name: Shrink Font<br/>ID: esri_layouts_textSymbolDecreaseSizeButton</td></tr>
<tr><td><span title="esri_layouts_textSymbolIncreaseSizeButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolIncreaseSize16.png"></span></td><td>Name: Grow Font<br/>ID: esri_layouts_textSymbolIncreaseSizeButton</td></tr>
<tr><td><span title="esri_layouts_topoNorthArrowStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_topoNorthArrowStyleButton</td></tr>
<tr><td><span title="esri_layouts_ungroupSelectedElementsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementUnGroup16.png"></span></td><td>Name: Ungroup<br/>ID: esri_layouts_ungroupSelectedElementsButton</td></tr>
<tr><td></td><td>Name: Union<br/>ID: esri_layouts_unionShapes</td></tr>
<tr><td><span title="esri_mapping_mapContextMenu_ExportMap"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericExport32.png"></span></td><td>Name: Export To File...<br/>ID: esri_mapping_mapContextMenu_ExportMap</td></tr>
<tr><td></td><td>Name: Group<br/>ID: esri_reports_addGroupButton<br/>Condition: esri_reports_canAddGroupCondition</td></tr>
<tr><td></td><td>Name: Related Report<br/>ID: esri_reports_addRelatedReportButton<br/>Condition: esri_reports_addRelatedReportCondition</td></tr>
<tr><td></td><td>Name: New Related Report<br/>ID: esri_reports_addRelatedReportContextMenuButton<br/>Condition: esri_reports_addRelatedReportCondition</td></tr>
<tr><td><span title="esri_reports_addReportLayoutPageButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layout32.png"></span></td><td>Name: Layout<br/>ID: esri_reports_addReportLayoutPageButton<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td></td><td>Name: Add Page Above<br/>ID: esri_reports_addReportSupplementalPageAboveButton<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td></td><td>Name: Add Page Below<br/>ID: esri_reports_addReportSupplementalPageBelowButton<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td></td><td>Name: Supplemental Page<br/>ID: esri_reports_addReportSupplementalPageButton<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_clearSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutClearSelected32.png"></span></td><td>Name: Clear Selection<br/>ID: esri_reports_clearSelectionButton<br/>Condition: esri_layouts_selectedElementsCondition</td></tr>
<tr><td></td><td>Name: Custom page size...<br/>ID: esri_reports_customPageSizeButton</td></tr>
<tr><td></td><td>Name: Select page from printer...<br/>ID: esri_reports_customPageSizeFromPrinter</td></tr>
<tr><td></td><td>Name: Open and Edit Layout<br/>ID: esri_reports_editReportLayoutPageButton<br/>Condition: esri_reports_supplementalPageSectionActiveCondition</td></tr>
<tr><td><span title="esri_reports_importReportFile"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport32.png"></span></td><td>Name: Import<br/>ID: esri_reports_importReportFile</td></tr>
<tr><td><span title="esri_reports_layoutPage_LayoutProperties"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_reports_layoutPage_LayoutProperties<br/>Condition: esri_reports_supplementalPageSectionActiveCondition</td></tr>
<tr><td><span title="esri_reports_moveReportSectionElementDownButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueDownArrowLongTail32.png"></span></td><td>Name: Move Section Down<br/>ID: esri_reports_moveReportSectionElementDownButton<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_moveReportSectionElementUpButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueUpArrowLongTail32.png"></span></td><td>Name: Move Section Up<br/>ID: esri_reports_moveReportSectionElementUpButton<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_navigateContext"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNavigateTool32.png"></span></td><td>Name: Navigate<br/>ID: esri_reports_navigateContext<br/>Condition: esri_layouts_condition</td></tr>
<tr><td></td><td>Name: New Report<br/>ID: esri_reports_newLayerReport</td></tr>
<tr><td><span title="esri_reports_pageZoomFullButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomWholePage16.png"></span></td><td>Name: Zoom to Page<br/>ID: esri_reports_pageZoomFullButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_reports_projectContainer_importReportFile"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport16.png"></span></td><td>Name: Import Report<br/>ID: esri_reports_projectContainer_importReportFile</td></tr>
<tr><td></td><td>Name: New Report<br/>ID: esri_reports_projectContainer_NewReport</td></tr>
<tr><td></td><td>Name: Open<br/>ID: esri_reports_projectItem_OpenReportView</td></tr>
<tr><td><span title="esri_reports_projectItem_RemoveReport"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Delete<br/>ID: esri_reports_projectItem_RemoveReport</td></tr>
<tr><td><span title="esri_reports_projectItem_ReportProperties"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_reports_projectItem_ReportProperties</td></tr>
<tr><td><span title="esri_reports_removeGroupButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Remove group<br/>ID: esri_reports_removeGroupButton</td></tr>
<tr><td><span title="esri_reports_removeRelatedReportButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Remove Related Report<br/>ID: esri_reports_removeRelatedReportButton</td></tr>
<tr><td><span title="esri_reports_removeReportSupplementalPageButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Remove Page<br/>ID: esri_reports_removeReportSupplementalPageButton<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td></td><td>Name: Replace Page<br/>ID: esri_reports_replaceReportLayoutPageButton<br/>Condition: esri_reports_supplementalPageSectionActiveCondition</td></tr>
<tr><td><span title="esri_reports_reportPageSetupPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_reports_reportPageSetupPropertiesButton<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_reportPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_reports_reportPropertiesButton<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_reportRelatePropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_reports_reportRelatePropertiesButton<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_reportSectionPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_reports_reportSectionPropertiesButton<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_selectAllButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectAll32.png"></span></td><td>Name: Select All<br/>ID: esri_reports_selectAllButton<br/>Condition: esri_reports_reportSectionActiveCondition</td></tr>
<tr><td><span title="esri_reports_showElementDockPaneButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_reports_showElementDockPaneButton</td></tr>
<tr><td><span title="esri_reports_zoomToActiveSection"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementsZoomToSelected16.png"></span></td><td>Name: Zoom To Section<br/>ID: esri_reports_zoomToActiveSection<br/>Condition: esri_reports_reportSectionActiveCondition</td></tr>
</table>

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Fitting Strategy<br/>ID: esri_layouts_fittingStrategyComboBox</td></tr>
<tr><td>Name: Label Position<br/>ID: esri_layouts_labelPosition</td></tr>
<tr><td>Name: Frequency<br/>ID: esri_layouts_marksFrequencyComboBox</td></tr>
<tr><td>Name: Position<br/>ID: esri_layouts_marksPositionComboBox</td></tr>
<tr><td>Name: Type<br/>ID: esri_layouts_northTypeComboBox</td></tr>
<tr><td>Name: Frequency<br/>ID: esri_layouts_numbersFrequencyComboBox</td></tr>
<tr><td>Name: Position<br/>ID: esri_layouts_numbersPositionComboBox</td></tr>
<tr><td>Name: Element Part<br/>ID: esri_layouts_subElementComboBox</td></tr>
<tr><td>Name: Size<br/>ID: esri_layouts_symbolSizeComboBox</td></tr>
<tr><td>Name: Width<br/>ID: esri_layouts_symbolWidthComboBox</td></tr>
<tr><td>Name: Font Size<br/>ID: esri_layouts_textSymbolFontSizeComboBox</td></tr>
<tr><td>Name: Font Style<br/>ID: esri_layouts_textSymbolStyleComboBox</td></tr>
<tr><td>Name: Units<br/>ID: esri_layouts_unitsComboBox</td></tr>
</table>

<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Show one division before zero<br/>ID: esri_layouts_divisionsBeforeZero</td></tr>
<tr><td>Name: Fixed frame<br/>ID: esri_layouts_fixedFrame</td></tr>
<tr><td>Name: Use fractional characters<br/>ID: esri_layouts_numbersFractionalCharecter</td></tr>
<tr><td>Name: Guides<br/>ID: esri_layouts_showHideGuidesCheck</td></tr>
<tr><td>Name: Margins<br/>ID: esri_layouts_showHideMarginsCheck</td></tr>
<tr><td>Name: Rulers<br/>ID: esri_layouts_showHideRulersCheck</td></tr>
<tr><td>Name: Keep In Single Column<br/>ID: esri_layouts_toggleLegendItemKeepTogether</td></tr>
<tr><td>Name: New Column<br/>ID: esri_layouts_toggleLegendItemNewColumn</td></tr>
</table>

<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Fill<br/>ID: esri_layouts_disabledColorGallery</td></tr>
<tr><td>Name: High Band<br/>ID: esri_layouts_elevationGuideBarHighColorGallery</td></tr>
<tr><td>Name: Highest Band<br/>ID: esri_layouts_elevationGuideBarHighestColorGallery</td></tr>
<tr><td>Name: Low Band<br/>ID: esri_layouts_elevationGuideBarLowColorGallery</td></tr>
<tr><td>Name: Medium Band<br/>ID: esri_layouts_elevationGuideBarMediumColorGallery</td></tr>
<tr><td>Name: Fill<br/>ID: esri_layouts_fillColorGallery</td></tr>
<tr><td>Name: Stroke<br/>ID: esri_layouts_lineColorGallery</td></tr>
<tr><td>Name: Color<br/>ID: esri_layouts_meterReferenceColorGallery</td></tr>
<tr><td>Name: Size & Position<br/>ID: esri_layouts_sizeAndPositionControl<br/>Condition: esri_layouts_selectedElementsNotPartsCondition</td></tr>
<tr><td>Name: Color<br/>ID: esri_layouts_textColorGallery</td></tr>
<tr><td>Name: Font<br/>ID: esri_layouts_textSymbolFontControl</td></tr>
<tr><td>Name: Horizontal Alignment<br/>ID: esri_layouts_textSymbolHorizontalAlignmentControl</td></tr>
<tr><td>Name: Font Settings<br/>ID: esri_layouts_textSymbolVariableFontSettings</td></tr>
<tr><td>Name: Design Color<br/>ID: esri_reports_colorControl</td></tr>
<tr><td>Name: Design Exclusion<br/>ID: esri_reports_exclusionControl</td></tr>
<tr><td>Name: Design General<br/>ID: esri_reports_generalControl</td></tr>
<tr><td>Name: Design Size<br/>ID: esri_reports_sizeControl</td></tr>
</table>

<h3><a id="dynamicmenu">dynamicMenu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Add Field<br/>ID: esri_layouts_addFieldToTableMenu<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_reshapeMapFrameSource_Existing"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectOpenState16.png"></span></td><td>Name: Use existing map<br/>ID: esri_layouts_reshapeMapFrameSource_Existing<br/>Condition: esri_layouts_layoutPane</td></tr>
</table>

<h3><a id="editbox">editBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Division Value<br/>ID: esri_layouts_divisionsEditBox</td></tr>
<tr><td>Name: Label<br/>ID: esri_layouts_label</td></tr>
<tr><td>Name: Calculated Angle<br/>ID: esri_layouts_northCalculatedAngleEditBox</td></tr>
<tr><td>Name: Calibration Angle<br/>ID: esri_layouts_northCalibrationAngleEditBox</td></tr>
</table>

<h3><a id="labelcontrol">labelControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No labelControl declared.</p>
<h3><a id="spinner">spinner</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name:     Divisions<br/>ID: esri_layouts_numDivisionsSpinner</td></tr>
<tr><td>Name:     Subdivisions<br/>ID: esri_layouts_numSubDivisionsSpinner</td></tr>
</table>

<h3><a id="tool">tool</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_layouts_editVerticesTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditVertices32.png"></span></td><td>Name: Edit Vertices<br/>ID: esri_layouts_editVerticesTool</td></tr>
<tr><td><span title="esri_layouts_inlineEditTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectTool32.png"></span></td><td>Name: Inline Edit<br/>ID: esri_layouts_inlineEditTool<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_newBezierCurveTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCurve32.png"></span></td><td>Name: Curve<br/>ID: esri_layouts_newBezierCurveTool</td></tr>
<tr><td><span title="esri_layouts_newChartFrameTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/New_Chart32.png"></span></td><td>Name: Chart Frame<br/>ID: esri_layouts_newChartFrameTool</td></tr>
<tr><td><span title="esri_layouts_newCircleParagraphTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCircleText32.png"></span></td><td>Name: Circle Text<br/>ID: esri_layouts_newCircleParagraphTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newCircleTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCircle32.png"></span></td><td>Name: Circle<br/>ID: esri_layouts_newCircleTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td></td><td>Name: Elevation Guide Bar<br/>ID: esri_layouts_newElevationGuideBarTool</td></tr>
<tr><td><span title="esri_layouts_newEllipseParagraphTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementEllipseText32.png"></span></td><td>Name: Ellipse Text<br/>ID: esri_layouts_newEllipseParagraphTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newEllipseTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementEllipse32.png"></span></td><td>Name: Ellipse<br/>ID: esri_layouts_newEllipseTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td></td><td>Name: ICM Meter Reference Guide<br/>ID: esri_layouts_newICMMeterReferenceGuideTool</td></tr>
<tr><td></td><td>Name: JOG Meter Reference Guide<br/>ID: esri_layouts_newJOGMeterReferenceGuideTool</td></tr>
<tr><td><span title="esri_layouts_newLassoTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementLasso32.png"></span></td><td>Name: Lasso<br/>ID: esri_layouts_newLassoTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newLegendTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Legend32.png"></span></td><td>Name: Legend<br/>ID: esri_layouts_newLegendTool<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_newLineTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementLine32.png"></span></td><td>Name: Line<br/>ID: esri_layouts_newLineTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td></td><td>Name: Circle<br/>ID: esri_layouts_newMapFrameCircleTool<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td></td><td>Name: Ellipse<br/>ID: esri_layouts_newMapFrameEllipseTool<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td></td><td>Name: Lasso<br/>ID: esri_layouts_newMapFrameLassoTool<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td></td><td>Name: Polygon<br/>ID: esri_layouts_newMapFramePolygonTool<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td></td><td>Name: Rectangle<br/>ID: esri_layouts_newMapFrameRectangleTool<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td><span title="esri_layouts_newNorthArrowTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/NorthArrow32.png"></span></td><td>Name: North Arrow<br/>ID: esri_layouts_newNorthArrowTool<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td><span title="esri_layouts_newOpenLassoTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementFreehand32.png"></span></td><td>Name: Freehand<br/>ID: esri_layouts_newOpenLassoTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newPictureTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Picture32.png"></span></td><td>Name: Picture<br/>ID: esri_layouts_newPictureTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newPointTextTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementText32.png"></span></td><td>Name: Straight Text<br/>ID: esri_layouts_newPointTextTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newPointTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementMarker32.png"></span></td><td>Name: Point<br/>ID: esri_layouts_newPointTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newPolygonParagraphTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementPolygonText32.png"></span></td><td>Name: Polygon Text<br/>ID: esri_layouts_newPolygonParagraphTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newPolygonTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementPolygon32.png"></span></td><td>Name: Polygon<br/>ID: esri_layouts_newPolygonTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td></td><td>Name: Additional Surrounds<br/>ID: esri_layouts_newProductionToolPlaceHolder</td></tr>
<tr><td></td><td>Name: Terrain Obstacle Profile<br/>ID: esri_layouts_newProfileFrameTool</td></tr>
<tr><td><span title="esri_layouts_newRectangleParagraphTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRectangleText32.png"></span></td><td>Name: Rectangle Text<br/>ID: esri_layouts_newRectangleParagraphTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newRectangleTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRectangle32.png"></span></td><td>Name: Rectangle<br/>ID: esri_layouts_newRectangleTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newScaleBarTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ScaleBar32.png"></span></td><td>Name: Scale Bar<br/>ID: esri_layouts_newScaleBarTool<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td></td><td>Name: Slope Guide<br/>ID: esri_layouts_newSlopeGuideTool</td></tr>
<tr><td><span title="esri_layouts_newSplinedTextTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementSplinedText32.png"></span></td><td>Name: Curved Text<br/>ID: esri_layouts_newSplinedTextTool</td></tr>
<tr><td><span title="esri_layouts_newTableFrameTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpen32.png"></span></td><td>Name: Table Frame<br/>ID: esri_layouts_newTableFrameTool</td></tr>
<tr><td></td><td>Name: TLM Meter Reference Guide<br/>ID: esri_layouts_newTLMMeterReferenceGuideTool</td></tr>
<tr><td></td><td>Name: U.S. National Grid Reference Box<br/>ID: esri_layouts_newUSNGMeterReferenceGuideTool</td></tr>
<tr><td><span title="esri_layouts_pageNavigateTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNavigateTool32.png"></span></td><td>Name: Navigate<br/>ID: esri_layouts_pageNavigateTool</td></tr>
<tr><td><span title="esri_layouts_pagePanTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutPanTool16.png"></span></td><td>Name: Pan<br/>ID: esri_layouts_pagePanTool<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_layouts_reshapeMapFrameCircleTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ReshapeMapFrameCircle32.png"></span></td><td>Name: Circle<br/>ID: esri_layouts_reshapeMapFrameCircleTool<br/>Condition: esri_layouts_mapFrameDesignCondition</td></tr>
<tr><td><span title="esri_layouts_reshapeMapFrameEllipseTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ReshapeMapFrameEllipse32.png"></span></td><td>Name: Ellipse<br/>ID: esri_layouts_reshapeMapFrameEllipseTool<br/>Condition: esri_layouts_mapFrameDesignCondition</td></tr>
<tr><td></td><td>Name: Lasso<br/>ID: esri_layouts_reshapeMapFrameLassoTool<br/>Condition: esri_layouts_mapFrameDesignCondition</td></tr>
<tr><td></td><td>Name: Polygon<br/>ID: esri_layouts_reshapeMapFramePolygonTool<br/>Condition: esri_layouts_mapFrameDesignCondition</td></tr>
<tr><td><span title="esri_layouts_reshapeMapFrameRectangleTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ReshapeMapFrameRectangle32.png"></span></td><td>Name: Rectangle<br/>ID: esri_layouts_reshapeMapFrameRectangleTool<br/>Condition: esri_layouts_mapFrameDesignCondition</td></tr>
<tr><td><span title="esri_layouts_selectByCircleTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectCircleTool32.png"></span></td><td>Name: Circle<br/>ID: esri_layouts_selectByCircleTool<br/>Condition: esri_layouts_elementsSourceCondition</td></tr>
<tr><td><span title="esri_layouts_selectByLassoTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectLassoTool32.png"></span></td><td>Name: Lasso<br/>ID: esri_layouts_selectByLassoTool<br/>Condition: esri_layouts_elementsSourceCondition</td></tr>
<tr><td><span title="esri_layouts_selectByLineTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectLineTool32.png"></span></td><td>Name: Line<br/>ID: esri_layouts_selectByLineTool<br/>Condition: esri_layouts_elementsSourceCondition</td></tr>
<tr><td><span title="esri_layouts_selectByPolygonTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectPolygonTool32.png"></span></td><td>Name: Polygon<br/>ID: esri_layouts_selectByPolygonTool<br/>Condition: esri_layouts_elementsSourceCondition</td></tr>
<tr><td><span title="esri_layouts_selectByRectangleTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectTool32.png"></span></td><td>Name: Rectangle<br/>ID: esri_layouts_selectByRectangleTool<br/>Condition: esri_layouts_elementsSourceCondition</td></tr>
<tr><td></td><td>Name: Mean<br/>ID: esri_reports_addAvgStatisticTool<br/>Condition: esri_reports_canAddFieldStatisticElementCondition</td></tr>
<tr><td></td><td>Name: Count<br/>ID: esri_reports_addCountStatisticTool<br/>Condition: esri_reports_canAddFieldStatisticElementCondition</td></tr>
<tr><td></td><td>Name: Maximum<br/>ID: esri_reports_addMaxStatisticTool<br/>Condition: esri_reports_canAddFieldStatisticElementCondition</td></tr>
<tr><td></td><td>Name: Median<br/>ID: esri_reports_addMedianStatisticTool<br/>Condition: esri_reports_canAddFieldStatisticElementCondition</td></tr>
<tr><td></td><td>Name: Minimum<br/>ID: esri_reports_addMinStatisticTool<br/>Condition: esri_reports_canAddFieldStatisticElementCondition</td></tr>
<tr><td><span title="esri_reports_addStdDevStatisticTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StandardDeviation32.png"></span></td><td>Name: Standard Deviation<br/>ID: esri_reports_addStdDevStatisticTool<br/>Condition: esri_reports_canAddFieldStatisticElementCondition</td></tr>
<tr><td></td><td>Name: Sum<br/>ID: esri_reports_addSumStatisticTool<br/>Condition: esri_reports_canAddFieldStatisticElementCondition</td></tr>
<tr><td></td><td>Name: Attachments<br/>ID: esri_reports_newAttachmentTool<br/>Condition: esri_reports_detailsSectionActiveCondition</td></tr>
<tr><td><span title="esri_reports_newBezierCurveTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCurve32.png"></span></td><td>Name: Curve<br/>ID: esri_reports_newBezierCurveTool<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td><span title="esri_reports_newCircleTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCircle32.png"></span></td><td>Name: Circle<br/>ID: esri_reports_newCircleTool<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td></td><td>Name: Dynamic Picture<br/>ID: esri_reports_newDynamicPictureTool<br/>Condition: esri_reports_detailsSectionActiveCondition</td></tr>
<tr><td><span title="esri_reports_newEllipseTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementEllipse32.png"></span></td><td>Name: Ellipse<br/>ID: esri_reports_newEllipseTool<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td><span title="esri_reports_newFieldElementTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView32.png"></span></td><td>Name: Field<br/>ID: esri_reports_newFieldElementTool<br/>Condition: esri_reports_canAddFieldElementCondition</td></tr>
<tr><td><span title="esri_reports_newLassoTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementLasso32.png"></span></td><td>Name: Lasso<br/>ID: esri_reports_newLassoTool<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td><span title="esri_reports_newLineTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementLine32.png"></span></td><td>Name: Line<br/>ID: esri_reports_newLineTool<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td><span title="esri_reports_newOpenLassoTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementFreehand32.png"></span></td><td>Name: Freehand<br/>ID: esri_reports_newOpenLassoTool<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td><span title="esri_reports_newPictureTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Picture32.png"></span></td><td>Name: Picture<br/>ID: esri_reports_newPictureTool<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td><span title="esri_reports_newPointTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementMarker32.png"></span></td><td>Name: Point<br/>ID: esri_reports_newPointTool<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td><span title="esri_reports_newPolygonTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementPolygon32.png"></span></td><td>Name: Polygon<br/>ID: esri_reports_newPolygonTool<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td><span title="esri_reports_newRectangleParagraphTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRectangleText32.png"></span></td><td>Name: Rectangle Text<br/>ID: esri_reports_newRectangleParagraphTool<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td><span title="esri_reports_newRectangleTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRectangle32.png"></span></td><td>Name: Rectangle<br/>ID: esri_reports_newRectangleTool<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td><span title="esri_reports_newReportChartFrameTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/New_Chart32.png"></span></td><td>Name: Chart Frame<br/>ID: esri_reports_newReportChartFrameTool</td></tr>
</table>

<h2><a id="categories">categories</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_layouts_tocViews</td></tr>
<tr><td>ID: esri_reports_tocViews</td></tr>
</table>

<h2><a id="conditions">conditions</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_LayoutContainer</td></tr>
<tr><td>ID: esri_layouts_backgroundGroupCondition</td></tr>
<tr><td>ID: esri_layouts_borderGroupCondition</td></tr>
<tr><td>ID: esri_layouts_compositeDesignCondition</td></tr>
<tr><td>Name: All layout states<br/>ID: esri_layouts_condition</td></tr>
<tr><td>ID: esri_layouts_elementsSourceCondition</td></tr>
<tr><td>ID: esri_layouts_elementsTargetCondition</td></tr>
<tr><td>ID: esri_layouts_elevationGuideBarDesignCondition</td></tr>
<tr><td>ID: esri_layouts_layoutPaneCondition</td></tr>
<tr><td>ID: esri_layouts_lineGroupCondition</td></tr>
<tr><td>Name: A map is activated<br/>ID: esri_layouts_mapActivatedCondition</td></tr>
<tr><td>ID: esri_layouts_mapFrameDesignCondition</td></tr>
<tr><td>Name: Show map series contexutual tab.<br/>ID: esri_layouts_mapSeriesDesignCondition</td></tr>
<tr><td>ID: esri_layouts_meterReferenceDesignCondition</td></tr>
<tr><td>ID: esri_layouts_multiMapSurroundDesignCondition</td></tr>
<tr><td>ID: esri_layouts_northArrowDesignCondition</td></tr>
<tr><td>ID: esri_layouts_pointGroupCondition</td></tr>
<tr><td>ID: esri_layouts_polygonGroupCondition</td></tr>
<tr><td>ID: esri_layouts_scaleBarDesignCondition</td></tr>
<tr><td>Name: Elements or element parts are selected in the active element container.<br/>ID: esri_layouts_selectedElementOrPartsCondition</td></tr>
<tr><td>Name: Elements or element parts are selected in the active layout or report.<br/>ID: esri_layouts_selectedElementOrPartsNotMapGraphicsCondition</td></tr>
<tr><td>Name: Elements are selected in the active element container.<br/>ID: esri_layouts_selectedElementsCondition</td></tr>
<tr><td>Name: Elements are selected in the active layout view and FORMAT selection is set to the whole element not a part.<br/>ID: esri_layouts_selectedElementsNotPartsCondition</td></tr>
<tr><td>Name: Map surrounds are selected in the active layout view.<br/>ID: esri_layouts_selectedMapSurroundsCondition</td></tr>
<tr><td>ID: esri_layouts_shadowGroupCondition</td></tr>
<tr><td>Name: An element is selected.<br/>ID: esri_layouts_singleElementSelectedCondition</td></tr>
<tr><td>ID: esri_layouts_slopeGuideDesignCondition</td></tr>
<tr><td>ID: esri_layouts_subElementGroupCondition</td></tr>
<tr><td>ID: esri_ReportContainer</td></tr>
<tr><td>ID: esri_reports_addRelatedReportCondition</td></tr>
<tr><td>ID: esri_reports_canAddChartElementCondition</td></tr>
<tr><td>ID: esri_reports_canAddElementCondition</td></tr>
<tr><td>ID: esri_reports_canAddFieldElementCondition</td></tr>
<tr><td>ID: esri_reports_canAddFieldStatisticElementCondition</td></tr>
<tr><td>ID: esri_reports_canAddGroupCondition</td></tr>
<tr><td>ID: esri_reports_compositeFromatCondition</td></tr>
<tr><td>ID: esri_reports_detailsFormatCondition</td></tr>
<tr><td>ID: esri_reports_detailsSectionActiveCondition</td></tr>
<tr><td>ID: esri_reports_groupFooterFormatCondition</td></tr>
<tr><td>ID: esri_reports_groupHeaderFormatCondition</td></tr>
<tr><td>ID: esri_reports_pageFooterFormatCondition</td></tr>
<tr><td>ID: esri_reports_pageFooterHeaderFormatCondition</td></tr>
<tr><td>ID: esri_reports_pageHeaderFormatCondition</td></tr>
<tr><td>ID: esri_reports_reportFooterFormatCondition</td></tr>
<tr><td>ID: esri_reports_reportHeaderFormatCondition</td></tr>
<tr><td>ID: esri_reports_reportSectionActiveCondition</td></tr>
<tr><td>ID: esri_reports_reportSourceConnectedCondition</td></tr>
<tr><td>ID: esri_reports_showGeneralGroupFormatCondition</td></tr>
<tr><td>ID: esri_reports_supplementalPageSectionActiveCondition</td></tr>
</table>

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Element<br/>ID: esri_layouts_elementDockPane<br/>Condition: esri_layouts_elementsSourceCondition</td></tr>
<tr><td>Name: Export<br/>ID: esri_layouts_exportDockPane<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td>Name: Print Layout<br/>ID: esri_layouts_printDockPane<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td>Name: Check Spelling<br/>ID: esri_layouts_spellCheckDockPane<br/>Condition: esri_layouts_elementsSourceCondition</td></tr>
<tr><td>Name: Create New Report<br/>ID: esri_reports_reportsWizardDockPane</td></tr>
</table>

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Background<br/>ID: esri_layouts_backgroundStyleGalleryInLine</td></tr>
<tr><td></td><td>Name: Border<br/>ID: esri_layouts_borderStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_dynamicTextGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementDynamicText32.png"></span></td><td>Name: Dynamic Text<br/>ID: esri_layouts_dynamicTextGallery</td></tr>
<tr><td></td><td>Name: Elevation Guide Bar<br/>ID: esri_layouts_elevationGuideBarStyleGallery</td></tr>
<tr><td></td><td>Name: Elevation Guide Bar<br/>ID: esri_layouts_elevationGuideBarStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_gallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNew32.png"></span></td><td>Name: New Layout<br/>ID: esri_layouts_gallery<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_layouts_insertElementGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementPolygonText32.png"></span></td><td>Name: Insert graphic element.<br/>ID: esri_layouts_insertElementGallery</td></tr>
<tr><td></td><td>Name: Symbol<br/>ID: esri_layouts_lineStyleGallery</td></tr>
<tr><td></td><td>Name: Line<br/>ID: esri_layouts_lineStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_mapFrameSourceGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutFocusDataFrame16.png"></span></td><td>Name: Source<br/>ID: esri_layouts_mapFrameSourceGallery</td></tr>
<tr><td><span title="esri_layouts_mapSurroundMapFrameGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutFocusDataFrame16.png"></span></td><td>Name: Map Frame<br/>ID: esri_layouts_mapSurroundMapFrameGallery</td></tr>
<tr><td></td><td>Name: Meter Reference Guide<br/>ID: esri_layouts_meterReferenceStyleGallery</td></tr>
<tr><td></td><td>Name: Meter Reference Guide<br/>ID: esri_layouts_meterReferenceStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_newChartGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Generic_Chart32.png"></span></td><td>Name: Chart Frame<br/>ID: esri_layouts_newChartGallery<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td><span title="esri_layouts_newExtentIndicatorMapFrameGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Insert_Extent_Indicator16.png"></span></td><td>Name: Extent Indicator<br/>ID: esri_layouts_newExtentIndicatorMapFrameGallery</td></tr>
<tr><td><span title="esri_layouts_newMapFrameGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapFrameNew32.png"></span></td><td>Name: Map Frame<br/>ID: esri_layouts_newMapFrameGallery</td></tr>
<tr><td><span title="esri_layouts_newMapGridStyleGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GridsAndGraticulesCreate32.png"></span></td><td>Name: Grid<br/>ID: esri_layouts_newMapGridStyleGallery</td></tr>
<tr><td></td><td>Name: Additional Surrounds<br/>ID: esri_layouts_newProductionToolGallery</td></tr>
<tr><td><span title="esri_layouts_northArrowStyleGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/NorthArrow32.png"></span></td><td>Name: North Arrow<br/>ID: esri_layouts_northArrowStyleGallery</td></tr>
<tr><td></td><td>Name: North Arrow<br/>ID: esri_layouts_northArrowStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_pageOrientationGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutOrientation32.png"></span></td><td>Name: Orientation<br/>ID: esri_layouts_pageOrientationGallery</td></tr>
<tr><td><span title="esri_layouts_pageSizeGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSize16.png"></span></td><td>Name: Size<br/>ID: esri_layouts_pageSizeGallery</td></tr>
<tr><td></td><td>Name: Symbol<br/>ID: esri_layouts_pointStyleGallery</td></tr>
<tr><td></td><td>Name: Point<br/>ID: esri_layouts_pointStyleGalleryInLine</td></tr>
<tr><td></td><td>Name: Symbol<br/>ID: esri_layouts_polygonStyleGallery</td></tr>
<tr><td></td><td>Name: Polygon Symbol<br/>ID: esri_layouts_polygonStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_scaleBarStyleGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ScaleBar32.png"></span></td><td>Name: Scale Bar<br/>ID: esri_layouts_scaleBarStyleGallery</td></tr>
<tr><td></td><td>Name: Scale Bar<br/>ID: esri_layouts_scaleBarStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_seriesGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapSeries32.png"></span></td><td>ID: esri_layouts_seriesGallery</td></tr>
<tr><td></td><td>Name: Drop Shadow<br/>ID: esri_layouts_shadowStyleGalleryInLine</td></tr>
<tr><td></td><td>Name: Slope Guide<br/>ID: esri_layouts_slopeGuideStyleGalleryInLine</td></tr>
<tr><td></td><td>Name: Import Layout<br/>ID: esri_layouts_templateGallery<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: Symbol<br/>ID: esri_layouts_textStyleGallery</td></tr>
<tr><td></td><td>Name: Text<br/>ID: esri_layouts_textStyleGalleryInLine</td></tr>
<tr><td></td><td>Name: North Arrow<br/>ID: esri_layouts_topoNorthArrowStyleGalleryInLine</td></tr>
<tr><td><span title="esri_reports_dynamicTextGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementDynamicText32.png"></span></td><td>Name: Dynamic Text<br/>ID: esri_reports_dynamicTextGallery<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td><span title="esri_reports_newChartGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Generic_Chart32.png"></span></td><td>Name: Chart Frame<br/>ID: esri_reports_newChartGallery<br/>Condition: esri_reports_canAddChartElementCondition</td></tr>
<tr><td><span title="esri_reports_pageOrientationGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutOrientation32.png"></span></td><td>Name: Orientation<br/>ID: esri_reports_pageOrientationGallery</td></tr>
<tr><td><span title="esri_reports_pageSizeGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSize16.png"></span></td><td>Name: Size<br/>ID: esri_reports_pageSizeGallery</td></tr>
</table>

<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Map<br/>ID: esri_layouts_activatedMapGroup</td></tr>
<tr><td><span title="esri_layouts_arrangeGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlign32.png"></span></td><td>Name: Arrange<br/>ID: esri_layouts_arrangeGroup</td></tr>
<tr><td><span title="esri_layouts_backgroundFormatGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolSymbolTab16.png"></span></td><td>Name: Background<br/>ID: esri_layouts_backgroundFormatGroup<br/>Condition: esri_layouts_backgroundGroupCondition</td></tr>
<tr><td><span title="esri_layouts_borderFormatGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolSymbolTab16.png"></span></td><td>Name: Border<br/>ID: esri_layouts_borderFormatGroup<br/>Condition: esri_layouts_borderGroupCondition</td></tr>
<tr><td><span title="esri_layouts_clipboardGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td><td>Name: Clipboard<br/>ID: esri_layouts_clipboardGroup</td></tr>
<tr><td><span title="esri_layouts_editGraphicGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMarkBlueCircleOn32.png"></span></td><td>Name: Edit<br/>ID: esri_layouts_editGraphicGroup<br/>Condition: esri_layouts_selectedElementsNotPartsCondition</td></tr>
<tr><td><span title="esri_layouts_elevationGuideBarFormatGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_elevationGuideBarFormatGroup<br/>Condition: esri_layouts_elevationGuideBarCondition</td></tr>
<tr><td><span title="esri_layouts_insertGraphicGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Picture16.png"></span></td><td>Name: Graphics and Text<br/>ID: esri_layouts_insertGraphicGroup<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_insertMapFrameGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapFrameNew16.png"></span></td><td>Name: Map Frames<br/>ID: esri_layouts_insertMapFrameGroup<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_insertMapSurroundGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/NorthArrow16.png"></span></td><td>Name: Map Surrounds<br/>ID: esri_layouts_insertMapSurroundGroup<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_insertTextGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementText16.png"></span></td><td>Name: Text<br/>ID: esri_layouts_insertTextGroup</td></tr>
<tr><td><span title="esri_layouts_lineFormatGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_lineFormatGroup<br/>Condition: esri_layouts_lineGroupCondition</td></tr>
<tr><td><span title="esri_layouts_mapActivatedPageNavigateGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNavigateTool16.png"></span></td><td>Name: Navigate<br/>ID: esri_layouts_mapActivatedPageNavigateGroup</td></tr>
<tr><td><span title="esri_layouts_mapArrangeGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlign32.png"></span></td><td>Name: Arrange<br/>ID: esri_layouts_mapArrangeGroup</td></tr>
<tr><td><span title="esri_layouts_mapFrameGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Map16.png"></span></td><td>Name: Map<br/>ID: esri_layouts_mapFrameGroup</td></tr>
<tr><td><span title="esri_layouts_mapSurroundMapFrameGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapFrame32.png"></span></td><td>Name: Map Frame<br/>ID: esri_layouts_mapSurroundMapFrameGroup<br/>Condition: esri_layouts_compositeDesignCondition</td></tr>
<tr><td><span title="esri_layouts_meterReferenceFormatGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_meterReferenceFormatGroup<br/>Condition: esri_layouts_meterReferenceCondition</td></tr>
<tr><td></td><td>Name: Angle<br/>ID: esri_layouts_northArrowAngleGroup<br/>Condition: esri_layouts_northArrowDesignCondition</td></tr>
<tr><td><span title="esri_layouts_northArrowFormatGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_northArrowFormatGroup<br/>Condition: esri_layouts_northArrowCondition</td></tr>
<tr><td></td><td>Name: Overprint<br/>ID: esri_layouts_overprintGroup</td></tr>
<tr><td><span title="esri_layouts_pageDesignGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutPortrait16.png"></span></td><td>Name: Page Setup<br/>ID: esri_layouts_pageDesignGroup</td></tr>
<tr><td><span title="esri_layouts_pageNavigateGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNavigateTool16.png"></span></td><td>Name: Navigate<br/>ID: esri_layouts_pageNavigateGroup</td></tr>
<tr><td><span title="esri_layouts_pageShowGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Rulers16.png"></span></td><td>Name: Show<br/>ID: esri_layouts_pageShowGroup</td></tr>
<tr><td><span title="esri_layouts_pointFormatGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_pointFormatGroup<br/>Condition: esri_layouts_pointGroupCondition</td></tr>
<tr><td><span title="esri_layouts_polygonFormatGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_polygonFormatGroup<br/>Condition: esri_layouts_polygonGroupCondition</td></tr>
<tr><td><span title="esri_layouts_reviewGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMarkBlueCircleOn32.png"></span></td><td>Name: Review<br/>ID: esri_layouts_reviewGroup</td></tr>
<tr><td><span title="esri_layouts_scaleBarDivisionsGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ScaleBarDivisions16.png"></span></td><td>Name: Divisions<br/>ID: esri_layouts_scaleBarDivisionsGroup<br/>Condition: esri_layouts_scaleBarDesignCondition</td></tr>
<tr><td><span title="esri_layouts_scaleBarFormatGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_scaleBarFormatGroup<br/>Condition: esri_layouts_scaleBarCondition</td></tr>
<tr><td><span title="esri_layouts_scaleBarUnitsGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ScaleBarUnits16.png"></span></td><td>Name: Units<br/>ID: esri_layouts_scaleBarUnitsGroup<br/>Condition: esri_layouts_scaleBarDesignCondition</td></tr>
<tr><td><span title="esri_layouts_selectionGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectTool16.png"></span></td><td>Name: Elements<br/>ID: esri_layouts_selectionGroup</td></tr>
<tr><td><span title="esri_layouts_shadowFormatGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolSymbolTab16.png"></span></td><td>Name: Drop Shadow<br/>ID: esri_layouts_shadowFormatGroup<br/>Condition: esri_layouts_shadowGroupCondition</td></tr>
<tr><td><span title="esri_layouts_sizeAndPositionGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementSize16.png"></span></td><td>Name: Size & Position<br/>ID: esri_layouts_sizeAndPositionGroup<br/>Condition: esri_layouts_selectedElementsNotPartsCondition</td></tr>
<tr><td><span title="esri_layouts_slopeGuideFormatGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_slopeGuideFormatGroup<br/>Condition: esri_layouts_slopeGuideCondition</td></tr>
<tr><td><span title="esri_layouts_subElementGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/CurrentSelectionGroup16.png"></span></td><td>Name: Current Selection<br/>ID: esri_layouts_subElementGroup<br/>Condition: esri_layouts_subElementGroupCondition</td></tr>
<tr><td><span title="esri_layouts_textFormatGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolGroup16.png"></span></td><td>Name: Text Symbol<br/>ID: esri_layouts_textFormatGroup</td></tr>
<tr><td><span title="esri_layouts_thumbnailGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ItemThumbnailCreate16.png"></span></td><td>Name: Thumbnail<br/>ID: esri_layouts_thumbnailGroup<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_topoNorthArrowFormatGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_topoNorthArrowFormatGroup<br/>Condition: esri_layouts_topoNorthArrowCondition</td></tr>
<tr><td></td><td>Name: Project<br/>ID: esri_project_layout</td></tr>
<tr><td></td><td>Name: Project<br/>ID: esri_project_report</td></tr>
<tr><td><span title="esri_reports_colorGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EffectsTransparency16.png"></span></td><td>Name: Appearance<br/>ID: esri_reports_colorGroup<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td></td><td>Name: Exclusion<br/>ID: esri_reports_exclusionGroup<br/>Condition: esri_reports_pageFooterHeaderFormatCondition</td></tr>
<tr><td></td><td>Name: General<br/>ID: esri_reports_generalGroup<br/>Condition: esri_reports_showGeneralGroupFormatCondition</td></tr>
<tr><td><span title="esri_reports_insertDataGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView16.png"></span></td><td>Name: Data<br/>ID: esri_reports_insertDataGroup<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_insertGraphicGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Picture16.png"></span></td><td>Name: Graphics<br/>ID: esri_reports_insertGraphicGroup<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_insertTextGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementText16.png"></span></td><td>Name: Text<br/>ID: esri_reports_insertTextGroup<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_pageDesignGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutPortrait16.png"></span></td><td>Name: Page Setup<br/>ID: esri_reports_pageDesignGroup</td></tr>
<tr><td><span title="esri_reports_pageNavigateGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNavigateTool16.png"></span></td><td>Name: Navigate<br/>ID: esri_reports_pageNavigateGroup</td></tr>
<tr><td><span title="esri_reports_pageShowGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Rulers16.png"></span></td><td>Name: Show<br/>ID: esri_reports_pageShowGroup</td></tr>
<tr><td></td><td>Name: Report<br/>ID: esri_reports_reportGroup<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_selectionGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectTool16.png"></span></td><td>Name: Elements<br/>ID: esri_reports_selectionGroup</td></tr>
<tr><td></td><td>Name: Size<br/>ID: esri_reports_sizeGroup<br/>Condition: esri_reports_reportPane</td></tr>
</table>

<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Color Management<br/>ID: esri_layouts_colorManagementPage</td></tr>
<tr><td>Name: General<br/>ID: esri_layouts_layoutGeneralPage</td></tr>
<tr><td>Name: Page Setup<br/>ID: esri_layouts_layoutSetupPage</td></tr>
<tr><td>Name: View<br/>ID: esri_layouts_mapFrameViewPage</td></tr>
<tr><td>Name: View<br/>ID: esri_layouts_mapFrameViewPage</td></tr>
<tr><td>Name: Map Series<br/>ID: esri_layouts_mapSeriesPage</td></tr>
<tr><td>Name: Color Management<br/>ID: esri_reports_reportColorManagementPropPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_reports_reportDescriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_reports_reportDescriptionPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_reports_reportGeneralPage</td></tr>
<tr><td>Name: General<br/>ID: esri_reports_reportGeneralPage</td></tr>
<tr><td>Name: General<br/>ID: esri_reports_reportGeneralPage</td></tr>
<tr><td>Name: Grouping and Sorting<br/>ID: esri_reports_reportGroupSortPage</td></tr>
<tr><td>Name: Grouping and Sorting<br/>ID: esri_reports_reportGroupSortPage</td></tr>
<tr><td>Name: Page Setup<br/>ID: esri_reports_reportPageSetupPage</td></tr>
<tr><td>Name: Source<br/>ID: esri_reports_reportSourcePage</td></tr>
<tr><td>Name: Source<br/>ID: esri_reports_reportSourcePage</td></tr>
</table>

<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_layouts_alignMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlign32.png"></span></td><td>Name: Align<br/>ID: esri_layouts_alignMenu<br/>Condition: esri_layouts_selectedElementsNotPartsCondition</td></tr>
<tr><td></td><td>Name: Layout Menu<br/>ID: esri_layouts_categoryContextMenu</td></tr>
<tr><td></td><td>Name: Change Segment<br/>ID: esri_layouts_ChangeSegmentMenu</td></tr>
<tr><td></td><td>Name: Chart Frame Menu<br/>ID: esri_layouts_chartContextMenu</td></tr>
<tr><td><span title="esri_layouts_distributeMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementDistributeHorizontally32.png"></span></td><td>Name: Distribute<br/>ID: esri_layouts_distributeMenu<br/>Condition: esri_layouts_selectedElementsNotPartsCondition</td></tr>
<tr><td></td><td>Name: Element Menu<br/>ID: esri_layouts_elementContextMenu</td></tr>
<tr><td></td><td>Name: Element Menu<br/>ID: esri_layouts_elementPostCommonMenu</td></tr>
<tr><td></td><td>Name: Extent Indicator Menu<br/>ID: esri_layouts_extentIndicatorContextMenu</td></tr>
<tr><td></td><td>Name: Grid Menu<br/>ID: esri_layouts_gridContextMenu</td></tr>
<tr><td><span title="esri_layouts_GroupUngroupMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementGroup32.png"></span></td><td>Name: Group<br/>ID: esri_layouts_GroupUngroupMenu</td></tr>
<tr><td></td><td>Name: Guide<br/>ID: esri_layouts_guideContextMenu</td></tr>
<tr><td></td><td>Name: Layout Menu<br/>ID: esri_layouts_layoutContextMenu</td></tr>
<tr><td></td><td>Name: Element Menu<br/>ID: esri_layouts_layoutElementPreCommonMenu</td></tr>
<tr><td></td><td>Name: Legend Menu<br/>ID: esri_layouts_legendContextMenu</td></tr>
<tr><td></td><td>Name: Legend Item Menu<br/>ID: esri_layouts_legendItemContextMenu</td></tr>
<tr><td></td><td>Name: Element Menu<br/>ID: esri_layouts_mapElementPreCommonMenu</td></tr>
<tr><td></td><td>Name: Map Frame Menu<br/>ID: esri_layouts_mapFrameContextMenu</td></tr>
<tr><td></td><td>Name: Element Menu<br/>ID: esri_layouts_mapGraphicContextMenu</td></tr>
<tr><td></td><td>Name: Map Series Menu<br/>ID: esri_layouts_mapSeriesContextMenu</td></tr>
<tr><td></td><td>Name: Map Series Page Menu<br/>ID: esri_layouts_mapSeriesPageContextMenu</td></tr>
<tr><td></td><td>Name: Text Menu<br/>ID: esri_layouts_mapTextContextMenu</td></tr>
<tr><td></td><td>Name: Merge Shapes<br/>ID: esri_layouts_mergeShapesMenu<br/>Condition: esri_layouts_selectedElementsNotPartsCondition</td></tr>
<tr><td></td><td>Name: Nudge<br/>ID: esri_layouts_nudgeMenu<br/>Condition: esri_layouts_selectedElementsNotPartsCondition</td></tr>
<tr><td><span title="esri_layouts_orderMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Bring_To_Front32.png"></span></td><td>Name: Order<br/>ID: esri_layouts_orderMenu<br/>Condition: esri_layouts_selectedElementsNotPartsCondition</td></tr>
<tr><td></td><td>Name: New Layout<br/>ID: esri_layouts_projectContainer</td></tr>
<tr><td></td><td>Name: Layout Menu<br/>ID: esri_layouts_projectItem</td></tr>
<tr><td><span title="esri_layouts_rotateOrFlipMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRotateFlipHorizontal32.png"></span></td><td>Name: Rotate Or Flip<br/>ID: esri_layouts_rotateOrFlipMenu<br/>Condition: esri_layouts_selectedElementsNotPartsCondition</td></tr>
<tr><td></td><td>Name: Ruler<br/>ID: esri_layouts_rulerContextMenu</td></tr>
<tr><td></td><td>Name: Segment Sketch Context Menu<br/>ID: esri_layouts_SegmentSketchContextMenu</td></tr>
<tr><td></td><td>Name: Table Frame Menu<br/>ID: esri_layouts_tableFrameContextMenu</td></tr>
<tr><td></td><td>Name: Field Menu<br/>ID: esri_layouts_tableFrameFieldContextMenu</td></tr>
<tr><td></td><td>Name: Text Menu<br/>ID: esri_layouts_textElementCommonMenu</td></tr>
<tr><td></td><td>Name: Element Menu<br/>ID: esri_layouts_textElementContextMenu</td></tr>
<tr><td></td><td>Name: Vertex Sketch Context Menu<br/>ID: esri_layouts_VertexSketchContextMenu</td></tr>
<tr><td></td><td>Name: Layout Filter<br/>ID: esri_mapping_tocLayoutFilterMenu</td></tr>
<tr><td></td><td>ID: esri_report_reportElementInlineMenu</td></tr>
<tr><td></td><td>Name: Element Menu<br/>ID: esri_reports_elementBasicSubMenu</td></tr>
<tr><td></td><td>Name: Element Menu<br/>ID: esri_reports_elementContextMenu</td></tr>
<tr><td></td><td>Name: New Layout<br/>ID: esri_reports_projectContainerMenu</td></tr>
<tr><td></td><td>Name: Report Menu<br/>ID: esri_reports_projectItemMenu</td></tr>
<tr><td></td><td>ID: esri_reports_reportDetailsContextMenu</td></tr>
<tr><td></td><td>ID: esri_reports_reportFooterContextMenu</td></tr>
<tr><td></td><td>ID: esri_reports_reportGroupFooterContextMenu</td></tr>
<tr><td></td><td>ID: esri_reports_reportGroupHeaderContextMenu</td></tr>
<tr><td></td><td>ID: esri_reports_reportHeaderContextMenu</td></tr>
<tr><td></td><td>Name: Layout Page Menu<br/>ID: esri_reports_reportLayoutPageContextMenu</td></tr>
<tr><td></td><td>ID: esri_reports_reportPageFooterContextMenu</td></tr>
<tr><td></td><td>ID: esri_reports_reportPageHeaderContextMenu</td></tr>
<tr><td></td><td>Name: Related Reports Menu<br/>ID: esri_reports_reportRelateSectionContextMenu</td></tr>
<tr><td></td><td>Name: Reports Menu<br/>ID: esri_reports_reportsContextMenu</td></tr>
<tr><td></td><td>ID: esri_reports_reportSectionContextMenu</td></tr>
<tr><td></td><td>ID: esri_reports_textElementContextMenu</td></tr>
</table>

<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_layouts_SketchToolbar</td></tr>
</table>

<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Layout<br/>ID: esri_layouts</td></tr>
<tr><td>Name: Reports<br/>ID: esri_reports_module</td></tr>
</table>

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="buttonpalette">buttonPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No buttonPalette declared.</p>
<h3><a id="toolpalette">toolPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Create a line element in a layout<br/>ID: esri_layouts_newLineGraphicToolPalette</td></tr>
<tr><td>Name: Create a map frame in a layout<br/>ID: esri_layouts_newMapFrameToolPalette</td></tr>
<tr><td>Name: Create a graphic element in a layout<br/>ID: esri_layouts_newPolygonGraphicToolPalette</td></tr>
<tr><td>Name: Create a text element in a layout<br/>ID: esri_layouts_newTextToolPalette</td></tr>
<tr><td>Name: Reshape<br/>ID: esri_layouts_reshapeMapFrameToolPalette<br/>Condition: esri_layouts_mapFrameDesignCondition</td></tr>
<tr><td>Name: Select<br/>ID: esri_layouts_selectToolPalette</td></tr>
<tr><td>Name: Create a line element in a report<br/>ID: esri_reports_newLineGraphicToolPalette</td></tr>
<tr><td>Name: Create a graphic element in a report<br/>ID: esri_reports_newPolygonGraphicToolPalette</td></tr>
<tr><td>Name: Statistics<br/>ID: esri_reports_statisticToolPalette</td></tr>
</table>

<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_layouts_layoutPane"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layout16.png"></span></td><td>Name: Layout<br/>ID: esri_layouts_layoutPane</td></tr>
<tr><td></td><td>Name: Report<br/>ID: esri_reports_reportPane</td></tr>
</table>

<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Map Frame Properties<br/>ID: esri_layouts_MapFrameMultiPropertySheet</td></tr>
<tr><td>Name: Map Frame Properties<br/>ID: esri_layouts_mapFramePropertySheet</td></tr>
<tr><td>Name: Layout Properties<br/>ID: esri_layouts_propertySheet</td></tr>
<tr><td>Name: Report Document Properties<br/>ID: esri_reports_docPropertySheet</td></tr>
<tr><td>Name: Report Properties<br/>ID: esri_reports_propertySheet</td></tr>
<tr><td>Name: Report Relate Properties<br/>ID: esri_reports_relatePropertySheet</td></tr>
</table>

<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Bring Forward<br/>ID: esri_layouts_mapBringForward</td></tr>
<tr><td>Name: Send Backward<br/>ID: esri_layouts_mapSendBackward</td></tr>
<tr><td>Name: Define a map series on the layout<br/>ID: esri_layouts_mapSeriesSplitButton</td></tr>
<tr><td>Name: Add a chart frame to a layout.<br/>ID: esri_layouts_newChartSplitButton</td></tr>
<tr><td>Name: Add a north arrow to a layout.<br/>ID: esri_layouts_newNorthArrowSplitButton</td></tr>
<tr><td>Name: Add an additional map surround to a layout.<br/>ID: esri_layouts_newProductionSplitButton</td></tr>
<tr><td>Name: Add a scale bar to a layout.<br/>ID: esri_layouts_newScaleBarSplitButton</td></tr>
<tr><td>Name: Create a new report.<br/>ID: esri_reports_newReportSplitButton</td></tr>
</table>

<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_layouts_arrangeSubGroup</td></tr>
<tr><td>ID: esri_layouts_thumbnail_SubGroup</td></tr>
</table>

<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Activated Map Frame<br/>ID: esri_layouts_activatedMapTabGroup</td></tr>
<tr><td>Name: Layout<br/>ID: esri_layouts_layoutTabGroup</td></tr>
<tr><td>Name: Manage<br/>ID: esri_layouts_LayoutTabGroup</td></tr>
<tr><td>Name: Selection<br/>ID: esri_layouts_selectionTabGroup</td></tr>
<tr><td>Name: Manage<br/>ID: esri_reports_ReportTabGroup</td></tr>
<tr><td>Name: Report Section<br/>ID: esri_reports_selectedSectionTabGroup</td></tr>
</table>

<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Layout<br/>ID: esri_layouts_ActivateMapTab<br/>Condition: esri_layouts_mapActivatedCondition</td></tr>
<tr><td>Name: Design<br/>ID: esri_layouts_compositeDesignTab<br/>Condition: esri_layouts_compositeDesignCondition</td></tr>
<tr><td>Name: Format<br/>ID: esri_layouts_FormatTab<br/>Condition: esri_layouts_selectedElementOrPartsNotMapGraphicsCondition</td></tr>
<tr><td>Name: Layout<br/>ID: esri_layouts_homeTab<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td>Name: Layout<br/>ID: esri_layouts_LayoutContainer<br/>Condition: esri_LayoutContainer</td></tr>
<tr><td>Name: Format<br/>ID: esri_reports_compisiteFormatTab<br/>Condition: esri_reports_compositeFromatCondition</td></tr>
<tr><td>Name: Report<br/>ID: esri_reports_homeTab<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td>Name: Report<br/>ID: esri_reports_ReportContainer<br/>Condition: esri_ReportContainer</td></tr>
</table>

<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_layouts_textSymbolFontToolbar</td></tr>
</table>



Click this link to view [ArcGISLayout.daml](../blob/master/DAML/ArcGISLayout.daml.xml).
