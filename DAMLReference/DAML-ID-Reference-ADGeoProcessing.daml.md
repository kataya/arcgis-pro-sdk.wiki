```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          12/11/2020
ArcGIS Pro:    2.7
Visual Studio: 2017, 2019
```


Click this link to view [ADGeoProcessing.daml](../blob/master/DAML/ADGeoProcessing.daml.xml).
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

<tr><td></td><td>Name: Data Inspector<br/>ID: esri_datainterop_dataInspector<br/>Condition: esri_geoprocessing_DataInterop_installed</td></tr>
<tr><td><span title="esri_datainterop_newETLTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FMEgpTool16.png"></span></td><td>Name: Spatial ETL Tool<br/>ID: esri_datainterop_newETLTool</td></tr>
<tr><td><span title="esri_datainterop_startWorkbench"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FME_WB32.png"></span></td><td>Name: Workbench<br/>ID: esri_datainterop_startWorkbench<br/>Condition: esri_geoprocessing_DataInterop_installed</td></tr>
<tr><td><span title="esri_geoprocessing_Add_ModelTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingModel32.png"></span></td><td>Name: Model<br/>ID: esri_geoprocessing_Add_ModelTool</td></tr>
<tr><td><span title="esri_geoprocessing_Add_ScriptTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingScript32.png"></span></td><td>Name: Script<br/>ID: esri_geoprocessing_Add_ScriptTool</td></tr>
<tr><td><span title="esri_geoprocessing_Add_Toolset"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolset32.png"></span></td><td>Name: Toolset<br/>ID: esri_geoprocessing_Add_Toolset</td></tr>
<tr><td></td><td>Name: Add To Favorites<br/>ID: esri_geoprocessing_addToFavorities</td></tr>
<tr><td></td><td>Name: Add To Analysis Gallery<br/>ID: esri_geoprocessing_addToGallery</td></tr>
<tr><td><span title="esri_geoprocessing_addToHistoryFavorities"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FavoriteStar16.png"></span></td><td>Name: Add To History Favorites<br/>ID: esri_geoprocessing_addToHistoryFavorities</td></tr>
<tr><td></td><td>Name: Add To Model<br/>ID: esri_geoprocessing_addToModelBuilder</td></tr>
<tr><td><span title="esri_geoprocessing_addToolboxButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolBoxAdd32.png"></span></td><td>Name: Add Toolbox<br/>ID: esri_geoprocessing_addToolboxButton</td></tr>
<tr><td></td><td>Name: Batch<br/>ID: esri_geoprocessing_BatchTool</td></tr>
<tr><td></td><td>Name: Define Projection<br/>ID: esri_geoprocessing_cadDefineProjectionButton</td></tr>
<tr><td></td><td>Name: Check Syntax...<br/>ID: esri_geoprocessing_checkPythonToolboxSyntax</td></tr>
<tr><td></td><td>Name: Clear Run Log<br/>ID: esri_geoprocessing_ClearLogs</td></tr>
<tr><td></td><td>Name: Clear History<br/>ID: esri_geoprocessing_clearToolHistory</td></tr>
<tr><td></td><td>Name: Copy Python command<br/>ID: esri_geoprocessing_copy_snippetHistory</td></tr>
<tr><td></td><td>Name: Customize...<br/>ID: esri_geoprocessing_CustomizeGalleryButton</td></tr>
<tr><td></td><td>Name: Decrypt...<br/>ID: esri_geoprocessing_decryptPyt</td></tr>
<tr><td><span title="esri_geoprocessing_DeleteSchedule"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Delete Schedule<br/>ID: esri_geoprocessing_DeleteSchedule</td></tr>
<tr><td><span title="esri_geoprocessing_deleteTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Delete<br/>ID: esri_geoprocessing_deleteTool</td></tr>
<tr><td><span title="esri_geoprocessing_deleteToolbox"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Delete<br/>ID: esri_geoprocessing_deleteToolbox<br/>Condition: esri_projectItem_DefaultToolboxSelectedCondition</td></tr>
<tr><td><span title="esri_geoprocessing_deleteToolset"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Delete<br/>ID: esri_geoprocessing_deleteToolset</td></tr>
<tr><td><span title="esri_geoprocessing_editCopy"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td><td>Name: Copy<br/>ID: esri_geoprocessing_editCopy</td></tr>
<tr><td></td><td>Name: Edit<br/>ID: esri_geoprocessing_editPythonToolbox</td></tr>
<tr><td><span title="esri_geoprocessing_EditSchedule"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericPencil16.png"></span></td><td>Name: Edit Schedule<br/>ID: esri_geoprocessing_EditSchedule</td></tr>
<tr><td></td><td>Name: Edit<br/>ID: esri_geoprocessing_editTool</td></tr>
<tr><td><span title="esri_geoprocessing_editToolboxProperties"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_geoprocessing_editToolboxProperties</td></tr>
<tr><td><span title="esri_geoprocessing_editToolProperties"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_geoprocessing_editToolProperties</td></tr>
<tr><td></td><td>Name: Encrypt...<br/>ID: esri_geoprocessing_encryptPyt</td></tr>
<tr><td><span title="esri_geoprocessing_environmentsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingEnvironmentSettings32.png"></span></td><td>Name: Environments<br/>ID: esri_geoprocessing_environmentsButton</td></tr>
<tr><td><span title="esri_geoprocessing_exportDataButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ExportFeatures32.png"></span></td><td>Name: Export Features<br/>ID: esri_geoprocessing_exportDataButton</td></tr>
<tr><td><span title="esri_geoprocessing_helpCommand"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/HelpSystemBlue16.png"></span></td><td>Name: Help<br/>ID: esri_geoprocessing_helpCommand</td></tr>
<tr><td></td><td>Name: Clear Progress<br/>ID: esri_geoprocessing_HideMainProgressor</td></tr>
<tr><td><span title="esri_geoprocessing_importSymbologyButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerImportSymbology32.png"></span></td><td>Name: Import<br/>ID: esri_geoprocessing_importSymbologyButton<br/>Condition: esri_mapping_singleFeatureLayerSelectedCondition</td></tr>
<tr><td><span title="esri_geoprocessing_ItemUnpackOpenButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td><td>Name: Add To Project<br/>ID: esri_geoprocessing_ItemUnpackOpenButton</td></tr>
<tr><td></td><td>Name: Locate<br/>ID: esri_geoprocessing_locateTool</td></tr>
<tr><td><span title="esri_geoprocessing_makePythonScript"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingScript16.png"></span></td><td>Name: Save As Python Script<br/>ID: esri_geoprocessing_makePythonScript</td></tr>
<tr><td><span title="esri_geoprocessing_modelBuilderButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingModel32.png"></span></td><td>Name: ModelBuilder<br/>ID: esri_geoprocessing_modelBuilderButton</td></tr>
<tr><td><span title="esri_geoprocessing_newPythonToolboxButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolboxPythonNew32.png"></span></td><td>Name: New Python Toolbox<br/>ID: esri_geoprocessing_newPythonToolboxButton</td></tr>
<tr><td><span title="esri_geoprocessing_newSelectionLayerButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionLayerCreate32.png"></span></td><td>Name: New Selection Layer<br/>ID: esri_geoprocessing_newSelectionLayerButton</td></tr>
<tr><td><span title="esri_geoprocessing_newToolboxButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolboxNew32.png"></span></td><td>Name: New Toolbox<br/>ID: esri_geoprocessing_newToolboxButton</td></tr>
<tr><td><span title="esri_geoprocessing_newToolboxButtonNoDlg"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolboxNew32.png"></span></td><td>Name: New Toolbox<br/>ID: esri_geoprocessing_newToolboxButtonNoDlg</td></tr>
<tr><td></td><td>Name: Geoprocessing Options<br/>ID: esri_geoprocessing_openGPOptionsButton</td></tr>
<tr><td></td><td>Name: Open<br/>ID: esri_geoprocessing_openTool</td></tr>
<tr><td></td><td>Name: Open<br/>ID: esri_geoprocessing_openToolHistory</td></tr>
<tr><td><span title="esri_geoprocessing_pasteTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td><td>Name: Paste<br/>ID: esri_geoprocessing_pasteTool</td></tr>
<tr><td></td><td>Name: Pause Schedule<br/>ID: esri_geoprocessing_PauseSchedule</td></tr>
<tr><td></td><td>Name: Clear<br/>ID: esri_geoprocessing_ProjectItem_Tool_clear</td></tr>
<tr><td><span title="esri_geoprocessing_ProjectItem_Toolbox_remove"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td><td>Name: Remove<br/>ID: esri_geoprocessing_ProjectItem_Toolbox_remove<br/>Condition: esri_projectItem_DefaultToolboxSelectedCondition</td></tr>
<tr><td><span title="esri_geoprocessing_pythonButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingPythonWindowShow32.png"></span></td><td>Name: Python window<br/>ID: esri_geoprocessing_pythonButton</td></tr>
<tr><td><span title="esri_geoprocessing_rasterSelectByAttributeButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectByAttributes32.png"></span></td><td>Name: By Attributes<br/>ID: esri_geoprocessing_rasterSelectByAttributeButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_geoprocessing_removeErrorsFromToolHistory"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Remove Items With Errors<br/>ID: esri_geoprocessing_removeErrorsFromToolHistory</td></tr>
<tr><td><span title="esri_geoprocessing_removeFromFavorities"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Remove<br/>ID: esri_geoprocessing_removeFromFavorities</td></tr>
<tr><td><span title="esri_geoprocessing_removeFromGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Remove<br/>ID: esri_geoprocessing_removeFromGallery</td></tr>
<tr><td><span title="esri_geoprocessing_removefromHistoryFavorities"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FavoriteStarRemove16.png"></span></td><td>Name: Remove From History Favorites<br/>ID: esri_geoprocessing_removefromHistoryFavorities</td></tr>
<tr><td><span title="esri_geoprocessing_removeToolHistory"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Remove<br/>ID: esri_geoprocessing_removeToolHistory</td></tr>
<tr><td></td><td>Name: Run Now<br/>ID: esri_geoprocessing_runNow</td></tr>
<tr><td></td><td>Name: Run<br/>ID: esri_geoprocessing_runToolFromHistory</td></tr>
<tr><td></td><td>Name: 10.0 Toolbox...<br/>ID: esri_geoprocessing_saveAsToolbox100</td></tr>
<tr><td></td><td>Name: 10.1/10.2 Toolbox...<br/>ID: esri_geoprocessing_saveAsToolbox102</td></tr>
<tr><td></td><td>Name: 10.3 Toolbox...<br/>ID: esri_geoprocessing_saveAsToolbox103</td></tr>
<tr><td></td><td>Name: 10.4 Toolbox...<br/>ID: esri_geoprocessing_saveAsToolbox104</td></tr>
<tr><td></td><td>Name: 10.5/10.6 Toolbox...<br/>ID: esri_geoprocessing_saveAsToolbox105</td></tr>
<tr><td><span title="esri_geoprocessing_selectByAttributeButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectByAttributes32.png"></span></td><td>Name: Select By Attributes<br/>ID: esri_geoprocessing_selectByAttributeButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_geoprocessing_selectByAttributeTableButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectByAttributes32.png"></span></td><td>Name: Select By Attributes<br/>ID: esri_geoprocessing_selectByAttributeTableButton</td></tr>
<tr><td><span title="esri_geoprocessing_selectByLocationButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectByLocation32.png"></span></td><td>Name: Select By Location<br/>ID: esri_geoprocessing_selectByLocationButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_geoprocessing_sendToPythonWindow"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingPythonWindowShow16.png"></span></td><td>Name: Send To Python window<br/>ID: esri_geoprocessing_sendToPythonWindow</td></tr>
<tr><td><span title="esri_geoprocessing_serviceInformation"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Text_File16.png"></span></td><td>Name: Service Information<br/>ID: esri_geoprocessing_serviceInformation</td></tr>
<tr><td></td><td>Name: View Details<br/>ID: esri_geoprocessing_showResult</td></tr>
<tr><td></td><td>Name: History<br/>ID: esri_geoprocessing_showToolHistory</td></tr>
<tr><td><span title="esri_geoprocessing_spatialJoinsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSpatialJoin32.png"></span></td><td>Name: Spatial Join<br/>ID: esri_geoprocessing_spatialJoinsButton<br/>Condition: esri_mapping_JoinsAndRelatesEnabledCondition</td></tr>
<tr><td><span title="esri_geoprocessing_tableAddFieldButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableAddField32.png"></span></td><td>Name: New<br/>ID: esri_geoprocessing_tableAddFieldButton</td></tr>
<tr><td><span title="esri_geoprocessing_tableAddGeometryAttributesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/CalculateGeometry32.png"></span></td><td>Name: New Geometry Attributes<br/>ID: esri_geoprocessing_tableAddGeometryAttributesButton</td></tr>
<tr><td><span title="esri_geoprocessing_tableAddJoinButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableJoinsAdd16.png"></span></td><td>Name: Add Join<br/>ID: esri_geoprocessing_tableAddJoinButton<br/>Condition: esri_mapping_JoinsAndRelatesEnabledCondition</td></tr>
<tr><td><span title="esri_geoprocessing_tableAddRelateButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableRelatesAdd16.png"></span></td><td>Name: Add Relate<br/>ID: esri_geoprocessing_tableAddRelateButton<br/>Condition: esri_mapping_JoinsAndRelatesEnabledCondition</td></tr>
<tr><td><span title="esri_geoprocessing_tableCalculateFieldButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableCalculateField32.png"></span></td><td>Name: Calculate Field<br/>ID: esri_geoprocessing_tableCalculateFieldButton</td></tr>
<tr><td><span title="esri_geoprocessing_tableDeleteFieldButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDeleteField32.png"></span></td><td>Name: Delete<br/>ID: esri_geoprocessing_tableDeleteFieldButton</td></tr>
<tr><td><span title="esri_geoprocessing_tableDisplayXYDataButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddXYEvent32.png"></span></td><td>Name: Display XY Data<br/>ID: esri_geoprocessing_tableDisplayXYDataButton<br/>Condition: esri_mapping_singleStandaloneTableSelectedCondition</td></tr>
<tr><td><span title="esri_geoprocessing_tableExportTableButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ExportTable32.png"></span></td><td>Name: Export Table<br/>ID: esri_geoprocessing_tableExportTableButton</td></tr>
<tr><td><span title="esri_geoprocessing_tableGeocodeAddresses"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocator16.png"></span></td><td>Name: Geocode Table<br/>ID: esri_geoprocessing_tableGeocodeAddresses</td></tr>
<tr><td><span title="esri_geoprocessing_tableRemoveAllJoinsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableJoinsRemove16.png"></span></td><td>Name: Remove All Joins<br/>ID: esri_geoprocessing_tableRemoveAllJoinsButton<br/>Condition: esri_mapping_JoinsAndRelatesEnabledCondition</td></tr>
<tr><td><span title="esri_geoprocessing_tableRemoveAllRelatesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableRelatesRemove16.png"></span></td><td>Name: Remove All Relates<br/>ID: esri_geoprocessing_tableRemoveAllRelatesButton<br/>Condition: esri_mapping_JoinsAndRelatesEnabledCondition</td></tr>
<tr><td><span title="esri_geoprocessing_tableRemoveJoinButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableJoinsRemove16.png"></span></td><td>Name: Remove Join<br/>ID: esri_geoprocessing_tableRemoveJoinButton<br/>Condition: esri_mapping_JoinsAndRelatesEnabledCondition</td></tr>
<tr><td><span title="esri_geoprocessing_tableRemoveRelateButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableRelatesRemove16.png"></span></td><td>Name: Remove Relate<br/>ID: esri_geoprocessing_tableRemoveRelateButton<br/>Condition: esri_mapping_JoinsAndRelatesEnabledCondition</td></tr>
<tr><td><span title="esri_geoprocessing_tableSummarizeButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSummary32.png"></span></td><td>Name: Summarize<br/>ID: esri_geoprocessing_tableSummarizeButton</td></tr>
<tr><td><span title="esri_geoprocessing_Toolbox_MakeDefaultButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericHome_B_32.png"></span></td><td>Name: Make Default<br/>ID: esri_geoprocessing_Toolbox_MakeDefaultButton<br/>Condition: esri_projectItem_DefaultToolboxSelectedCondition</td></tr>
<tr><td><span title="esri_geoprocessing_toolsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolbox32.png"></span></td><td>Name: Tools<br/>ID: esri_geoprocessing_toolsButton</td></tr>
<tr><td></td><td>Name: More Tools...<br/>ID: esri_geoprocessing_toolsButtonFromGallery</td></tr>
<tr><td><span title="esri_geoprocessing_toolsViewTabButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolbox32.png"></span></td><td>Name: Geoprocessing<br/>ID: esri_geoprocessing_toolsViewTabButton</td></tr>
<tr><td></td><td>Name: Resume Schedule<br/>ID: esri_geoprocessing_UnPauseSchedule</td></tr>
<tr><td></td><td>Name: Create Building Scene Layer<br/>ID: esri_mapping_CreateBuildingSceneLayerPackageButton</td></tr>
<tr><td></td><td>Name: Exploratory 3D Analysis<br/>ID: esri_mapping_startInteractiveAnalysisButton<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td><span title="esri_modelbuilder_AddSubGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderGroup32.png"></span></td><td>Name: Create Group<br/>ID: esri_modelbuilder_AddSubGroup<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Add To Display<br/>ID: esri_modelBuilder_addToDisplayOffButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelBuilder_addToDisplayOnButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark16.png"></span></td><td>Name: Add To Display<br/>ID: esri_modelBuilder_addToDisplayOnButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_autoLayoutButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAutoLayout32.png"></span></td><td>Name: Auto Layout<br/>ID: esri_modelbuilder_autoLayoutButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_autoLayoutDiagramButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAutoLayout32.png"></span></td><td>Name: Auto Layout Diagram<br/>ID: esri_modelbuilder_autoLayoutDiagramButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_AutoLayoutGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAutoLayout32.png"></span></td><td>Name: Auto Layout Group<br/>ID: esri_modelbuilder_AutoLayoutGroup<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Bezier<br/>ID: esri_modelbuilder_bezierLinkTypeButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_calculateValueButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAddModelOnlyTools32.png"></span></td><td>Name: Calculate Value<br/>ID: esri_modelbuilder_calculateValueButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Cascade<br/>ID: esri_modelbuilder_cascadeLinkTypeButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_collectValuesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAddModelOnlyTools32.png"></span></td><td>Name: Collect Values<br/>ID: esri_modelbuilder_collectValuesButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_copyElementButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td><td>Name: Copy<br/>ID: esri_modelbuilder_copyElementButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_copyElementsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy32.png"></span></td><td>Name: Copy<br/>ID: esri_modelbuilder_copyElementsButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_createElementLabelButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapRibbonLabeling32.png"></span></td><td>Name: Create Label<br/>ID: esri_modelbuilder_createElementLabelButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_createLabelButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapRibbonLabeling32.png"></span></td><td>Name: Create Label<br/>ID: esri_modelbuilder_createLabelButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_createModelLabelButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapRibbonLabeling32.png"></span></td><td>Name: Label<br/>ID: esri_modelbuilder_createModelLabelButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_createModelVariableButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderVariable32.png"></span></td><td>Name: Variable<br/>ID: esri_modelbuilder_createModelVariableButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_createVariableButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderVariable32.png"></span></td><td>Name: Create Variable...<br/>ID: esri_modelbuilder_createVariableButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_cutConnectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Remove<br/>ID: esri_modelbuilder_cutConnectionButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_cutElementButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut16.png"></span></td><td>Name: Cut<br/>ID: esri_modelbuilder_cutElementButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_cutElementsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut32.png"></span></td><td>Name: Cut<br/>ID: esri_modelbuilder_cutElementsButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_deleteIntermediateDataActualButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete Intermediate Data<br/>ID: esri_modelbuilder_deleteIntermediateDataActualButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Delete Intermediate Data<br/>ID: esri_modelBuilder_DeleteIntermediateDataOffButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelBuilder_DeleteIntermediateDataOnButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark16.png"></span></td><td>Name: Delete Intermediate Data<br/>ID: esri_modelBuilder_DeleteIntermediateDataOnButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_dissolveGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderUngroup32.png"></span></td><td>Name: UnGroup<br/>ID: esri_modelbuilder_dissolveGroup<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Edit...<br/>ID: esri_modelbuilder_editProcessToolButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelBuilder_editToolProperties"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_modelBuilder_editToolProperties</td></tr>
<tr><td></td><td>Name: Messages...<br/>ID: esri_modelbuilder_elementMessagesButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_environmentsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingEnvironmentSettings32.png"></span></td><td>Name: Environments<br/>ID: esri_modelbuilder_environmentsButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_exportFromModelButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingScript32.png"></span></td><td>Name: Export<br/>ID: esri_modelbuilder_exportFromModelButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_exportGroupToModel"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderNewModel32.png"></span></td><td>Name: Save as Model<br/>ID: esri_modelbuilder_exportGroupToModel<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_exportImageButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingModel32.png"></span></td><td>Name: Export To Graphic<br/>ID: esri_modelbuilder_exportImageButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Export Report<br/>ID: esri_modelbuilder_exportReportButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_exportScriptButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingScript32.png"></span></td><td>Name: Export To Python File<br/>ID: esri_modelbuilder_exportScriptButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_fitToWindowButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderFullExtent32.png"></span></td><td>Name: Fit To Window<br/>ID: esri_modelbuilder_fitToWindowButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_getFieldValueButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAddModelOnlyTools32.png"></span></td><td>Name: Get Field Value<br/>ID: esri_modelbuilder_getFieldValueButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_groupButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderGroup32.png"></span></td><td>Name: Group<br/>ID: esri_modelbuilder_groupButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Collapse All Groups<br/>ID: esri_modelbuilder_groupCollapseAll<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Expand All Groups<br/>ID: esri_modelbuilder_groupExpandAll<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: If Coordinate System Is<br/>ID: esri_modelbuilder_IfCoordinationSystemIsButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: If Data Exists<br/>ID: esri_modelbuilder_IfDataExistsButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: If Data Type Is<br/>ID: esri_modelbuilder_IfDataTypeIsButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: If Feature Type Is<br/>ID: esri_modelbuilder_IfFeatureTypeIsButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: If Field Exists<br/>ID: esri_modelbuilder_IfFieldExistsButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: If Field Value Is<br/>ID: esri_modelbuilder_IfFieldValueIsButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: If Row Count Is<br/>ID: esri_modelbuilder_IfRowCountIsButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: If Selection Exists<br/>ID: esri_modelbuilder_IfSelectionExistsButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: If Spatial Relationship Is<br/>ID: esri_modelbuilder_IfSpatialRelationshipExistsButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: If Value Is<br/>ID: esri_modelbuilder_IfValueIsButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_iterateConditionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td><td>Name: While<br/>ID: esri_modelbuilder_iterateConditionButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_iterateCountButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td><td>Name: For<br/>ID: esri_modelbuilder_iterateCountButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_iterateDatasetsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td><td>Name: Iterate Datasets<br/>ID: esri_modelbuilder_iterateDatasetsButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_iterateFeatureClassesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td><td>Name: Iterate Feature Classes<br/>ID: esri_modelbuilder_iterateFeatureClassesButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_iterateFeatureSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td><td>Name: Iterate Feature Selection<br/>ID: esri_modelbuilder_iterateFeatureSelectionButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_IterateFieldsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td><td>Name: Iterate Fields<br/>ID: esri_modelbuilder_IterateFieldsButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_iterateFieldValuesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td><td>Name: Iterate Field Value<br/>ID: esri_modelbuilder_iterateFieldValuesButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_iterateFilesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td><td>Name: Iterate Files<br/>ID: esri_modelbuilder_iterateFilesButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_iterateLayersButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td><td>Name: Iterate Layers<br/>ID: esri_modelbuilder_iterateLayersButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_iterateMultivalueButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td><td>Name: Iterate Multivalue<br/>ID: esri_modelbuilder_iterateMultivalueButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_iterateRastersButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td><td>Name: Iterate Rasters<br/>ID: esri_modelbuilder_iterateRastersButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_iterateRowSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td><td>Name: Iterate Row Selection<br/>ID: esri_modelbuilder_iterateRowSelectionButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_iterateTablesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td><td>Name: Iterate Tables<br/>ID: esri_modelbuilder_iterateTablesButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_iterateWorkspacesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td><td>Name: Iterate Workspaces<br/>ID: esri_modelbuilder_iterateWorkspacesButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_labelTextBoldButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolBold16.png"></span></td><td>Name: Bold<br/>ID: esri_modelbuilder_labelTextBoldButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_labelTextCenterJustification"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolTextAlignHorizontalCenter16.png"></span></td><td>Name: Center<br/>ID: esri_modelbuilder_labelTextCenterJustification<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_labelTextDecreaseSizeButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolDecreaseSize16.png"></span></td><td>Name: Shrink Font<br/>ID: esri_modelbuilder_labelTextDecreaseSizeButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_labelTextILeftJustification"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolTextAlignLeft16.png"></span></td><td>Name: Left<br/>ID: esri_modelbuilder_labelTextILeftJustification<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_labelTextIncreaseSizeButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolIncreaseSize16.png"></span></td><td>Name: Grow Font<br/>ID: esri_modelbuilder_labelTextIncreaseSizeButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_labelTextItalicButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolItalic16.png"></span></td><td>Name: Italics<br/>ID: esri_modelbuilder_labelTextItalicButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_labelTextRightJustification"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolTextAlignRight16.png"></span></td><td>Name: Right<br/>ID: esri_modelbuilder_labelTextRightJustification<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_labelTextUnderlineButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolUnderline16.png"></span></td><td>Name: Underline<br/>ID: esri_modelbuilder_labelTextUnderlineButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_lockButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLockNoColor16.png"></span></td><td>Name: Lock<br/>ID: esri_modelbuilder_lockButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_mergeBranchButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAddMergeBranch32.png"></span></td><td>Name: Merge Branch<br/>ID: esri_modelbuilder_mergeBranchButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_NewModelButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderNewModel32.png"></span></td><td>Name: New<br/>ID: esri_modelbuilder_NewModelButton</td></tr>
<tr><td><span title="esri_modelbuilder_nextExtentButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueRightArrowLongTail16.png"></span></td><td>Name: Next<br/>ID: esri_modelbuilder_nextExtentButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Open...<br/>ID: esri_modelbuilder_openElementButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_panButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PanTool_B_16.png"></span></td><td>Name: Pan<br/>ID: esri_modelbuilder_panButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_parameterOffButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark16.png"></span></td><td>Name: Parameter<br/>ID: esri_modelbuilder_parameterOffButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Parameter<br/>ID: esri_modelbuilder_parameterOnButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_parsePathExtButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAddModelOnlyTools32.png"></span></td><td>Name: Parse Path<br/>ID: esri_modelbuilder_parsePathExtButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_pasteElementsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td><td>Name: Paste<br/>ID: esri_modelbuilder_pasteElementsButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Polyline<br/>ID: esri_modelbuilder_polylineLinkTypeButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_prevExtentButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueLeftArrowLongTail16.png"></span></td><td>Name: Previous<br/>ID: esri_modelbuilder_prevExtentButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Rename<br/>ID: esri_modelbuilder_renameElementButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Rename<br/>ID: esri_modelbuilder_renameGroup<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Report<br/>ID: esri_modelbuilder_reportViewButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Route Group Links<br/>ID: esri_modelbuilder_RouteAllGroupLinksButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Route All Links<br/>ID: esri_modelbuilder_RouteAllLinksButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Route Link(s)<br/>ID: esri_modelbuilder_RouteSelectedLinksButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_runModelButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRun32.png"></span></td><td>Name: Run<br/>ID: esri_modelbuilder_runModelButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_runProcessButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRun32.png"></span></td><td>Name: Run<br/>ID: esri_modelbuilder_runProcessButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_saveAsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td><td>Name: Save As<br/>ID: esri_modelbuilder_saveAsButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_saveButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericSave32.png"></span></td><td>Name: Save<br/>ID: esri_modelbuilder_saveButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_selectAllButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectAll16.png"></span></td><td>Name: Select All<br/>ID: esri_modelbuilder_selectAllButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_selectAllGroupButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectAll16.png"></span></td><td>Name: Select All<br/>ID: esri_modelbuilder_selectAllGroupButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_selectButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderSelect16.png"></span></td><td>Name: Select<br/>ID: esri_modelbuilder_selectButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_selectDataButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAddModelOnlyTools32.png"></span></td><td>Name: Select Data<br/>ID: esri_modelbuilder_selectDataButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_SentModelToPythonWindowButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingPythonWindowShow32.png"></span></td><td>Name: Send To Python window<br/>ID: esri_modelbuilder_SentModelToPythonWindowButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Spline<br/>ID: esri_modelbuilder_splineLinkTypeButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_stopButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAddStop32.png"></span></td><td>Name: Stop<br/>ID: esri_modelbuilder_stopButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_ungroupButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderUngroup32.png"></span></td><td>Name: UnGroup<br/>ID: esri_modelbuilder_ungroupButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_unlockButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericUnLockNoColor16.png"></span></td><td>Name: Unlock<br/>ID: esri_modelbuilder_unlockButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_validateButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark32.png"></span></td><td>Name: Validate<br/>ID: esri_modelbuilder_validateButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_zoomInButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomIn_B_16.png"></span></td><td>Name: Zoom in<br/>ID: esri_modelbuilder_zoomInButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_zoomOutButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomOut_B_16.png"></span></td><td>Name: Zoom out<br/>ID: esri_modelbuilder_zoomOutButton<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Python<br/>ID: esri_pnotebook_AddOpenNewNotebook</td></tr>
<tr><td></td><td>Name: Interrupt Kernel<br/>ID: esri_pnotebook_Interrupt</td></tr>
<tr><td></td><td>Name: New<br/>ID: esri_pnotebook_New<br/>Condition: esri_geoprocessing_proNotebookPane</td></tr>
<tr><td><span title="esri_pnotebook_Save"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericSave32.png"></span></td><td>Name: Save<br/>ID: esri_pnotebook_Save</td></tr>
</table>

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_modelbuilder_groupGraphPlacement<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td>ID: esri_modelbuilder_labelTextFontFamilyComboBox<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td>Name: Font Size<br/>ID: esri_modelbuilder_labelTextFontSizeComboBox<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td>ID: esri_modelbuilder_subGraphPlacement<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
</table>

<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Enforce Link Flow<br/>ID: esri_modelbuilder_enforceLinkFlow<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Flip Orientation<br/>ID: esri_modelbuilder_FlipOrientation<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Flip Flow Direction<br/>ID: esri_modelbuilder_FlipTextDirection<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Orthogonal Links<br/>ID: esri_modelbuilder_orthogonalLinks<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Reverse Direction<br/>ID: esri_modelbuilder_ReverserDirection<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Show Grid<br/>ID: esri_modelbuilder_showGridCheckbox<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Straighten Long Links<br/>ID: esri_modelbuilder_straightenLongLinks<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: Use Grid Router<br/>ID: esri_modelbuilder_useGridRouter<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
</table>

<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_geoprocessing_Start"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingTool32.png"></span></td><td>Name: Tools<br/>ID: esri_geoprocessing_Start</td></tr>
<tr><td></td><td>Name: Tools<br/>ID: esri_geoprocessing_toolsSearch</td></tr>
<tr><td><span title="esri_geoprocessingAnalysisButton_feature"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PortalAnalysisFeature32.png"></span></td><td>Name: Feature Analysis<br/>ID: esri_geoprocessingAnalysisButton_feature<br/>Condition: esri_geoprocessing_PortalCondition</td></tr>
<tr><td><span title="esri_geoprocessingAnalysisButton_raster"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PortalAnalysisRaster32.png"></span></td><td>Name: Raster Analysis<br/>ID: esri_geoprocessingAnalysisButton_raster<br/>Condition: esri_geoprocessing_PortalCondition</td></tr>
<tr><td><span title="esri_geoprocessingAnalysisButton_readytouse"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PortalAnalysis32.png"></span></td><td>Name: Ready To Use Tools<br/>ID: esri_geoprocessingAnalysisButton_readytouse</td></tr>
<tr><td></td><td>ID: esri_gpToolDialogCustomValidate</td></tr>
<tr><td></td><td>Name: Element<br/>ID: esri_modelbuilder_elementSlider</td></tr>
<tr><td></td><td>Name: Grid Size<br/>ID: esri_modelbuilder_gridRouterSettings<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>ID: esri_modelbuilder_labelTextColorGallery</td></tr>
<tr><td></td><td>Name: Level<br/>ID: esri_modelbuilder_levelSlider</td></tr>
<tr><td></td><td>Name: Element<br/>ID: esri_modelbuilder_subGraphSlider</td></tr>
</table>

<h3><a id="dynamicmenu">dynamicMenu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Spatial ETL Tool<br/>ID: esri_geoprocessing_NewETLTool</td></tr>
<tr><td>Name: Python Toolbox<br/>ID: esri_geoprocessing_PythonToolboxEncryptionMenu</td></tr>
<tr><td>Name: Connect<br/>ID: esri_modelbuilder_connectElementsDynamicMenu</td></tr>
<tr><td>Name: From Environment<br/>ID: esri_modelbuilder_makeVariableFromEnvironmentDynamicMenu</td></tr>
<tr><td>Name: From Parameter<br/>ID: esri_modelbuilder_makeVariableFromParameterDynamicMenu</td></tr>
<tr><td>Name: Search Filter<br/>ID: esri_modelbuilder_searchFilterDynamicMenu</td></tr>
</table>

<h3><a id="editbox">editBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No editBox declared.</p>
<h3><a id="labelcontrol">labelControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Element<br/>ID: esri_modelbuilder_elementLabel</td></tr>
<tr><td></td><td>Name: Group-Graph<br/>ID: esri_modelbuilder_groupGraphPlacementLabel</td></tr>
<tr><td></td><td>Name: Level<br/>ID: esri_modelbuilder_levelLabel</td></tr>
<tr><td></td><td>Name: Sub-Graph<br/>ID: esri_modelbuilder_subGraphLabel</td></tr>
<tr><td></td><td>Name: Sub-Graph<br/>ID: esri_modelbuilder_subGraphPlacementLabel</td></tr>
</table>

<h3><a id="spinner">spinner</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No spinner declared.</p>
<h3><a id="tool">tool</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No tool declared.</p>
<h2><a id="categories">categories</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_gpDefaultBimGalleryTools</td></tr>
<tr><td>ID: esri_gpDefaultCadGalleryTools</td></tr>
<tr><td>ID: esri_gpDefaultGalleryTools</td></tr>
<tr><td>ID: esri_gpDefaultProjectTools</td></tr>
<tr><td>ID: esri_gpGuidToControl</td></tr>
<tr><td>ID: esri_gpToolConsumeCredit</td></tr>
<tr><td>ID: esri_gpToolDialogAddin</td></tr>
<tr><td>ID: esri_gpToolIconOverlay</td></tr>
<tr><td>ID: gpDataTypeFilters</td></tr>
</table>

<h2><a id="conditions">conditions</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_geoprocessing_anyGPPane</td></tr>
<tr><td>ID: esri_geoprocessing_anyMBPane</td></tr>
<tr><td>ID: esri_geoprocessing_container</td></tr>
<tr><td>ID: esri_geoprocessing_DataInterop_installed</td></tr>
<tr><td>ID: esri_geoprocessing_EditingScriptToolCondition</td></tr>
<tr><td>ID: esri_geoprocessing_mb_usegridrouter</td></tr>
<tr><td>ID: esri_geoprocessing_PortalCondition</td></tr>
<tr><td>ID: esri_projectItem_DefaultToolboxSelectedCondition</td></tr>
</table>

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Python<br/>ID: esri_geoprocessing_pythonWindow</td></tr>
<tr><td>Name: Geoprocessing<br/>ID: esri_geoprocessing_toolBoxes</td></tr>
</table>

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_bimToolsGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingTool32.png"></span></td><td>Name: Building Tool Gallery<br/>ID: esri_bimToolsGallery</td></tr>
<tr><td><span title="esri_cadToolsGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingTool32.png"></span></td><td>Name: Cad Tool Gallery<br/>ID: esri_cadToolsGallery</td></tr>
<tr><td></td><td>Name: Python options<br/>ID: esri_geoprocessing_PythonOptsGallery</td></tr>
<tr><td><span title="esri_geoprocessingGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingTool32.png"></span></td><td>Name: Analysis Gallery<br/>ID: esri_geoprocessingGallery<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_mapping_interactiveAnalysisGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ViewGallery32.png"></span></td><td>Name: Exploratory Analysis<br/>ID: esri_mapping_interactiveAnalysisGallery<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
</table>

<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_geoprocessing_analysis2"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingTool16.png"></span></td><td>Name: Workflows<br/>ID: esri_geoprocessing_analysis2</td></tr>
<tr><td><span title="esri_geoprocessing_analysisTools"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingResultsFolder16.png"></span></td><td>Name: Geoprocessing<br/>ID: esri_geoprocessing_analysisTools</td></tr>
<tr><td><span title="esri_geoprocessing_bimToolsGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingTool16.png"></span></td><td>Name: Tools<br/>ID: esri_geoprocessing_bimToolsGroup<br/>Condition: esri_mapping_onlyBimCategoryLayerSelectedCondition</td></tr>
<tr><td><span title="esri_geoprocessing_cadToolsGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingTool16.png"></span></td><td>Name: Tools<br/>ID: esri_geoprocessing_cadToolsGroup</td></tr>
<tr><td></td><td>Name: Create<br/>ID: esri_geoprocessing_container_CreateGroup</td></tr>
<tr><td></td><td>Name: Project<br/>ID: esri_geoprocessing_container_ProjectGroup</td></tr>
<tr><td><span title="esri_geoprocessing_portal"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingTool16.png"></span></td><td>Name: Portal<br/>ID: esri_geoprocessing_portal</td></tr>
<tr><td></td><td>Name: Geoprocessing<br/>ID: esri_geoprocessing_projectTools</td></tr>
<tr><td><span title="esri_geoprocessing_ToolsGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingResultsFolder16.png"></span></td><td>Name: Tools<br/>ID: esri_geoprocessing_ToolsGallery</td></tr>
<tr><td><span title="esri_modelbuilder_editGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td><td>Name: Clipboard<br/>ID: esri_modelbuilder_editGroup</td></tr>
<tr><td><span title="esri_modelbuilder_groupGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderGroup32.png"></span></td><td>Name: Group<br/>ID: esri_modelbuilder_groupGroup</td></tr>
<tr><td><span title="esri_modelbuilder_insertGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolbox32.png"></span></td><td>Name: Insert<br/>ID: esri_modelbuilder_insertGroup</td></tr>
<tr><td><span title="esri_modelbuilder_labelTextFormatGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolGroup16.png"></span></td><td>Name: Format<br/>ID: esri_modelbuilder_labelTextFormatGroup</td></tr>
<tr><td><span title="esri_modelbuilder_layoutGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderNewModel32.png"></span></td><td>Name: Layout<br/>ID: esri_modelbuilder_layoutGroup<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_linkGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderNewModel32.png"></span></td><td>Name: Links<br/>ID: esri_modelbuilder_linkGroup<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_modeGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderSelect16.png"></span></td><td>Name: Mode<br/>ID: esri_modelbuilder_modeGroup</td></tr>
<tr><td><span title="esri_modelbuilder_newModelGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderNewModel32.png"></span></td><td>Name: Model<br/>ID: esri_modelbuilder_newModelGroup</td></tr>
<tr><td><span title="esri_modelbuilder_orientationGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderNewModel32.png"></span></td><td>Name: Orientation<br/>ID: esri_modelbuilder_orientationGroup<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_routingGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderNewModel32.png"></span></td><td>Name: Routing<br/>ID: esri_modelbuilder_routingGroup<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_runGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRun32.png"></span></td><td>Name: Run<br/>ID: esri_modelbuilder_runGroup</td></tr>
<tr><td><span title="esri_modelbuilder_spacingGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderNewModel32.png"></span></td><td>Name: Spacing<br/>ID: esri_modelbuilder_spacingGroup<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td><span title="esri_modelbuilder_viewGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAutoLayout32.png"></span></td><td>Name: View<br/>ID: esri_modelbuilder_viewGroup</td></tr>
<tr><td></td><td>Name: Notebook<br/>ID: esri_python_savegroup<br/>Condition: esri_geoprocessing_proNotebookPane</td></tr>
</table>

<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: General<br/>ID: esri_dataInterop_ETLToolGeneralPage</td></tr>
<tr><td>Name: Validation<br/>ID: esri_geoprocessing_scriptToolValidationPage<br/>Condition: esri_geoprocessing_EditingScriptToolCondition</td></tr>
<tr><td>Name: Toolbox Properties<br/>ID: esri_geoprocessing_toolboxPropertiesPage</td></tr>
<tr><td>Name: General<br/>ID: esri_geoprocessing_ToolGeneralPage</td></tr>
<tr><td>Name: Parameters<br/>ID: esri_geoprocessing_ToolParametersPage</td></tr>
</table>

<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Gallery Items<br/>ID: esri_geoprocessing_BimGalleryItemMenu</td></tr>
<tr><td></td><td>Name: Gallery Items<br/>ID: esri_geoprocessing_CadGalleryItemMenu</td></tr>
<tr><td></td><td>Name: Tool Item<br/>ID: esri_geoprocessing_CustomToolMenu</td></tr>
<tr><td></td><td>Name: Favorites Tool Item<br/>ID: esri_geoprocessing_FavoritesItemMenu</td></tr>
<tr><td></td><td>Name: GP Toolbox Project Item<br/>ID: esri_geoprocessing_FilePythonToolboxMenu</td></tr>
<tr><td></td><td>Name: GP Python Toolbox Project Item<br/>ID: esri_geoprocessing_FilePythonToolboxProjectMenu</td></tr>
<tr><td></td><td>Name: GP Toolbox Project Item<br/>ID: esri_geoprocessing_FileToolboxMenu</td></tr>
<tr><td></td><td>Name: GP Toolbox Project Item<br/>ID: esri_geoprocessing_FileToolboxProjectItemMenu</td></tr>
<tr><td></td><td>Name: Gallery Item<br/>ID: esri_geoprocessing_GalleryItemMenu</td></tr>
<tr><td></td><td>Name: History<br/>ID: esri_geoprocessing_historyContainerMenu</td></tr>
<tr><td></td><td>Name: History<br/>ID: esri_geoprocessing_historyItemMenu</td></tr>
<tr><td></td><td>Name: History<br/>ID: esri_geoprocessing_historyItemMenuUnPin</td></tr>
<tr><td></td><td>Name: Schedule<br/>ID: esri_geoprocessing_historyPausedScheduleMenu</td></tr>
<tr><td></td><td>Name: Schedule Log Item<br/>ID: esri_geoprocessing_historyScheduleLogMenu</td></tr>
<tr><td></td><td>Name: Schedule<br/>ID: esri_geoprocessing_historyScheduleMenu</td></tr>
<tr><td><span title="esri_geoprocessing_insertMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolbox32.png"></span></td><td>Name: Toolbox<br/>ID: esri_geoprocessing_insertMenu</td></tr>
<tr><td></td><td>Name: Joins and Relates<br/>ID: esri_geoprocessing_JoinsRelatesMenu</td></tr>
<tr><td></td><td>Name: Progress Menu<br/>ID: esri_geoprocessing_mainProgressMenu</td></tr>
<tr><td></td><td>Name: Package<br/>ID: esri_geoprocessing_packageMenu</td></tr>
<tr><td></td><td>Name: GP Toolbox Project Item<br/>ID: esri_geoprocessing_PythonToolboxMenu</td></tr>
<tr><td></td><td>Name: GP Python Toolbox Project Item<br/>ID: esri_geoprocessing_PythonToolboxProjectMenu</td></tr>
<tr><td></td><td>Name: Python Toolbox Tool<br/>ID: esri_geoprocessing_PythonToolMenu</td></tr>
<tr><td></td><td>Name: Recent Tool Item<br/>ID: esri_geoprocessing_RecentItemMenu</td></tr>
<tr><td></td><td>Name: New<br/>ID: esri_geoprocessing_SAModels_AddMenu</td></tr>
<tr><td></td><td>Name: Search Tool Item<br/>ID: esri_geoprocessing_SearchItemMenu</td></tr>
<tr><td></td><td>Name: GP Server Toolbox Project Item<br/>ID: esri_geoprocessing_ServerToolboxMenu</td></tr>
<tr><td></td><td>Name: SystemTools Item<br/>ID: esri_geoprocessing_SystemScriptToolMenu</td></tr>
<tr><td></td><td>Name: SystemTools Item<br/>ID: esri_geoprocessing_SystemToolMenu</td></tr>
<tr><td><span title="esri_geoprocessing_tableJoinsMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableJoins32.png"></span></td><td>Name: Joins<br/>ID: esri_geoprocessing_tableJoinsMenu</td></tr>
<tr><td><span title="esri_geoprocessing_tableRelatesMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableRelates32.png"></span></td><td>Name: Relates<br/>ID: esri_geoprocessing_tableRelatesMenu</td></tr>
<tr><td><span title="esri_geoprocessing_Toolbox_AddMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericNewSparkleLarge32.png"></span></td><td>Name: New<br/>ID: esri_geoprocessing_Toolbox_AddMenu</td></tr>
<tr><td></td><td>Name: Save As<br/>ID: esri_geoprocessing_Toolbox_SaveAsMenu</td></tr>
<tr><td></td><td>Name: GP Toolbox Project Item<br/>ID: esri_geoprocessing_ToolboxMenu</td></tr>
<tr><td></td><td>Name: GP Toolbox Project Item<br/>ID: esri_geoprocessing_ToolboxProjectItemMenu</td></tr>
<tr><td></td><td>Name: GP Dialog Title Menu<br/>ID: esri_geoprocessing_ToolDialogTitleMenu</td></tr>
<tr><td></td><td>Name: Tool Item<br/>ID: esri_geoprocessing_ToolMenu</td></tr>
<tr><td></td><td>Name: Tool Model Item<br/>ID: esri_geoprocessing_ToolModelMenu</td></tr>
<tr><td></td><td>Name: Toolset menu<br/>ID: esri_geoprocessing_ToolsetMenu</td></tr>
<tr><td></td><td>Name: Logical<br/>ID: esri_modelbuilder_conditionalPalette</td></tr>
<tr><td></td><td>Name: Connect<br/>ID: esri_modelbuilder_connectMenu</td></tr>
<tr><td></td><td>Name: Process<br/>ID: esri_modelbuilder_EditableProcess</td></tr>
<tr><td></td><td>Name: Tool<br/>ID: esri_modelbuilder_editToolMenu</td></tr>
<tr><td></td><td>Name: Grid Setting<br/>ID: esri_modelbuilder_gridSettingsPallette<br/>Condition: esri_geoprocessing_mb_usegridrouter</td></tr>
<tr><td></td><td>Name: Group<br/>ID: esri_modelbuilder_groupContextMenu</td></tr>
<tr><td></td><td>Name: Group<br/>ID: esri_modelbuilder_groupContextMenuFolded</td></tr>
<tr><td></td><td>Name: Connection<br/>ID: esri_modelbuilder_inputConnectionMenu</td></tr>
<tr><td><span title="esri_modelbuilder_iteratorPalette"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td><td>Name: Iterators<br/>ID: esri_modelbuilder_iteratorPalette</td></tr>
<tr><td></td><td>Name: Variable<br/>ID: esri_modelbuilder_labelMenu</td></tr>
<tr><td></td><td>Name: Variable<br/>ID: esri_modelbuilder_ModelElement_Common_Bottom</td></tr>
<tr><td></td><td>Name: Variable<br/>ID: esri_modelbuilder_ModelElement_Common_Top</td></tr>
<tr><td></td><td>Name: Model<br/>ID: esri_modelbuilder_modelMenu</td></tr>
<tr><td></td><td>Name: Model<br/>ID: esri_modelbuilder_modelMenu2</td></tr>
<tr><td></td><td>Name: Connection<br/>ID: esri_modelbuilder_outputConnectionMenu</td></tr>
<tr><td></td><td>Name: Process<br/>ID: esri_modelbuilder_Process</td></tr>
<tr><td></td><td>Name: Filter<br/>ID: esri_modelbuilder_searchFilterContextMenu</td></tr>
<tr><td></td><td>Name: Create Variable<br/>ID: esri_modelbuilder_toolCreateVariableMenu</td></tr>
<tr><td></td><td>Name: Tool<br/>ID: esri_modelbuilder_toolMenu</td></tr>
<tr><td><span title="esri_modelbuilder_utilitiesPalette"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAddModelOnlyTools32.png"></span></td><td>Name: Utilities<br/>ID: esri_modelbuilder_utilitiesPalette</td></tr>
<tr><td></td><td>Name: Variable<br/>ID: esri_modelbuilder_Variable_AddToDisplayOff</td></tr>
<tr><td></td><td>Name: Variable<br/>ID: esri_modelbuilder_Variable_AddToDisplayOn</td></tr>
<tr><td></td><td>Name: Variable<br/>ID: esri_modelbuilder_Variable_DeleteIntermediateDataOff</td></tr>
<tr><td></td><td>Name: Variable<br/>ID: esri_modelbuilder_Variable_DeleteIntermediateDataOn</td></tr>
<tr><td></td><td>Name: Variable<br/>ID: esri_modelbuilder_Variable_ParamOff</td></tr>
<tr><td></td><td>Name: Variable<br/>ID: esri_modelbuilder_Variable_ParamOn</td></tr>
<tr><td><span title="esri_samodels_insertMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolbox32.png"></span></td><td>Name: Spatial Analyst Models<br/>ID: esri_samodels_insertMenu</td></tr>
<tr><td><span title="esri_samodels_modelActionMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolBoxAdd32.png"></span></td><td>Name: Spatial Analyst Model<br/>ID: esri_samodels_modelActionMenu</td></tr>
<tr><td><span title="esri_samodels_modelMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolBoxAdd32.png"></span></td><td>Name: SAModels<br/>ID: esri_samodels_modelMenu</td></tr>
</table>

<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No miniToolbars declared.</p>
<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Geoprocessing<br/>ID: esri_geoprocessing_module</td></tr>
</table>

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="buttonpalette">buttonPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_geoprocessing_selectByPalette</td></tr>
</table>

<h3><a id="toolpalette">toolPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Data Interop<br/>ID: esri_dataInterop_FMEToolPalette</td></tr>
<tr><td></td><td>Name: Select<br/>ID: esri_geoprocessing_bimSelectToolPalette</td></tr>
<tr><td></td><td>Name: Link Shape<br/>ID: esri_modelbuilder_linkShapeToolPalette</td></tr>
</table>

<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_geoprocessing_MBReportPane"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingModel16.png"></span></td><td>Name: ModelReport<br/>ID: esri_geoprocessing_MBReportPane</td></tr>
<tr><td><span title="esri_geoprocessing_modelBuilderPane"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingModel16.png"></span></td><td>Name: ModelBuilder<br/>ID: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td></td><td>Name: ProNotebook<br/>ID: esri_geoprocessing_proNotebookPane</td></tr>
</table>

<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_geoprocessing_dataInterop_ToolPropertyEditor</td></tr>
<tr><td>Name: Toolbox Properties<br/>ID: esri_geoprocessing_toolboxProperties</td></tr>
<tr><td>ID: esri_geoprocessing_ToolEditor</td></tr>
</table>

<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Python<br/>ID: esri_geoprocessing_PythonSplitButton</td></tr>
<tr><td>Name: Search Tools<br/>ID: esri_geoprocessing_toolsSplitButton</td></tr>
<tr><td>Name: Export<br/>ID: esri_modelbuilder_exportSplitButton</td></tr>
</table>

<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_gp_BasicSubGroup</td></tr>
<tr><td>ID: esri_gp_container_ProjectSubGroup</td></tr>
<tr><td>ID: esri_gp_ToolsSubGroup</td></tr>
<tr><td>ID: esri_gp_WorkflowSubGroup_1</td></tr>
<tr><td>ID: esri_gp_WorkflowSubGroup_2</td></tr>
<tr><td>ID: esri_gp_WorkflowSubGroup_3</td></tr>
</table>

<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Manage<br/>ID: esri_geoprocessing_GPTabGroup</td></tr>
<tr><td>Name: ModelBuilder<br/>ID: esri_geoprocessing_MBTabGroup</td></tr>
</table>

<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Geoprocessing<br/>ID: esri_geoprocessing_GPContainer<br/>Condition: esri_geoprocessing_container</td></tr>
<tr><td>Name: Diagram<br/>ID: esri_geoprocessing_MBDiagramTab1<br/>Condition: esri_geoprocessing_modelBuilderPane</td></tr>
<tr><td>Name: ModelBuilder<br/>ID: esri_geoprocessing_MBHomeTab<br/>Condition: esri_geoprocessing_anyMBPane</td></tr>
<tr><td>Name: Notebook<br/>ID: esri_geoprocessing_ProNBTab<br/>Condition: esri_geoprocessing_proNotebookPane</td></tr>
</table>

<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_modelbuilder_labelTextFontToolBar</td></tr>
</table>



Click this link to view [ADGeoProcessing.daml](../blob/master/DAML/ADGeoProcessing.daml.xml).
