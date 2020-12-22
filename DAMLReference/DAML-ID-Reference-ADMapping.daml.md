```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          12/11/2020
ArcGIS Pro:    2.7
Visual Studio: 2017, 2019
```


Click this link to view [ADMapping.daml](../blob/master/DAML/ADMapping.daml.xml).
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

<tr><td></td><td>Name: Calculation Rule<br/>ID: esri_attributeRulesView_AddCalculationRuleButton<br/>Condition: esri_mapping_attributeRulesView_editable</td></tr>
<tr><td></td><td>Name: Constraint Rule<br/>ID: esri_attributeRulesView_AddConstraintRuleButton<br/>Condition: esri_mapping_attributeRulesView_editable</td></tr>
<tr><td></td><td>Name: Validation Rule<br/>ID: esri_attributeRulesView_AddValidationRuleButton<br/>Condition: esri_mapping_attributeRulesView_editable</td></tr>
<tr><td></td><td>Name: Contingent Values<br/>ID: esri_attributeRulesView_contingentValuesButton<br/>Condition: esri_mapping_attributeRulesPane</td></tr>
<tr><td></td><td>Name: Delete Rule<br/>ID: esri_attributeRulesView_deleteRuleButton<br/>Condition: esri_mapping_attributeRulesView_rulesSelected</td></tr>
<tr><td></td><td>Name: Disable Rule<br/>ID: esri_attributeRulesView_disableRuleButton<br/>Condition: esri_mapping_attributeRulesView_enabled</td></tr>
<tr><td><span title="esri_attributeRulesView_domainsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainsView32.png"></span></td><td>Name: Domains<br/>ID: esri_attributeRulesView_domainsButton<br/>Condition: esri_mapping_attributeRulesPane</td></tr>
<tr><td></td><td>Name: Enable Rule<br/>ID: esri_attributeRulesView_enableRuleButton<br/>Condition: esri_mapping_attributeRulesView_disabled</td></tr>
<tr><td></td><td>Name: Export Rules<br/>ID: esri_attributeRulesView_exportRuleButton<br/>Condition: esri_mapping_attributeRulesView_canExport</td></tr>
<tr><td></td><td>Name: Field Groups<br/>ID: esri_attributeRulesView_fieldGroupsButton<br/>Condition: esri_mapping_attributeRulesPane</td></tr>
<tr><td><span title="esri_attributeRulesView_fieldsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView32.png"></span></td><td>Name: Fields<br/>ID: esri_attributeRulesView_fieldsButton<br/>Condition: esri_mapping_attributeRulesPane</td></tr>
<tr><td></td><td>Name: Import Rules<br/>ID: esri_attributeRulesView_importRuleButton<br/>Condition: esri_mapping_attributeRulesView_editable</td></tr>
<tr><td><span title="esri_attributeRulesView_saveRulesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td><td>Name: Save<br/>ID: esri_attributeRulesView_saveRulesButton<br/>Condition: esri_mapping_attributeRules_hasEditsCondition</td></tr>
<tr><td><span title="esri_attributeRulesView_subtypesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSubtypesView32.png"></span></td><td>Name: Subtypes<br/>ID: esri_attributeRulesView_subtypesButton<br/>Condition: esri_mapping_attributeRulesPane</td></tr>
<tr><td><span title="esri_bimCloudItemRefreshFromSourceMenuButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRefresh16.png"></span></td><td>Name: Refresh From Source<br/>ID: esri_bimCloudItemRefreshFromSourceMenuButton<br/>Condition: esri_mapping_openProjectState</td></tr>
<tr><td><span title="esri_bimCloudItemRefreshFromSourceRibbonButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRefresh16.png"></span></td><td>Name: Refresh From Source<br/>ID: esri_bimCloudItemRefreshFromSourceRibbonButton<br/>Condition: esri_mapping_openProjectState</td></tr>
<tr><td></td><td>Name: Attribute Rules<br/>ID: esri_contingentvaluesview_attributeRulesButton<br/>Condition: esri_mapping_designview_canOpenAttributeRules</td></tr>
<tr><td><span title="esri_contingentValuesView_commitButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td><td>Name: Save<br/>ID: esri_contingentValuesView_commitButton<br/>Condition: esri_mapping_contingentValues_hasEditsCondition</td></tr>
<tr><td><span title="esri_contingentvaluesview_domainsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainsView32.png"></span></td><td>Name: Domains<br/>ID: esri_contingentvaluesview_domainsButton<br/>Condition: esri_mapping_contingentValuesPane</td></tr>
<tr><td></td><td>Name: Export<br/>ID: esri_contingentValuesView_exportContingentValueButton<br/>Condition: esri_mapping_contingentValues_canExportContingentValues</td></tr>
<tr><td></td><td>Name: Field Groups<br/>ID: esri_contingentvaluesview_fieldGroupsButton<br/>Condition: esri_mapping_contingentValuesPane</td></tr>
<tr><td><span title="esri_contingentvaluesview_fieldsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView32.png"></span></td><td>Name: Fields<br/>ID: esri_contingentvaluesview_fieldsButton<br/>Condition: esri_mapping_contingentValuesPane</td></tr>
<tr><td></td><td>Name: Import<br/>ID: esri_contingentValuesView_importContingentValueButton<br/>Condition: esri_mapping_contingentValues_canImportContingentValues</td></tr>
<tr><td></td><td>Name: New<br/>ID: esri_contingentValuesView_newContingentValueButton<br/>Condition: esri_mapping_contingentValues_canAddContingentValuesCondition</td></tr>
<tr><td></td><td>Name: Retire Value<br/>ID: esri_contingentValuesView_retireContingentValue<br/>Condition: esri_mapping_contingentValues_canRetireValuesCondition</td></tr>
<tr><td><span title="esri_contingentvaluesview_subtypesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSubtypesView32.png"></span></td><td>Name: Subtypes<br/>ID: esri_contingentvaluesview_subtypesButton<br/>Condition: esri_mapping_contingentValuesView_canOpenSubtypesCondition</td></tr>
<tr><td></td><td>Name: Toggle Code/Description<br/>ID: esri_contingentValuesView_toggleCodeDescription</td></tr>
<tr><td></td><td>Name: Toggle Value IDs<br/>ID: esri_contingentValuesView_toggleIDs</td></tr>
<tr><td><span title="esri_domainview_commitButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td><td>Name: Save<br/>ID: esri_domainview_commitButton<br/>Condition: esri_mapping_domainsView_hasEditsCondition</td></tr>
<tr><td><span title="esri_domainview_createnewdomainButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainNew32.png"></span></td><td>Name: New Domain<br/>ID: esri_domainview_createnewdomainButton<br/>Condition: esri_mapping_domainsView_canEditDomainsCondition</td></tr>
<tr><td></td><td>Name: Domain Usage<br/>ID: esri_domainview_currentdomainsinuseButton</td></tr>
<tr><td><span title="esri_editing_selectAllInLayer"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectAll32.png"></span></td><td>Name: Select All In Layer<br/>ID: esri_editing_selectAllInLayer<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_fieldsview_commitButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td><td>Name: Save<br/>ID: esri_fieldsview_commitButton<br/>Condition: esri_mapping_fieldsView_hasEditsCondition</td></tr>
<tr><td><span title="esri_fieldsview_createnewfieldButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldNew32.png"></span></td><td>Name: New Field<br/>ID: esri_fieldsview_createnewfieldButton<br/>Condition: esri_mapping_fieldsView_canAdd</td></tr>
<tr><td></td><td>Name: Reset<br/>ID: esri_fieldsview_resetFieldOrderButton</td></tr>
<tr><td></td><td>Name: Sort Ascending<br/>ID: esri_fieldsview_sortAscendingButton</td></tr>
<tr><td></td><td>Name: Sort Descending<br/>ID: esri_fieldsview_sortDescendingButton</td></tr>
<tr><td></td><td>Name: Attribute Rules<br/>ID: esri_fieldview_attributeRulesButton<br/>Condition: esri_mapping_designview_canOpenAttributeRules</td></tr>
<tr><td></td><td>Name: Contingent Values<br/>ID: esri_fieldview_contingentvaluesButton<br/>Condition: esri_mapping_fieldsView_canOpenContingentValues</td></tr>
<tr><td><span title="esri_fieldview_domainsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainsView32.png"></span></td><td>Name: Domains<br/>ID: esri_fieldview_domainsButton<br/>Condition: esri_mapping_fieldsView_canOpenDomains</td></tr>
<tr><td></td><td>Name: Field Groups<br/>ID: esri_fieldview_fieldGroupsButton<br/>Condition: esri_mapping_fieldsView_canFieldGroups</td></tr>
<tr><td><span title="esri_fieldview_subtypesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSubtypesView32.png"></span></td><td>Name: Subtypes<br/>ID: esri_fieldview_subtypesButton<br/>Condition: esri_mapping_fieldsView_canOpenSubtypes</td></tr>
<tr><td><span title="esri_mapping_addArchiveTableButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Add_Archive_Table32.png"></span></td><td>Name: Add Archive<br/>ID: esri_mapping_addArchiveTableButton<br/>Condition: esri_mapping_mapMemberSelectedIsArchiveEnabledCondition</td></tr>
<tr><td><span title="esri_mapping_addCandidateToSelection"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodAdd32.png"></span></td><td>Name: Add To Selection<br/>ID: esri_mapping_addCandidateToSelection</td></tr>
<tr><td><span title="esri_mapping_addCoreStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylexFileAdd32.png"></span></td><td>Name: Add System Style<br/>ID: esri_mapping_addCoreStyleButton</td></tr>
<tr><td></td><td>Name: Add custom...<br/>ID: esri_mapping_addCustomRasterProcessingTemplateButton</td></tr>
<tr><td><span title="esri_mapping_addCustomStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylexFileAdd32.png"></span></td><td>Name: Add Style<br/>ID: esri_mapping_addCustomStyleButton</td></tr>
<tr><td><span title="esri_mapping_addDataButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td><td>Name: Add Data<br/>ID: esri_mapping_addDataButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td><span title="esri_mapping_addDataToBuildingDisciplineLayerButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td><td>Name: Add Data<br/>ID: esri_mapping_addDataToBuildingDisciplineLayerButton<br/>Condition: esri_mapping_onlyBimCompositeLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_addDataToGroupLayerButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td><td>Name: Add Data<br/>ID: esri_mapping_addDataToGroupLayerButton<br/>Condition: esri_mapping_singleGroupLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_addFromFileButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td><td>Name: From File<br/>ID: esri_mapping_addFromFileButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_mapping_addGDBErrorTablesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerGroup16.png"></span></td><td>Name: Add Error Layers<br/>ID: esri_mapping_addGDBErrorTablesButton<br/>Condition: esri_mapping_mapMemberSelectedSupportsGdbValidationCondition</td></tr>
<tr><td></td><td>Name: Add Graphic<br/>ID: esri_mapping_addGraphicToMap</td></tr>
<tr><td><span title="esri_mapping_addSelectedRastersToViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td><td>Name: Add To Map<br/>ID: esri_mapping_addSelectedRastersToViewButton</td></tr>
<tr><td><span title="esri_mapping_addToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FavoriteStar32.png"></span></td><td>Name: Add to Favorites<br/>ID: esri_mapping_addToFavoritesButton</td></tr>
<tr><td><span title="esri_mapping_addToFeatureClassButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingPointTool16.png"></span></td><td>Name: Add To Feature Class<br/>ID: esri_mapping_addToFeatureClassButton</td></tr>
<tr><td><span title="esri_mapping_adjustableAppendTransitionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimAdjustableTransition32.png"></span></td><td>Name: Adjustable<br/>ID: esri_mapping_adjustableAppendTransitionButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td></td><td>Name: Append Keyframe (Ctrl+Click)<br/>ID: esri_mapping_animationAppendKeyframeButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td></td><td>Name: Add Control Point<br/>ID: esri_mapping_animationControlPointAtClickButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td></td><td>Name: Delete Keyframe<br/>ID: esri_mapping_animationDeleteKeyframeButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td><span title="esri_mapping_animationExportButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimExportMovie32.png"></span></td><td>Name: Movie<br/>ID: esri_mapping_animationExportButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td></td><td>Name: Insert Keyframe After<br/>ID: esri_mapping_animationInsertAfterButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td></td><td>Name: Insert Keyframe Before<br/>ID: esri_mapping_animationInsertBeforeButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td><span title="esri_mapping_animationLockViewSizeButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapFrame32.png"></span></td><td>Name: Lock View Size<br/>ID: esri_mapping_animationLockViewSizeButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td></td><td>Name: Set Keyframe Target Point (Shift+Click)<br/>ID: esri_mapping_animationLookAtClickPointButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td></td><td>Name: Look At Next Keyframe<br/>ID: esri_mapping_animationLookAtNextKeyframeButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td><span title="esri_mapping_animationOverlayPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions32.png"></span></td><td>Name: Overlay Properties<br/>ID: esri_mapping_animationOverlayPropertiesButton</td></tr>
<tr><td></td><td>Name: Prepend Keyframe (Ctrl+Shift+Click)<br/>ID: esri_mapping_animationPrependKeyframeButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td><span title="esri_mapping_animationPreviewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimPreviewFrame32.png"></span></td><td>Name: Preview<br/>ID: esri_mapping_animationPreviewButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td></td><td>Name: Remove Control Point<br/>ID: esri_mapping_animationRemoveControlPointButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td></td><td>Name: Remove Look At Point<br/>ID: esri_mapping_animationRemoveLookAtPointButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td><span title="esri_mapping_animationRemoveTrack"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td><td>Name: Remove<br/>ID: esri_mapping_animationRemoveTrack<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td></td><td>Name: Reset Control Points<br/>ID: esri_mapping_animationResetControlPointsButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td><span title="esri_mapping_animationSettingsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions32.png"></span></td><td>Name: Settings<br/>ID: esri_mapping_animationSettingsButton</td></tr>
<tr><td><span title="esri_mapping_animationTimelineButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimTrackEdit32.png"></span></td><td>Name: Timeline<br/>ID: esri_mapping_animationTimelineButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td><span title="esri_mapping_annotateSelectedButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionAnnotateSelected32.png"></span></td><td>Name: Annotate Selected Features<br/>ID: esri_mapping_annotateSelectedButton<br/>Condition: esri_mapping_singleFeatureLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: Append<br/>ID: esri_mapping_appendTransitionButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td></td><td>Name: Attach to Camera<br/>ID: esri_mapping_attachSlicePlaneToCameraButton</td></tr>
<tr><td></td><td>Name: Auto-complete<br/>ID: esri_mapping_autoCompleteProfileButton</td></tr>
<tr><td><span title="esri_mapping_binningStatsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Statistics32.png"></span></td><td>Name: Summary Statistics<br/>ID: esri_mapping_binningStatsButton<br/>Condition: esri_mapping_singleBinningLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_bringForwardButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Bring_Forward32.png"></span></td><td>Name: Bring Forward<br/>ID: esri_mapping_bringForwardButton</td></tr>
<tr><td><span title="esri_mapping_bringToFrontButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Bring_To_Front32.png"></span></td><td>Name: Bring To Front<br/>ID: esri_mapping_bringToFrontButton</td></tr>
<tr><td><span title="esri_mapping_browseThumbnailButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport16.png"></span></td><td>Name: Import<br/>ID: esri_mapping_browseThumbnailButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_cameraPropertiesControl"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementPictureSymbol32.png"></span></td><td>Name: Camera<br/>ID: esri_mapping_cameraPropertiesControl<br/>Condition: esri_mapping_pane_core</td></tr>
<tr><td><span title="esri_mapping_changeTimeButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseConnectionTime32.png"></span></td><td>Name: Change Moment<br/>ID: esri_mapping_changeTimeButton<br/>Condition: esri_mapping_dataSourceSelectedIsValidForChangeMomentCondition</td></tr>
<tr><td><span title="esri_mapping_changeVersionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ChangeVersion32.png"></span></td><td>Name: Change Version<br/>ID: esri_mapping_changeVersionButton<br/>Condition: esri_mapping_dataSourceSelectedIsValidForChangeVersionCondition</td></tr>
<tr><td><span title="esri_mapping_clearInteractiveAnalysisButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Clear All<br/>ID: esri_mapping_clearInteractiveAnalysisButton<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td><span title="esri_mapping_clearLayerSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionClearSelected32.png"></span></td><td>Name: Clear Selection<br/>ID: esri_mapping_clearLayerSelectionButton<br/>Condition: esri_mapping_selectionSupportedLayersSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_ClearMapReferenceScale"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerScaleClear32.png"></span></td><td>Name: Clear Reference Scale<br/>ID: esri_mapping_ClearMapReferenceScale</td></tr>
<tr><td><span title="esri_mapping_clearSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionClearSelected16.png"></span></td><td>Name: Clear<br/>ID: esri_mapping_clearSelectionButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_clearSelectionLasPointsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionClearSelected16.png"></span></td><td>Name: Clear<br/>ID: esri_mapping_clearSelectionLasPointsButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_clearStandaloneTableSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionClearSelected32.png"></span></td><td>Name: Clear Selection<br/>ID: esri_mapping_clearStandaloneTableSelectionButton</td></tr>
<tr><td><span title="esri_mapping_clearTableRecordSelection"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ClearSelection16.png"></span></td><td>Name: Clear<br/>ID: esri_mapping_clearTableRecordSelection<br/>Condition: esri_mapping_allOidTablesSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_constraintsOnButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDynamicConstraintsToggle32.png"></span></td><td>Name: Constraints<br/>ID: esri_mapping_constraintsOnButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_convertToBasemapButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/BasemapMap32.png"></span></td><td>Name: To Basemap<br/>ID: esri_mapping_convertToBasemapButton<br/>Condition: esri_mapping_MapConvertCondition</td></tr>
<tr><td><span title="esri_mapping_convertToGlobalSceneButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/3D2DDisplay32.png"></span></td><td>Name: To Global Scene<br/>ID: esri_mapping_convertToGlobalSceneButton<br/>Condition: esri_mapping_MapConvertCondition</td></tr>
<tr><td></td><td>Name: To Local Scene<br/>ID: esri_mapping_convertToLocalSceneButton<br/>Condition: esri_mapping_MapConvertCondition</td></tr>
<tr><td><span title="esri_mapping_convertToMapButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/3D2DDisplay32.png"></span></td><td>Name: To Map<br/>ID: esri_mapping_convertToMapButton<br/>Condition: esri_mapping_MapConvertCondition</td></tr>
<tr><td></td><td>Name: Copy Coordinates<br/>ID: esri_mapping_copyCoordinates<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td></td><td>Name: DD<br/>ID: esri_mapping_copyDDButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td></td><td>Name: DDM<br/>ID: esri_mapping_copyDDMButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td></td><td>Name: DMS<br/>ID: esri_mapping_copyDMSButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td></td><td>Name: MGRS<br/>ID: esri_mapping_copyMGRSButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_copyRecordsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionCopySelectedFeatures32.png"></span></td><td>Name: Copy Records<br/>ID: esri_mapping_copyRecordsButton<br/>Condition: esri_mapping_singleFeatureLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_copySelectedElevationSourcesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td><td>Name: Copy<br/>ID: esri_mapping_copySelectedElevationSourcesButton<br/>Condition: esri_mapping_ElevationSourceSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_copySelectedElevationSurfaceButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td><td>Name: Copy<br/>ID: esri_mapping_copySelectedElevationSurfaceButton<br/>Condition: esri_mapping_IsGroundSurfaceSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_copySelectedLayersButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy32.png"></span></td><td>Name: Copy<br/>ID: esri_mapping_copySelectedLayersButton<br/>Condition: esri_mapping_canCopySelectedLayersCondition</td></tr>
<tr><td><span title="esri_mapping_copyStyleItemButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy32.png"></span></td><td>Name: Copy<br/>ID: esri_mapping_copyStyleItemButton</td></tr>
<tr><td></td><td>Name: USNG<br/>ID: esri_mapping_copyUSNGButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td></td><td>Name: UTM<br/>ID: esri_mapping_copyUTMButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_createBookmark"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/BookmarkCreateStar32.png"></span></td><td>Name: New Bookmark...<br/>ID: esri_mapping_createBookmark</td></tr>
<tr><td></td><td>Name: New Mosaic<br/>ID: esri_mapping_createMosaicDatasetButton</td></tr>
<tr><td><span title="esri_mapping_createNewVersionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/VersionCreate32.png"></span></td><td>Name: New Version<br/>ID: esri_mapping_createNewVersionButton<br/>Condition: esri_mapping_itemSelectedIsVersionableAndNoEditsAndNotBranchClientServerCondition</td></tr>
<tr><td></td><td>Name: New Filter<br/>ID: esri_mapping_createObject3DRenderingFilter</td></tr>
<tr><td><span title="esri_mapping_createSelectionLayerButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/CreateFromSelection32.png"></span></td><td>Name: Make Layer From Selected Features<br/>ID: esri_mapping_createSelectionLayerButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_createSelectionLayerButton_Ribbon"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/CreateFromSelection32.png"></span></td><td>Name: Layer From Selection<br/>ID: esri_mapping_createSelectionLayerButton_Ribbon<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_createSurfacesFromSourcesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td><td>Name: Create Surfaces From Sources<br/>ID: esri_mapping_createSurfacesFromSourcesButton</td></tr>
<tr><td><span title="esri_mapping_createThumbnail"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ItemThumbnailCreate32.png"></span></td><td>Name: Create Thumbnail<br/>ID: esri_mapping_createThumbnail</td></tr>
<tr><td><span title="esri_mapping_createThumbnailButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ItemThumbnailCreate32.png"></span></td><td>Name: Create<br/>ID: esri_mapping_createThumbnailButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td></td><td>Name: Custom<br/>ID: esri_mapping_customBandCombinationButton</td></tr>
<tr><td><span title="esri_mapping_CutFillDeleteButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete Cut And Fill<br/>ID: esri_mapping_CutFillDeleteButton</td></tr>
<tr><td><span title="esri_mapping_CutFillMoveButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMoveTool32.png"></span></td><td>Name: Move Cut And Fill<br/>ID: esri_mapping_CutFillMoveButton</td></tr>
<tr><td><span title="esri_mapping_cutFillPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AttributesWindow32.png"></span></td><td>Name: Cut And Fill Properties<br/>ID: esri_mapping_cutFillPropertiesButton</td></tr>
<tr><td><span title="esri_mapping_CutFillRotateButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRotateTool32.png"></span></td><td>Name: Tilt Cut And Fill<br/>ID: esri_mapping_CutFillRotateButton</td></tr>
<tr><td><span title="esri_mapping_cutSelectedElevationSourcesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut16.png"></span></td><td>Name: Cut<br/>ID: esri_mapping_cutSelectedElevationSourcesButton<br/>Condition: esri_mapping_ElevationSourceSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_cutSelectedElevationSurfaceButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut16.png"></span></td><td>Name: Cut<br/>ID: esri_mapping_cutSelectedElevationSurfaceButton<br/>Condition: esri_mapping_IsGroundSurfaceSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_cutStyleItemButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut32.png"></span></td><td>Name: Cut<br/>ID: esri_mapping_cutStyleItemButton</td></tr>
<tr><td><span title="esri_mapping_dataSources_ApplyButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericApply32.png"></span></td><td>Name: Apply<br/>ID: esri_mapping_dataSources_ApplyButton</td></tr>
<tr><td></td><td>Name: Discard<br/>ID: esri_mapping_dataSources_DiscardButton</td></tr>
<tr><td><span title="esri_mapping_dataSources_editDataSourcesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseBeingEdited32.png"></span></td><td>Name: Data Sources<br/>ID: esri_mapping_dataSources_editDataSourcesButton</td></tr>
<tr><td><span title="esri_mapping_dataSources_FilterButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Filter32.png"></span></td><td>Name: Filter<br/>ID: esri_mapping_dataSources_FilterButton</td></tr>
<tr><td><span title="esri_mapping_dataSources_FindAndReplaceButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Find32.png"></span></td><td>Name: Find and Replace<br/>ID: esri_mapping_dataSources_FindAndReplaceButton</td></tr>
<tr><td></td><td>Name: Repair<br/>ID: esri_mapping_dataSources_RepairButton</td></tr>
<tr><td><span title="esri_mapping_dataSources_SaveAsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericSaveAs32.png"></span></td><td>Name: Save As<br/>ID: esri_mapping_dataSources_SaveAsButton</td></tr>
<tr><td><span title="esri_mapping_dataSources_stopDataSourcesEditingButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Close32.png"></span></td><td>Name: Close<br/>ID: esri_mapping_dataSources_stopDataSourcesEditingButton</td></tr>
<tr><td><span title="esri_mapping_dataSources_ValidateApplyButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericApply32.png"></span></td><td>Name: Validate and Apply<br/>ID: esri_mapping_dataSources_ValidateApplyButton</td></tr>
<tr><td><span title="esri_mapping_dataSources_ValidateButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMarkBlueCircleOn32.png"></span></td><td>Name: Validate<br/>ID: esri_mapping_dataSources_ValidateButton</td></tr>
<tr><td><span title="esri_mapping_dataSources_ViewItemButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerGroup32.png"></span></td><td>Name: Item<br/>ID: esri_mapping_dataSources_ViewItemButton</td></tr>
<tr><td><span title="esri_mapping_dataSources_ViewWorkspaceButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Geodatabase32.png"></span></td><td>Name: Workspace<br/>ID: esri_mapping_dataSources_ViewWorkspaceButton</td></tr>
<tr><td></td><td>Name: Delete All Inactive Filters<br/>ID: esri_mapping_deleteAllObject3DRenderingFilters</td></tr>
<tr><td><span title="esri_mapping_deleteInteractiveAnalysisButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td><td>Name: Delete<br/>ID: esri_mapping_deleteInteractiveAnalysisButton</td></tr>
<tr><td><span title="esri_mapping_deleteStyleItemButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete<br/>ID: esri_mapping_deleteStyleItemButton</td></tr>
<tr><td><span title="esri_mapping_depthPriorityButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Bring_To_Front32.png"></span></td><td>Name: Depth Priority<br/>ID: esri_mapping_depthPriorityButton</td></tr>
<tr><td><span title="esri_mapping_designPopupsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PopupPane32.png"></span></td><td>Name: Configure Pop-ups<br/>ID: esri_mapping_designPopupsButton<br/>Condition: esri_mapping_singleMapMemberSelectedCondition</td></tr>
<tr><td></td><td>Name: Enable Location<br/>ID: esri_mapping_deviceLocation_enableMyLocationButton<br/>Condition: esri_mapping_enableMyLocationEnabledCondition</td></tr>
<tr><td></td><td>Name: Location Details<br/>ID: esri_mapping_deviceLocation_locationInfoButton<br/>Condition: esri_mapping_showLocationInfoEnabledCondition</td></tr>
<tr><td></td><td>Name: Disable Modifications<br/>ID: esri_mapping_disableModificationsButton<br/>Condition: esri_mapping_canRemoveIntegratedMeshModification</td></tr>
<tr><td></td><td>Name: Disable Pop-ups<br/>ID: esri_mapping_disablePopupsButton</td></tr>
<tr><td></td><td>Name: Display Bookmark Label<br/>ID: esri_mapping_displayBookmarkLabelInView<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_edgeSnappingButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingEdge32.png"></span></td><td>Name: Edge Snapping<br/>ID: esri_mapping_edgeSnappingButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_elementSnappingButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingElement16.png"></span></td><td>Name: Element Snapping<br/>ID: esri_mapping_elementSnappingButton<br/>Condition: esri_mapping_layoutPane</td></tr>
<tr><td><span title="esri_mapping_enableAnimationButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimBuild32.png"></span></td><td>Name: Add<br/>ID: esri_mapping_enableAnimationButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td></td><td>Name: Binning<br/>ID: esri_mapping_enableBinningButton<br/>Condition: esri_mapping_singleBinningLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: Eye-Dome Lighting<br/>ID: esri_mapping_enableEyeDomeLightingButton<br/>Condition: esri_mapping_EDLEnabledCondition</td></tr>
<tr><td></td><td>Name: Enable Lighting<br/>ID: esri_mapping_enableLightingButton</td></tr>
<tr><td></td><td>Name: Locked Ranges<br/>ID: esri_mapping_enableLockedRangesButton</td></tr>
<tr><td></td><td>Name: Enable Modifications<br/>ID: esri_mapping_enableModificationsButton<br/>Condition: esri_mapping_canRemoveIntegratedMeshModification</td></tr>
<tr><td><span title="esri_mapping_enablePopupsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/HTMLPopUpTool32.png"></span></td><td>Name: Enable Pop-ups<br/>ID: esri_mapping_enablePopupsButton</td></tr>
<tr><td><span title="esri_mapping_enableRangeButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapRange32.png"></span></td><td>Name: Active Range<br/>ID: esri_mapping_enableRangeButton<br/>Condition: esri_mapping_rangeEnabledCondition</td></tr>
<tr><td><span title="esri_mapping_enableTimeButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapTime32.png"></span></td><td>Name: Time<br/>ID: esri_mapping_enableTimeButton<br/>Condition: esri_mapping_timeEnabledCondition</td></tr>
<tr><td><span title="esri_mapping_endSnappingButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingEnd32.png"></span></td><td>Name: End Snapping<br/>ID: esri_mapping_endSnappingButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_exploreContext"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/3DNavigationTool32.png"></span></td><td>Name: Explore<br/>ID: esri_mapping_exploreContext<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td></td><td>Name: Export Bookmarks...<br/>ID: esri_mapping_exportBookmarksToFile<br/>Condition: esri_mapping_activeMapHasBookmarksCondition</td></tr>
<tr><td><span title="esri_mapping_extrudedPathFeedbackButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimFeedbackExtruded32.png"></span></td><td>Name: Extruded Path and Keyframes<br/>ID: esri_mapping_extrudedPathFeedbackButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td><span title="esri_mapping_filterByVariablesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/RasterIScientificVariables32.png"></span></td><td>Name: Variables<br/>ID: esri_mapping_filterByVariablesButton</td></tr>
<tr><td></td><td>Name: First-Person Navigation<br/>ID: esri_mapping_firstPersonModeButton<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td><span title="esri_mapping_fixedAppendTransitionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimFixedTransition32.png"></span></td><td>Name: Fixed<br/>ID: esri_mapping_fixedAppendTransitionButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td><span title="esri_mapping_fixedZoomInButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomIn_B_16.png"></span></td><td>Name: Fixed Zoom In<br/>ID: esri_mapping_fixedZoomInButton</td></tr>
<tr><td><span title="esri_mapping_fixedZoomOutButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomOut_B_16.png"></span></td><td>Name: Fixed Zoom Out<br/>ID: esri_mapping_fixedZoomOutButton</td></tr>
<tr><td><span title="esri_mapping_flashCandidateGraphic"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericFlash16.png"></span></td><td>Name: Flash<br/>ID: esri_mapping_flashCandidateGraphic</td></tr>
<tr><td><span title="esri_mapping_flashSelectedKMLPlacemarks"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericFlash16.png"></span></td><td>Name: Flash placemark<br/>ID: esri_mapping_flashSelectedKMLPlacemarks</td></tr>
<tr><td></td><td>Name: Ground to Grid Corrections<br/>ID: esri_mapping_g2gOnButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_generalGeocodeTableButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocator32.png"></span></td><td>Name: Geocode Table<br/>ID: esri_mapping_generalGeocodeTableButton</td></tr>
<tr><td></td><td>Name: Refresh Filter Values<br/>ID: esri_mapping_generateSummaryStatisticsButton</td></tr>
<tr><td><span title="esri_mapping_georeference_CloseSessionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Close32.png"></span></td><td>Name: Close Georeference<br/>ID: esri_mapping_georeference_CloseSessionButton</td></tr>
<tr><td></td><td>Name: Elevate To Ground<br/>ID: esri_mapping_georeference_ElevateToGroundButton</td></tr>
<tr><td><span title="esri_mapping_georeference_LoadControlPointsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport32.png"></span></td><td>Name: Import<br/>ID: esri_mapping_georeference_LoadControlPointsButton</td></tr>
<tr><td></td><td>Name: Move To Display<br/>ID: esri_mapping_georeference_MoveToDisplayButton</td></tr>
<tr><td><span title="esri_mapping_georeference_ResetButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditUndo_B_32.png"></span></td><td>Name: Reset<br/>ID: esri_mapping_georeference_ResetButton</td></tr>
<tr><td><span title="esri_mapping_georeference_SaveAsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td><td>Name: Save As New<br/>ID: esri_mapping_georeference_SaveAsButton</td></tr>
<tr><td><span title="esri_mapping_georeference_SaveButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericSave32.png"></span></td><td>Name: Save<br/>ID: esri_mapping_georeference_SaveButton</td></tr>
<tr><td><span title="esri_mapping_georeference_SaveToWorkspaceButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td><td>Name: Save To Workspace<br/>ID: esri_mapping_georeference_SaveToWorkspaceButton</td></tr>
<tr><td><span title="esri_mapping_georeferenceing_StartSessionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/CadGeoreferencing-32.png"></span></td><td>Name: Georeference<br/>ID: esri_mapping_georeferenceing_StartSessionButton</td></tr>
<tr><td><span title="esri_mapping_GISServerButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerGenericAdd32.png"></span></td><td>Name: GIS Server<br/>ID: esri_mapping_GISServerButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_mapping_globe3DViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGlobe32.png"></span></td><td>Name: Global<br/>ID: esri_mapping_globe3DViewButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_gotoXYControl"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoToXY32.png"></span></td><td>Name: Go To XY<br/>ID: esri_mapping_gotoXYControl<br/>Condition: esri_mapping_pane_core</td></tr>
<tr><td><span title="esri_mapping_gridOnButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/editingbackgroundgridtoggle32.png"></span></td><td>Name: Grid<br/>ID: esri_mapping_gridOnButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_groupSelectedLayersButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerGroup32.png"></span></td><td>Name: Group<br/>ID: esri_mapping_groupSelectedLayersButton<br/>Condition: esri_mapping_CanGroupSelectedLayersCondition</td></tr>
<tr><td><span title="esri_mapping_guideSnappingButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingGuide16.png"></span></td><td>Name: Guide Snapping<br/>ID: esri_mapping_guideSnappingButton<br/>Condition: esri_mapping_layoutPane</td></tr>
<tr><td><span title="esri_mapping_guideSnappingButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingGuide16.png"></span></td><td>Name: Guide Snapping<br/>ID: esri_mapping_guideSnappingButton<br/>Condition: esri_mapping_layoutPane</td></tr>
<tr><td></td><td>Name: Hide Selection<br/>ID: esri_mapping_hideSelectedFeaturesButton</td></tr>
<tr><td><span title="esri_mapping_historicalViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseConnectionTime32.png"></span></td><td>Name: Historical Moments<br/>ID: esri_mapping_historicalViewButton<br/>Condition: esri_mapping_dataSourceSelectedIsValidForChangeMomentCondition</td></tr>
<tr><td><span title="esri_mapping_hopAppendTransitionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimHopTransition32.png"></span></td><td>Name: Hop<br/>ID: esri_mapping_hopAppendTransitionButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td></td><td>Name: Ignore Range<br/>ID: esri_mapping_ignoreBookmarkRange</td></tr>
<tr><td></td><td>Name: Ignore Time<br/>ID: esri_mapping_ignoreBookmarkTime</td></tr>
<tr><td></td><td>Name: Add Modification<br/>ID: esri_mapping_IM_Layer_addModificationButton<br/>Condition: esri_mapping_canAddIntegratedMeshModification</td></tr>
<tr><td></td><td>Name: Add<br/>ID: esri_mapping_IM_Layer_addModificationButtonRibbon<br/>Condition: esri_mapping_canAddIntegratedMeshModification</td></tr>
<tr><td></td><td>Name: Clip<br/>ID: esri_mapping_IM_Layer_ClipButton<br/>Condition: esri_mapping_canRemoveIntegratedMeshModification</td></tr>
<tr><td></td><td>Name: Mask<br/>ID: esri_mapping_IM_Layer_MaskButton<br/>Condition: esri_mapping_canRemoveIntegratedMeshModification</td></tr>
<tr><td></td><td>ID: esri_mapping_IM_Layer_modificationEnabledStateButtonRibbon</td></tr>
<tr><td></td><td>Name: Remove Modification<br/>ID: esri_mapping_IM_Layer_removeModificationButton<br/>Condition: esri_mapping_canRemoveIntegratedMeshModification</td></tr>
<tr><td></td><td>Name: Remove<br/>ID: esri_mapping_IM_Layer_removeModificationButtonRibbon<br/>Condition: esri_mapping_canRemoveIntegratedMeshModification</td></tr>
<tr><td></td><td>Name: Replace<br/>ID: esri_mapping_IM_Layer_ReplaceButton<br/>Condition: esri_mapping_canRemoveIntegratedMeshModification</td></tr>
<tr><td></td><td>Name: Import Bookmarks...<br/>ID: esri_mapping_importBookmarksFromFile</td></tr>
<tr><td><span title="esri_mapping_importFileStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylxFileImport32.png"></span></td><td>Name: Import<br/>ID: esri_mapping_importFileStyleButton</td></tr>
<tr><td><span title="esri_mapping_importFileStylxButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylexFileAdd32.png"></span></td><td>Name: Add Style<br/>ID: esri_mapping_importFileStylxButton</td></tr>
<tr><td><span title="esri_mapping_importPortalStylxButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylexFileAdd32.png"></span></td><td>Name: Add Style<br/>ID: esri_mapping_importPortalStylxButton</td></tr>
<tr><td><span title="esri_mapping_importStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylxFileImport32.png"></span></td><td>Name: Import<br/>ID: esri_mapping_importStyleButton</td></tr>
<tr><td><span title="esri_mapping_importStyleRibbonButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylxFileImport32.png"></span></td><td>Name: Import Style<br/>ID: esri_mapping_importStyleRibbonButton</td></tr>
<tr><td><span title="esri_mapping_importThumbnail"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport32.png"></span></td><td>Name: Import Thumbnail<br/>ID: esri_mapping_importThumbnail</td></tr>
<tr><td></td><td>Name: Inference<br/>ID: esri_mapping_inferenceOnButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td></td><td>Name: Visible Layers<br/>ID: esri_mapping_infoAllLayersButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_infographicSettingsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ConfigureInfographics32.png"></span></td><td>Name: Configure Infographics<br/>ID: esri_mapping_infographicSettingsButton<br/>Condition: esri_mapping_infographic_signedIn_condition</td></tr>
<tr><td></td><td>Name: No Pop-ups<br/>ID: esri_mapping_infoNoneButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td></td><td>Name: Selectable Layers<br/>ID: esri_mapping_infoSelectableLayersButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td></td><td>Name: Selected in Contents<br/>ID: esri_mapping_infoSelectedTOCButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td></td><td>Name: Topmost Layer<br/>ID: esri_mapping_infoTopmostLayerButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_intersectionSnappingButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingIntersection32.png"></span></td><td>Name: Intersection Snapping<br/>ID: esri_mapping_intersectionSnappingButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td></td><td>Name: Keep at Center<br/>ID: esri_mapping_keepLocationAtCenterButton</td></tr>
<tr><td></td><td>Name: Keep within View<br/>ID: esri_mapping_keepLocationWithinViewButton</td></tr>
<tr><td><span title="esri_mapping_keyFeedbackButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimFeedbackKey32.png"></span></td><td>Name: Keyframes<br/>ID: esri_mapping_keyFeedbackButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td><span title="esri_mapping_keyPathFeedbackButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimFeedbackKeyPath32.png"></span></td><td>Name: Path and Keyframes<br/>ID: esri_mapping_keyPathFeedbackButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td><span title="esri_mapping_labelAbbreviationDictionariesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingAbbreviationDictionary16.png"></span></td><td>Name: Abbreviation Dictionaries...<br/>ID: esri_mapping_labelAbbreviationDictionariesButton<br/>Condition: esri_mapping_mapViewingMode2DCondition</td></tr>
<tr><td><span title="esri_mapping_labelClassClearScalesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerScaleClear32.png"></span></td><td>Name: Clear Limits<br/>ID: esri_mapping_labelClassClearScalesButton<br/>Condition: esri_mapping_labeledLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_labelClassCopyButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy32.png"></span></td><td>Name: Copy<br/>ID: esri_mapping_labelClassCopyButton<br/>Condition: esri_mapping_singleLabelClassSelectedCondition</td></tr>
<tr><td></td><td>Name: Create Label Class...<br/>ID: esri_mapping_labelClassCreateButton<br/>Condition: esri_mapping_singleFeatureLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: Create Label Classes From Symbology...<br/>ID: esri_mapping_labelClassCreateFromSymbologyButton<br/>Condition: esri_mapping_singleFeatureLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: Create...<br/>ID: esri_mapping_labelClassCreateSelectedButton<br/>Condition: esri_mapping_singleFeatureLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_labelClassExpressionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingTabExpression16.png"></span></td><td>Name: Expression<br/>ID: esri_mapping_labelClassExpressionButton<br/>Condition: esri_mapping_labeledLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_labelClassPasteExpressionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td><td>Name: Expression<br/>ID: esri_mapping_labelClassPasteExpressionButton</td></tr>
<tr><td><span title="esri_mapping_labelClassPasteLabelClassButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td><td>Name: All Properties<br/>ID: esri_mapping_labelClassPasteLabelClassButton</td></tr>
<tr><td><span title="esri_mapping_labelClassPasteLabelingPropsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td><td>Name: Placement Properties<br/>ID: esri_mapping_labelClassPasteLabelingPropsButton</td></tr>
<tr><td><span title="esri_mapping_labelClassPasteSQLQueryButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td><td>Name: SQL Query<br/>ID: esri_mapping_labelClassPasteSQLQueryButton</td></tr>
<tr><td><span title="esri_mapping_labelClassPasteTextSymbolButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td><td>Name: Text Symbol Properties<br/>ID: esri_mapping_labelClassPasteTextSymbolButton</td></tr>
<tr><td><span title="esri_mapping_labelClassPasteVisibilityRangeButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td><td>Name: Visibility Range<br/>ID: esri_mapping_labelClassPasteVisibilityRangeButton</td></tr>
<tr><td><span title="esri_mapping_labelClassPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingManager32.png"></span></td><td>Name: Labeling Properties...<br/>ID: esri_mapping_labelClassPropertiesButton<br/>Condition: esri_mapping_singleFeatureLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_labelClassRemoveAllButThisButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerTreeDelete32.png"></span></td><td>Name: Remove All But This<br/>ID: esri_mapping_labelClassRemoveAllButThisButton<br/>Condition: esri_mapping_singleLabelClassSelectedCondition</td></tr>
<tr><td></td><td>Name: Remove Label Class<br/>ID: esri_mapping_labelClassRemoveButton<br/>Condition: esri_mapping_singleLabelClassSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_labelClassRemoveSelectedButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerTreeDelete32.png"></span></td><td>Name: Remove<br/>ID: esri_mapping_labelClassRemoveSelectedButton<br/>Condition: esri_mapping_singleFeatureLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: Rename Label Class...<br/>ID: esri_mapping_labelClassRenameButton<br/>Condition: esri_mapping_singleLabelClassSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_labelClassSQLQueryButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SQLQuery16.png"></span></td><td>Name: SQL Query<br/>ID: esri_mapping_labelClassSQLQueryButton<br/>Condition: esri_mapping_labeledLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_labelConvertLabelsToAnnoMenuButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingConvertToAnnotation32.png"></span></td><td>Name: Convert Labels To Annotation...<br/>ID: esri_mapping_labelConvertLabelsToAnnoMenuButton<br/>Condition: esri_mapping_mapViewingMode2DCondition</td></tr>
<tr><td></td><td>Name: Convert Labels To Graphics...<br/>ID: esri_mapping_labelConvertLabelsToGraphicsMenuButton<br/>Condition: esri_mapping_mapViewingMode2DCondition</td></tr>
<tr><td><span title="esri_mapping_labelConvertLayerLabelsToAnnoMenuButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingConvertToAnnotation32.png"></span></td><td>Name: Convert Labels To Annotation...<br/>ID: esri_mapping_labelConvertLayerLabelsToAnnoMenuButton<br/>Condition: esri_mapping_singleFeatureLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: Convert Labels To Graphics...<br/>ID: esri_mapping_labelConvertLayerLabelsToGraphicsMenuButton<br/>Condition: esri_mapping_singleFeatureLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: Use Maplex Label Engine<br/>ID: esri_mapping_labelEngineButton<br/>Condition: esri_mapping_mapViewingMode2DCondition</td></tr>
<tr><td></td><td>Name: Draft Quality<br/>ID: esri_mapping_labelEngineQualityButton<br/>Condition: esri_mapping_mapViewingMode2DCondition</td></tr>
<tr><td><span title="esri_mapping_labelFeatureLayerEnableButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingOnOff32.png"></span></td><td>Name: Label<br/>ID: esri_mapping_labelFeatureLayerEnableButton<br/>Condition: esri_mapping_labeledLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_labelingOptionsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions16.png"></span></td><td>ID: esri_mapping_labelingOptionsButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_labelKeyNumberingButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingKeyNumbering16.png"></span></td><td>Name: Key Numbering...<br/>ID: esri_mapping_labelKeyNumberingButton<br/>Condition: esri_mapping_mapViewingMode2DCondition</td></tr>
<tr><td><span title="esri_mapping_labelKMLLayerEnableButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingOnOff32.png"></span></td><td>Name: Label<br/>ID: esri_mapping_labelKMLLayerEnableButton<br/>Condition: esri_mapping_labeledLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_labelLockButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingLockLabels32.png"></span></td><td>Name: Lock<br/>ID: esri_mapping_labelLockButton<br/>Condition: esri_mapping_mapViewingMode2DCondition</td></tr>
<tr><td><span title="esri_mapping_labelPauseButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingPause16.png"></span></td><td>Name: Pause<br/>ID: esri_mapping_labelPauseButton<br/>Condition: esri_mapping_mapViewingMode2DCondition</td></tr>
<tr><td><span title="esri_mapping_labelPriorityRankingButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingPriorityRanking16.png"></span></td><td>Name: Priorities...<br/>ID: esri_mapping_labelPriorityRankingButton<br/>Condition: esri_mapping_mapViewingMode2DCondition</td></tr>
<tr><td><span title="esri_mapping_labelSceneLayerEnableButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingOnOff32.png"></span></td><td>Name: Label<br/>ID: esri_mapping_labelSceneLayerEnableButton<br/>Condition: esri_mapping_labeledSceneLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: Summary...<br/>ID: esri_mapping_labelSummaryRankingButton<br/>Condition: esri_mapping_mapViewingMode2DCondition</td></tr>
<tr><td><span title="esri_mapping_labelTextSymbolDecreaseSizeButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolDecreaseSize16.png"></span></td><td>Name: Shrink Font<br/>ID: esri_mapping_labelTextSymbolDecreaseSizeButton<br/>Condition: esri_mapping_labeledLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_labelTextSymbolIncreaseSizeButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolIncreaseSize16.png"></span></td><td>Name: Grow Font<br/>ID: esri_mapping_labelTextSymbolIncreaseSizeButton<br/>Condition: esri_mapping_labeledLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_labelToAnnotationButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingConvertToAnnotation32.png"></span></td><td>Name: Labels to Annotation<br/>ID: esri_mapping_labelToAnnotationButton<br/>Condition: esri_mapping_singleFeatureLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_labelViewUnplacedButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingViewUnplaced16.png"></span></td><td>Name: View Unplaced<br/>ID: esri_mapping_labelViewUnplacedButton<br/>Condition: esri_mapping_mapViewingMode2DCondition</td></tr>
<tr><td><span title="esri_mapping_labelWeightRankingButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingWeightRanking16.png"></span></td><td>Name: Weights...<br/>ID: esri_mapping_labelWeightRankingButton<br/>Condition: esri_mapping_mapViewingMode2DCondition</td></tr>
<tr><td><span title="esri_mapping_layerClearScalesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerScaleClear32.png"></span></td><td>Name: Clear Limits<br/>ID: esri_mapping_layerClearScalesButton</td></tr>
<tr><td><span title="esri_mapping_layerDisplayFilters"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Filter32.png"></span></td><td>Name: Display Filters<br/>ID: esri_mapping_layerDisplayFilters<br/>Condition: esri_mapping_FeatureLayerIn2DMapCondition</td></tr>
<tr><td><span title="esri_mapping_layerFlickerButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EffectsFlicker32.png"></span></td><td>Name: Enable flicker for layer<br/>ID: esri_mapping_layerFlickerButton</td></tr>
<tr><td><span title="esri_mapping_linearAppendTransitionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimLinearTransition32.png"></span></td><td>Name: Linear<br/>ID: esri_mapping_linearAppendTransitionButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td><span title="esri_mapping_lineOfSightPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AttributesWindow32.png"></span></td><td>Name: Line of Sight Properties<br/>ID: esri_mapping_lineOfSightPropertiesButton</td></tr>
<tr><td><span title="esri_mapping_localFeatureCacheClearCache"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSwitch32.png"></span></td><td>Name: Clear Feature Cache<br/>ID: esri_mapping_localFeatureCacheClearCache<br/>Condition: esri_mapping_allOidTablesSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_localFeatureCacheFillCache"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSelectAll16.png"></span></td><td>Name: Cache Features<br/>ID: esri_mapping_localFeatureCacheFillCache<br/>Condition: esri_mapping_allOidTablesSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_locateReverseGeocode"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocator32.png"></span></td><td>Name: What's here?<br/>ID: esri_mapping_locateReverseGeocode<br/>Condition: esri_mapping_locateProvidersReadyToUseWithMap</td></tr>
<tr><td><span title="esri_mapping_location_panToLocationButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PanTool_B_32.png"></span></td><td>Name: Pan to Location<br/>ID: esri_mapping_location_panToLocationButton</td></tr>
<tr><td></td><td>Name: Track-up Mode<br/>ID: esri_mapping_location_trackUpOrientationButton</td></tr>
<tr><td><span title="esri_mapping_location_zoomToLocationButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomIn32.png"></span></td><td>Name: Zoom to Location<br/>ID: esri_mapping_location_zoomToLocationButton</td></tr>
<tr><td><span title="esri_mapping_lockToSelectedRastersButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLockYellow32.png"></span></td><td>Name: Lock To Selection<br/>ID: esri_mapping_lockToSelectedRastersButton</td></tr>
<tr><td><span title="esri_mapping_makeOnlySelectableLayerButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/OnlySelectableLayer32.png"></span></td><td>Name: Make this the only selectable layer<br/>ID: esri_mapping_makeOnlySelectableLayerButton<br/>Condition: esri_mapping_singleBasicFeatureLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_makeOnlySnappableLayerButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/OnlySnappableLayer32.png"></span></td><td>Name: Make this the only snappable layer<br/>ID: esri_mapping_makeOnlySnappableLayerButton<br/>Condition: esri_mapping_singleFeatureLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_ManageStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/CogWheel32.png"></span></td><td>Name: Manage<br/>ID: esri_mapping_ManageStyleButton</td></tr>
<tr><td><span title="esri_mapping_map2DViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Map32.png"></span></td><td>Name: Map<br/>ID: esri_mapping_map2DViewButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_mapContextMenuContainmentViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ContainmentMap32.png"></span></td><td>Name: Open<br/>ID: esri_mapping_mapContextMenuContainmentViewButton</td></tr>
<tr><td></td><td>Name: To Map<br/>ID: esri_mapping_mapContextMenuConvertStereoMapTo2DMapButton</td></tr>
<tr><td></td><td>Name: To Local Scene<br/>ID: esri_mapping_mapContextMenuConvertStereoMapTo3DLocalSceneButton</td></tr>
<tr><td></td><td>Name: To Global Scene<br/>ID: esri_mapping_mapContextMenuConvertStereoMapTo3DSceneButton</td></tr>
<tr><td><span title="esri_mapping_mapContextMenuConvertTo2DButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/3D2DDisplay32.png"></span></td><td>Name: To Map<br/>ID: esri_mapping_mapContextMenuConvertTo2DButton</td></tr>
<tr><td><span title="esri_mapping_mapContextMenuConvertTo3DButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/3D2DDisplay32.png"></span></td><td>Name: To Global Scene<br/>ID: esri_mapping_mapContextMenuConvertTo3DButton</td></tr>
<tr><td><span title="esri_mapping_mapContextMenuConvertToBasemapButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/BasemapMap32.png"></span></td><td>Name: To Basemap<br/>ID: esri_mapping_mapContextMenuConvertToBasemapButton</td></tr>
<tr><td></td><td>Name: To Local Scene<br/>ID: esri_mapping_mapContextMenuConvertToLocalSceneButton</td></tr>
<tr><td><span title="esri_mapping_mapContextMenuConvertToMapButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/BasemapMap32.png"></span></td><td>Name: To Map<br/>ID: esri_mapping_mapContextMenuConvertToMapButton</td></tr>
<tr><td><span title="esri_mapping_mapContextMenuGlobe3DViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGlobe32.png"></span></td><td>Name: Open Global View<br/>ID: esri_mapping_mapContextMenuGlobe3DViewButton</td></tr>
<tr><td><span title="esri_mapping_mapContextMenuMap2DViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Map32.png"></span></td><td>Name: Open<br/>ID: esri_mapping_mapContextMenuMap2DViewButton</td></tr>
<tr><td><span title="esri_mapping_mapContextMenuNetworkDiagramViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DiagramMap32.png"></span></td><td>Name: Open<br/>ID: esri_mapping_mapContextMenuNetworkDiagramViewButton</td></tr>
<tr><td><span title="esri_mapping_mapContextMenuRemoveButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete<br/>ID: esri_mapping_mapContextMenuRemoveButton</td></tr>
<tr><td><span title="esri_mapping_mapContextMenuScene3DViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcScene32.png"></span></td><td>Name: Open Local View<br/>ID: esri_mapping_mapContextMenuScene3DViewButton</td></tr>
<tr><td></td><td>Name: Open<br/>ID: esri_mapping_mapContextMenuStereoMapViewButton</td></tr>
<tr><td><span title="esri_mapping_mapMemberGeocodeTableButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocator32.png"></span></td><td>Name: Geocode Table<br/>ID: esri_mapping_mapMemberGeocodeTableButton</td></tr>
<tr><td><span title="esri_mapping_mapPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_mapping_mapPropertiesButton<br/>Condition: esri_mapping_mapSelectedCondition</td></tr>
<tr><td></td><td>Name: Printer Margin Snapping<br/>ID: esri_mapping_marginsSnappingButton<br/>Condition: esri_mapping_layoutPane</td></tr>
<tr><td><span title="esri_mapping_measureCurrentTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MeasureDistance32.png"></span></td><td>Name: Measure<br/>ID: esri_mapping_measureCurrentTool<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_midpointSnappingButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingMidpoint32.png"></span></td><td>Name: Midpoint Snapping<br/>ID: esri_mapping_midpointSnappingButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_moveCameraToInteractiveAnalysisButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomIn32.png"></span></td><td>Name: Zoom To<br/>ID: esri_mapping_moveCameraToInteractiveAnalysisButton</td></tr>
<tr><td><span title="esri_mapping_moveToInteractiveAnalysisButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMoveTool32.png"></span></td><td>Name: Move to...<br/>ID: esri_mapping_moveToInteractiveAnalysisButton</td></tr>
<tr><td><span title="esri_mapping_moveToKMLNode"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueRightArrowLongTail32.png"></span></td><td>Name: Go to camera position<br/>ID: esri_mapping_moveToKMLNode</td></tr>
<tr><td><span title="esri_mapping_navigationControl"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/NavControl32.png"></span></td><td>Name: Navigator<br/>ID: esri_mapping_navigationControl<br/>Condition: esri_mapping_pane_core</td></tr>
<tr><td><span title="esri_mapping_navigationOptionsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions16.png"></span></td><td>Name: Navigation Options<br/>ID: esri_mapping_navigationOptionsButton</td></tr>
<tr><td><span title="esri_mapping_new2DGroupLayerButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerGroupNew16.png"></span></td><td>Name: New Group Layer<br/>ID: esri_mapping_new2DGroupLayerButton</td></tr>
<tr><td><span title="esri_mapping_new3DGroupLayerButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerGroupNew16.png"></span></td><td>Name: New Group Layer<br/>ID: esri_mapping_new3DGroupLayerButton</td></tr>
<tr><td><span title="esri_mapping_newBasemapButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/BasemapNew32.png"></span></td><td>Name: New Basemap<br/>ID: esri_mapping_newBasemapButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_mapping_newColor"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ColorSelector32.png"></span></td><td>Name: Color<br/>ID: esri_mapping_newColor</td></tr>
<tr><td><span title="esri_mapping_newColorScheme"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ColorRamp32.png"></span></td><td>Name: Color Scheme<br/>ID: esri_mapping_newColorScheme</td></tr>
<tr><td></td><td>Name: Dimension Style<br/>ID: esri_mapping_newDimensionStyle</td></tr>
<tr><td></td><td>Name: Add Elevation Source<br/>ID: esri_mapping_newElevationSourceButton</td></tr>
<tr><td><span title="esri_mapping_newElevationSurfaceButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td><td>Name: Add Elevation Surface<br/>ID: esri_mapping_newElevationSurfaceButton</td></tr>
<tr><td><span title="esri_mapping_newGraphicsLayerButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerGraphics32.png"></span></td><td>Name: Add Graphics Layer<br/>ID: esri_mapping_newGraphicsLayerButton<br/>Condition: esri_mapping_addGraphicsLayersCondition</td></tr>
<tr><td><span title="esri_mapping_newGroupLayerButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerGroupNew16.png"></span></td><td>Name: New Group Layer<br/>ID: esri_mapping_newGroupLayerButton<br/>Condition: esri_mapping_CanAddGroupLayerCondition</td></tr>
<tr><td><span title="esri_mapping_newLineSymbol"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCurve32.png"></span></td><td>Name: Line Symbol<br/>ID: esri_mapping_newLineSymbol</td></tr>
<tr><td><span title="esri_mapping_newLocalSceneButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcSceneNew32.png"></span></td><td>Name: New Local Scene<br/>ID: esri_mapping_newLocalSceneButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_mapping_newMapButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapNew32.png"></span></td><td>Name: New Map<br/>ID: esri_mapping_newMapButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_mapping_newMaplexLabelPlacement"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingProperties32.png"></span></td><td>Name: Maplex Label Placement<br/>ID: esri_mapping_newMaplexLabelPlacement</td></tr>
<tr><td><span title="esri_mapping_newMeshSymbol"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/NewMeshSymbol32.png"></span></td><td>Name: Mesh Symbol<br/>ID: esri_mapping_newMeshSymbol</td></tr>
<tr><td><span title="esri_mapping_newMobileStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MobileStyleNew32.png"></span></td><td>Name: New Mobile Style<br/>ID: esri_mapping_newMobileStyleButton</td></tr>
<tr><td><span title="esri_mapping_newPointSymbol"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementMarker32.png"></span></td><td>Name: Point Symbol<br/>ID: esri_mapping_newPointSymbol</td></tr>
<tr><td><span title="esri_mapping_newPolygonSymbol"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementPolygon32.png"></span></td><td>Name: Polygon Symbol<br/>ID: esri_mapping_newPolygonSymbol</td></tr>
<tr><td><span title="esri_mapping_newSceneButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGlobeNew32.png"></span></td><td>Name: New Global Scene<br/>ID: esri_mapping_newSceneButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_mapping_newStandardLabelPlacement"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingProperties32.png"></span></td><td>Name: Standard Label Placement<br/>ID: esri_mapping_newStandardLabelPlacement</td></tr>
<tr><td></td><td>Name: New Stereo Map<br/>ID: esri_mapping_newStereoMapButton<br/>Condition: esri_mapping_openProjectAndHasIAELicCondition</td></tr>
<tr><td><span title="esri_mapping_newStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylxFileNew32.png"></span></td><td>Name: New Style<br/>ID: esri_mapping_newStyleButton</td></tr>
<tr><td></td><td>Name: New<br/>ID: esri_mapping_newStyleItemInCurrentClass</td></tr>
<tr><td><span title="esri_mapping_newTextSymbol"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementText32.png"></span></td><td>Name: Text Symbol<br/>ID: esri_mapping_newTextSymbol</td></tr>
<tr><td><span title="esri_mapping_nextExtentButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueRightArrowLongTail16.png"></span></td><td>Name: Next Extent<br/>ID: esri_mapping_nextExtentButton</td></tr>
<tr><td></td><td>Name: Remove<br/>ID: esri_mapping_offlineRemoveButton<br/>Condition: esri_mapping_mapHasAtLeastOneSyncableLayerCondition</td></tr>
<tr><td></td><td>Name: Sync<br/>ID: esri_mapping_offlineSyncButton<br/>Condition: esri_mapping_mapHasAtLeastOneSyncableLayerCondition</td></tr>
<tr><td></td><td>Name: Build Definition Query<br/>ID: esri_mapping_openDefQueryButton<br/>Condition: esri_mapping_queryDefSupportedSingleLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: Elevation<br/>ID: esri_mapping_openLayerElevationPropertyPageButton<br/>Condition: esri_mapping_singleVoxelLayerSelectedInLocalSceneCondition</td></tr>
<tr><td></td><td>Name: Share and Download Options<br/>ID: esri_mapping_openLocationOptionsButton</td></tr>
<tr><td></td><td>Name: Range<br/>ID: esri_mapping_openRangeDefinitionPageButton<br/>Condition: esri_mapping_imageServiceAndMosaicLayerSelectedCondition</td></tr>
<tr><td></td><td>ID: esri_mapping_openRasterMosaicRulePageButton<br/>Condition: esri_mapping_dynamicImageServiceLayerWithTableSelectedCondition</td></tr>
<tr><td></td><td>ID: esri_mapping_openRasterProcessingTemplatesPageButton<br/>Condition: esri_mapping_renderingRulesSupportedCondition</td></tr>
<tr><td></td><td>Name: Selection Options<br/>ID: esri_mapping_openSelectionOptionsButton</td></tr>
<tr><td><span title="esri_mapping_openWebMapFromFileButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapNew32.png"></span></td><td>Name: Add Web Map<br/>ID: esri_mapping_openWebMapFromFileButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: Page Snapping<br/>ID: esri_mapping_pageSnappingButton<br/>Condition: esri_mapping_layoutPane</td></tr>
<tr><td><span title="esri_mapping_panToCandidateLocation"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PanTool_B_32.png"></span></td><td>Name: Pan To<br/>ID: esri_mapping_panToCandidateLocation</td></tr>
<tr><td><span title="esri_mapping_panToLayerSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionPanToSelected32.png"></span></td><td>Name: Pan To Selection<br/>ID: esri_mapping_panToLayerSelectionButton<br/>Condition: esri_mapping_selectionSupportedLayersSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_panToSelectedKMLFeatures"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PanTool_B_32.png"></span></td><td>Name: Pan to node<br/>ID: esri_mapping_panToSelectedKMLFeatures</td></tr>
<tr><td><span title="esri_mapping_panToSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionPanToSelected32.png"></span></td><td>Name: Pan To Selection<br/>ID: esri_mapping_panToSelectionButton</td></tr>
<tr><td><span title="esri_mapping_PasteElevationSurfaceButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td><td>Name: Paste<br/>ID: esri_mapping_PasteElevationSurfaceButton<br/>Condition: esri_mapping_PasteElevationSurfacesSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_pasteLayersIntoGroupButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td><td>Name: Paste<br/>ID: esri_mapping_pasteLayersIntoGroupButton<br/>Condition: esri_mapping_pasteLayersIntoGroupCondition</td></tr>
<tr><td><span title="esri_mapping_pasteLayersIntoMapButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td><td>Name: Paste<br/>ID: esri_mapping_pasteLayersIntoMapButton<br/>Condition: esri_mapping_pasteLayersIntoMapCondition</td></tr>
<tr><td><span title="esri_mapping_pasteSourcesIntoSurfaceButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td><td>Name: Paste<br/>ID: esri_mapping_pasteSourcesIntoSurfaceButton<br/>Condition: esri_mapping_PasteElevationSourceSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_pasteStyleItemButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td><td>Name: Paste<br/>ID: esri_mapping_pasteStyleItemButton</td></tr>
<tr><td><span title="esri_mapping_pathFeedbackButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimFeedbackPath32.png"></span></td><td>Name: Path<br/>ID: esri_mapping_pathFeedbackButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td></td><td>Name: Label Placement Properties<br/>ID: esri_mapping_placementPropertiesButton</td></tr>
<tr><td><span title="esri_mapping_pointSnappingButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingPoint32.png"></span></td><td>Name: Point Snapping<br/>ID: esri_mapping_pointSnappingButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_prevExtentButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueLeftArrowLongTail16.png"></span></td><td>Name: Previous Extent<br/>ID: esri_mapping_prevExtentButton</td></tr>
<tr><td><span title="esri_mapping_ProfileFinishButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark32.png"></span></td><td>Name: Finish Profile<br/>ID: esri_mapping_ProfileFinishButton</td></tr>
<tr><td><span title="esri_mapping_ProfileMoveAwayButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlackArrowUpLongTail32.png"></span></td><td>Name: Move Away<br/>ID: esri_mapping_ProfileMoveAwayButton</td></tr>
<tr><td></td><td>Name: Move and Rotate Profile<br/>ID: esri_mapping_ProfileMoveRotateButton</td></tr>
<tr><td></td><td>Name: Move Towards<br/>ID: esri_mapping_ProfileMoveTowardsButton</td></tr>
<tr><td><span title="esri_mapping_ProfileScaleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingScaleTool32.png"></span></td><td>Name: Scale Profile<br/>ID: esri_mapping_ProfileScaleButton</td></tr>
<tr><td><span title="esri_mapping_projectSettingsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions16.png"></span></td><td>Name: Settings<br/>ID: esri_mapping_projectSettingsButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: Background<br/>ID: esri_mapping_rasterBackground</td></tr>
<tr><td><span title="esri_mapping_rasterClearLayerSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionClearSelected32.png"></span></td><td>Name: Clear<br/>ID: esri_mapping_rasterClearLayerSelectionButton<br/>Condition: esri_mapping_selectionSupportedLayersSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_rasterLayerHistogramButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/RasterImageDisplayStretchType32.png"></span></td><td>Name: Stretch Type<br/>ID: esri_mapping_rasterLayerHistogramButton</td></tr>
<tr><td><span title="esri_mapping_rasterLayerSymbologyButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology32.png"></span></td><td>Name: Symbology<br/>ID: esri_mapping_rasterLayerSymbologyButton<br/>Condition: esri_mapping_allRasterLayersSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_rasterMnuViewOneToOne"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/RasterImageAnalysisZoomOnetoOne32.png"></span></td><td>Name: Zoom To Source Resolution<br/>ID: esri_mapping_rasterMnuViewOneToOne</td></tr>
<tr><td><span title="esri_mapping_rasterSelectAllLayerSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectAll32.png"></span></td><td>Name: All<br/>ID: esri_mapping_rasterSelectAllLayerSelectionButton<br/>Condition: esri_mapping_selectionSupportedLayersSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_rasterViewNorthUp"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/RasterImageNorthUp32.png"></span></td><td>Name: North<br/>ID: esri_mapping_rasterViewNorthUp</td></tr>
<tr><td><span title="esri_mapping_rasterViewTopUp"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/RasterImageTopUp32.png"></span></td><td>Name: Up<br/>ID: esri_mapping_rasterViewTopUp</td></tr>
<tr><td><span title="esri_mapping_refreshKMLLayerButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/KMLFileRefresh32.png"></span></td><td>Name: Refresh<br/>ID: esri_mapping_refreshKMLLayerButton</td></tr>
<tr><td><span title="esri_mapping_removeBandCombinationButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Remove<br/>ID: esri_mapping_removeBandCombinationButton</td></tr>
<tr><td></td><td>Name: Remove<br/>ID: esri_mapping_RemoveElevationSourceButton</td></tr>
<tr><td><span title="esri_mapping_RemoveElevationSurfaceButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Remove<br/>ID: esri_mapping_RemoveElevationSurfaceButton<br/>Condition: esri_mapping_IsGroundSurfaceSelectedCondition</td></tr>
<tr><td></td><td>Name: Remove Pop-up Source<br/>ID: esri_mapping_removePopupSourceButton</td></tr>
<tr><td><span title="esri_mapping_removeSelectedDataSourceButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerTreeDelete32.png"></span></td><td>Name: Remove<br/>ID: esri_mapping_removeSelectedDataSourceButton<br/>Condition: esri_mapping_canRemoveSelectedLayersCondition</td></tr>
<tr><td><span title="esri_mapping_removeSelectedLayersButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerTreeDelete32.png"></span></td><td>Name: Remove<br/>ID: esri_mapping_removeSelectedLayersButton<br/>Condition: esri_mapping_canRemoveSelectedLayersCondition</td></tr>
<tr><td><span title="esri_mapping_removeSelectedLinkChartLinkSetsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td><td>Name: Remove<br/>ID: esri_mapping_removeSelectedLinkChartLinkSetsButton</td></tr>
<tr><td><span title="esri_mapping_removeSelectedLinkChartNodeSetsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td><td>Name: Remove<br/>ID: esri_mapping_removeSelectedLinkChartNodeSetsButton</td></tr>
<tr><td><span title="esri_mapping_removeSelectedLinkChartsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td><td>Name: Remove<br/>ID: esri_mapping_removeSelectedLinkChartsButton</td></tr>
<tr><td><span title="esri_mapping_removeSelectedStandaloneTablesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td><td>Name: Remove<br/>ID: esri_mapping_removeSelectedStandaloneTablesButton<br/>Condition: esri_mapping_topLevelOnlyStandaloneTableSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_removeSelectedStandaloneVideosButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td><td>Name: Remove<br/>ID: esri_mapping_removeSelectedStandaloneVideosButton</td></tr>
<tr><td><span title="esri_mapping_removeSelectedTimelineLayersButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td><td>Name: Remove<br/>ID: esri_mapping_removeSelectedTimelineLayersButton</td></tr>
<tr><td><span title="esri_mapping_removeSelectedTimelinesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td><td>Name: Remove<br/>ID: esri_mapping_removeSelectedTimelinesButton</td></tr>
<tr><td></td><td>Name: By Name<br/>ID: esri_mapping_reorderLayersByNameMenuButton</td></tr>
<tr><td></td><td>Name: By Type<br/>ID: esri_mapping_reorderLayersByTypeMenuButton</td></tr>
<tr><td><span title="esri_mapping_reselectPrimaryButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ReselectPrimaryRasters32.png"></span></td><td>Name: Deselect overviews<br/>ID: esri_mapping_reselectPrimaryButton</td></tr>
<tr><td><span title="esri_mapping_rotateToInteractiveAnalysisButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRotateTool32.png"></span></td><td>Name: Rotate to...<br/>ID: esri_mapping_rotateToInteractiveAnalysisButton</td></tr>
<tr><td><span title="esri_mapping_saveToStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td><td>Name: Save to Style<br/>ID: esri_mapping_saveToStyleButton</td></tr>
<tr><td><span title="esri_mapping_scene3DViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcScene32.png"></span></td><td>Name: Local<br/>ID: esri_mapping_scene3DViewButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td></td><td>Name: Planar Navigation<br/>ID: esri_mapping_screenPlanePanButton<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td><span title="esri_mapping_selectAllLayerSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectAll32.png"></span></td><td>Name: Select All<br/>ID: esri_mapping_selectAllLayerSelectionButton<br/>Condition: esri_mapping_selectionSupportedLayersSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_selectAllSceneLayerSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectAll32.png"></span></td><td>Name: Select All<br/>ID: esri_mapping_selectAllSceneLayerSelectionButton<br/>Condition: esri_mapping_selectionSupportedSceneLayersSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_selectAllStandaloneTableSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectAll32.png"></span></td><td>Name: Select All<br/>ID: esri_mapping_selectAllStandaloneTableSelectionButton<br/>Condition: esri_mapping_standaloneTableSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_selectAllTableRecordsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSelectAll16.png"></span></td><td>Name: All<br/>ID: esri_mapping_selectAllTableRecordsButton<br/>Condition: esri_mapping_allOidTablesSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_selectContext"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectTool32.png"></span></td><td>Name: Select Features<br/>ID: esri_mapping_selectContext<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_selectedAnnotationSubLayerPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_mapping_selectedAnnotationSubLayerPropertiesButton<br/>Condition: esri_mapping_onlyAnnotationSubLayersSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_selectedBinningLayerPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_mapping_selectedBinningLayerPropertiesButton<br/>Condition: esri_mapping_singleBinningLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_selectedElevationSourcePropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_mapping_selectedElevationSourcePropertiesButton</td></tr>
<tr><td></td><td>Name: Attribute Rules<br/>ID: esri_mapping_selectedLayerAttributeRulesViewButton<br/>Condition: esri_mapping_selectionSupportsAttributeRulesView</td></tr>
<tr><td></td><td>Name: Contingent Values<br/>ID: esri_mapping_selectedLayerContingentValuesViewButton<br/>Condition: esri_mapping_selectionSupportsContingentValues</td></tr>
<tr><td><span title="esri_mapping_selectedLayerDomainsViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainsView32.png"></span></td><td>Name: Domains<br/>ID: esri_mapping_selectedLayerDomainsViewButton<br/>Condition: esri_mapping_selectionSupportsDesignViewDomains</td></tr>
<tr><td><span title="esri_mapping_selectedLayerFieldsGroupDialogButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainsView32.png"></span></td><td>Name: Field Groups<br/>ID: esri_mapping_selectedLayerFieldsGroupDialogButton<br/>Condition: esri_mapping_selectionSupportsDesignViewDomains</td></tr>
<tr><td><span title="esri_mapping_selectedLayerFieldsViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView32.png"></span></td><td>Name: Fields<br/>ID: esri_mapping_selectedLayerFieldsViewButton<br/>Condition: esri_mapping_selectionSupportsDesignView</td></tr>
<tr><td><span title="esri_mapping_selectedLayerPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_mapping_selectedLayerPropertiesButton<br/>Condition: esri_mapping_layerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_selectedLayerSubtypesViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSubtypesView32.png"></span></td><td>Name: Subtypes<br/>ID: esri_mapping_selectedLayerSubtypesViewButton<br/>Condition: esri_mapping_selectionSupportsDesignViewSubtypes</td></tr>
<tr><td><span title="esri_mapping_selectedLayerSymbologyButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology32.png"></span></td><td>Name: Symbology<br/>ID: esri_mapping_selectedLayerSymbologyButton<br/>Condition: esri_mapping_LayersWithSymbologySelectedCondition</td></tr>
<tr><td><span title="esri_mapping_selectedLinkChartLinkSetPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_mapping_selectedLinkChartLinkSetPropertiesButton<br/>Condition: esri_mapping_linkChartRelationshipSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_selectedLinkChartNodeSetPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_mapping_selectedLinkChartNodeSetPropertiesButton<br/>Condition: esri_mapping_linkChartEntitySelectedCondition</td></tr>
<tr><td><span title="esri_mapping_selectedLinkChartPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_mapping_selectedLinkChartPropertiesButton<br/>Condition: esri_mapping_linkChartSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_selectedTablePropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_mapping_selectedTablePropertiesButton<br/>Condition: esri_mapping_standaloneTableSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_selectedTimelineLayerPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_mapping_selectedTimelineLayerPropertiesButton<br/>Condition: esri_mapping_timelineSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_selectedTimelinePropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_mapping_selectedTimelinePropertiesButton<br/>Condition: esri_mapping_timelineSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_selectedVideoPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_mapping_selectedVideoPropertiesButton<br/>Condition: esri_mapping_standaloneVideoSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_selectLasPointsContext"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectTool32.png"></span></td><td>Name: Select Features<br/>ID: esri_mapping_selectLasPointsContext<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_selectVisibleLayerSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectAll32.png"></span></td><td>Name: Select Visible Features<br/>ID: esri_mapping_selectVisibleLayerSelectionButton<br/>Condition: esri_mapping_selectionSupportedLayersSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_selectVisibleRastersButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectVisibleRasters32.png"></span></td><td>Name: Visible<br/>ID: esri_mapping_selectVisibleRastersButton</td></tr>
<tr><td><span title="esri_mapping_sendBackwardButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Send_Backward32.png"></span></td><td>Name: Send Backward<br/>ID: esri_mapping_sendBackwardButton</td></tr>
<tr><td><span title="esri_mapping_sendToBackButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Send_To_Back32.png"></span></td><td>Name: Send To Back<br/>ID: esri_mapping_sendToBackButton</td></tr>
<tr><td><span title="esri_mapping_SetDataSourceContextMenuItem"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseBeingEdited32.png"></span></td><td>Name: Set Data Source<br/>ID: esri_mapping_SetDataSourceContextMenuItem<br/>Condition: esri_mapping_singleMapMemberSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_SetMapReferenceScale"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapReferenceScale32.png"></span></td><td>Name: Set Reference Scale<br/>ID: esri_mapping_SetMapReferenceScale</td></tr>
<tr><td></td><td>Name: Set Pop-up Source<br/>ID: esri_mapping_setPopupSourceButton</td></tr>
<tr><td></td><td>Name: Show Descriptions<br/>ID: esri_mapping_showBookmarkDescription</td></tr>
<tr><td><span title="esri_mapping_showBookmarksWindow"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/BookmarkDockWindow32.png"></span></td><td>Name: Manage Bookmarks<br/>ID: esri_mapping_showBookmarksWindow</td></tr>
<tr><td><span title="esri_mapping_showCandidateDetails"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/HTMLPopUpTool32.png"></span></td><td>Name: Show Details<br/>ID: esri_mapping_showCandidateDetails</td></tr>
<tr><td></td><td>Name: Data Source<br/>ID: esri_mapping_showDataSourceTOC</td></tr>
<tr><td></td><td>Name: Drawing Order<br/>ID: esri_mapping_showDrawingOrderTOC</td></tr>
<tr><td></td><td>Name: Show Hidden<br/>ID: esri_mapping_showHiddenFeaturesButton</td></tr>
<tr><td></td><td>Name: Perspective Imagery<br/>ID: esri_mapping_showImageSpaceItemsTOC</td></tr>
<tr><td><span title="esri_mapping_showKMLPopup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/HTMLPopUpTool32.png"></span></td><td>Name: Show Pop-up<br/>ID: esri_mapping_showKMLPopup</td></tr>
<tr><td></td><td>Name: Labeling<br/>ID: esri_mapping_showLabelingTOC</td></tr>
<tr><td><span title="esri_mapping_showLayerBinsSymbologyDockPane"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology32.png"></span></td><td>Name: Symbology<br/>ID: esri_mapping_showLayerBinsSymbologyDockPane<br/>Condition: esri_mapping_EnableDrawingCondition</td></tr>
<tr><td><span title="esri_mapping_showLayerSymbologyDockPane"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology32.png"></span></td><td>Name: Symbology<br/>ID: esri_mapping_showLayerSymbologyDockPane<br/>Condition: esri_mapping_EnableDrawingCondition</td></tr>
<tr><td><span title="esri_mapping_showLocateDockPane"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Find32.png"></span></td><td>Name: Locate<br/>ID: esri_mapping_showLocateDockPane<br/>Condition: esri_mapping_locateProvidersReadyToUseWithMap</td></tr>
<tr><td></td><td>Name: Ortho Mapping<br/>ID: esri_mapping_showOrthoMappingTOC</td></tr>
<tr><td><span title="esri_mapping_showPointCloudLayerSymbologyDockPane"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology32.png"></span></td><td>Name: Symbology<br/>ID: esri_mapping_showPointCloudLayerSymbologyDockPane</td></tr>
<tr><td><span title="esri_mapping_showProjectDockPane"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectWindow32.png"></span></td><td>Name: Project<br/>ID: esri_mapping_showProjectDockPane<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: Selection<br/>ID: esri_mapping_showSelectionTOC</td></tr>
<tr><td></td><td>Name: Snapping<br/>ID: esri_mapping_showSnappingTOC</td></tr>
<tr><td></td><td>Name: Simulate Overprint<br/>ID: esri_mapping_simulateOverprint</td></tr>
<tr><td><span title="esri_mapping_singleSelectedLayerPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_mapping_singleSelectedLayerPropertiesButton<br/>Condition: esri_mapping_singleLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_sliceBoxPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AttributesWindow32.png"></span></td><td>Name: Slice Properties<br/>ID: esri_mapping_sliceBoxPropertiesButton</td></tr>
<tr><td><span title="esri_mapping_sliceCylinderPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AttributesWindow32.png"></span></td><td>Name: Slice Properties<br/>ID: esri_mapping_sliceCylinderPropertiesButton</td></tr>
<tr><td><span title="esri_mapping_SliceDeleteButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete Slice<br/>ID: esri_mapping_SliceDeleteButton</td></tr>
<tr><td><span title="esri_mapping_SliceMoveButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMoveTool32.png"></span></td><td>Name: Move Slice<br/>ID: esri_mapping_SliceMoveButton</td></tr>
<tr><td></td><td>Name: Move and Rotate Slice<br/>ID: esri_mapping_SliceMoveRotateButton</td></tr>
<tr><td><span title="esri_mapping_SliceOkButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark32.png"></span></td><td>Name: Accept Slice<br/>ID: esri_mapping_SliceOkButton</td></tr>
<tr><td><span title="esri_mapping_sliceRectPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AttributesWindow32.png"></span></td><td>Name: Slice Properties<br/>ID: esri_mapping_sliceRectPropertiesButton</td></tr>
<tr><td><span title="esri_mapping_SliceRotateButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRotateTool32.png"></span></td><td>Name: Rotate Slice<br/>ID: esri_mapping_SliceRotateButton</td></tr>
<tr><td><span title="esri_mapping_SliceScaleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingScaleTool32.png"></span></td><td>Name: Scale Slice<br/>ID: esri_mapping_SliceScaleButton</td></tr>
<tr><td><span title="esri_mapping_sliceSpherePropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AttributesWindow32.png"></span></td><td>Name: Slice Properties<br/>ID: esri_mapping_sliceSpherePropertiesButton</td></tr>
<tr><td><span title="esri_mapping_snappingOnButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ContentsWindowListBySnapping32.png"></span></td><td>Name: Snapping<br/>ID: esri_mapping_snappingOnButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_snappingOptionsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions32.png"></span></td><td>Name: Snapping Options<br/>ID: esri_mapping_snappingOptionsButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_snappingToggleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ContentsWindowListBySnapping32.png"></span></td><td>Name: Snapping<br/>ID: esri_mapping_snappingToggleButton</td></tr>
<tr><td></td><td>Name: Exploratory 3D Analysis<br/>ID: esri_mapping_startInteractiveAnalysisButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td><span title="esri_mapping_steppedAppendTransitionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimSteppedTransition32.png"></span></td><td>Name: Stepped<br/>ID: esri_mapping_steppedAppendTransitionButton<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td></td><td>Name: Discard Observations<br/>ID: esri_mapping_streamingDataDiscardObservationsButton<br/>Condition: esri_mapping_singleFeatureLayerSelectedCondition</td></tr>
<tr><td></td><td>ID: esri_mapping_streamingDataPropertiesButton<br/>Condition: esri_mapping_streamLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: Start Stream<br/>ID: esri_mapping_streamingDataStartStreamButton<br/>Condition: esri_mapping_singleFeatureLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: Stop Stream<br/>ID: esri_mapping_streamingDataStopStreamButton<br/>Condition: esri_mapping_singleFeatureLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_styleSortByCategory"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td><td>Name: By Category<br/>ID: esri_mapping_styleSortByCategory</td></tr>
<tr><td><span title="esri_mapping_styleSortByID"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td><td>Name: By ID<br/>ID: esri_mapping_styleSortByID</td></tr>
<tr><td><span title="esri_mapping_styleSortByName"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SortAscendingAZ32.png"></span></td><td>Name: By Name<br/>ID: esri_mapping_styleSortByName</td></tr>
<tr><td><span title="esri_mapping_StyleUnreferenceButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td><td>Name: Remove<br/>ID: esri_mapping_StyleUnreferenceButton</td></tr>
<tr><td><span title="esri_mapping_switchLayerSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSwitch32.png"></span></td><td>Name: Switch Selection<br/>ID: esri_mapping_switchLayerSelectionButton<br/>Condition: esri_mapping_selectionSupportedLayersSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_switchStandaloneTableSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSwitch32.png"></span></td><td>Name: Switch Selection<br/>ID: esri_mapping_switchStandaloneTableSelectionButton<br/>Condition: esri_mapping_standaloneTableSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_switchTableRecordSelection"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSwitch16.png"></span></td><td>Name: Switch<br/>ID: esri_mapping_switchTableRecordSelection<br/>Condition: esri_mapping_allOidTablesSelectedCondition</td></tr>
<tr><td></td><td>Name: Symbol Layers<br/>ID: esri_mapping_symbolLayersButton<br/>Condition: esri_mapping_only2DFeatureLayersSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_syncCenterAndScaleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SyncExtent32.png"></span></td><td>Name: Center And Scale<br/>ID: esri_mapping_syncCenterAndScaleButton</td></tr>
<tr><td><span title="esri_mapping_syncCenterButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SyncCenter32.png"></span></td><td>Name: Center<br/>ID: esri_mapping_syncCenterButton</td></tr>
<tr><td><span title="esri_mapping_syncNoCenterButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericButtonNull32.png"></span></td><td>Name: None<br/>ID: esri_mapping_syncNoCenterButton</td></tr>
<tr><td><span title="esri_mapping_SyncStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOnlineSync16.png"></span></td><td>Name: Sync<br/>ID: esri_mapping_SyncStyleButton</td></tr>
<tr><td><span title="esri_mapping_syncTimeButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SyncTime32.png"></span></td><td>Name: Time<br/>ID: esri_mapping_syncTimeButton</td></tr>
<tr><td><span title="esri_mapping_tangentSnappingButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingTangent32.png"></span></td><td>Name: Tangent Snapping<br/>ID: esri_mapping_tangentSnappingButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td></td><td>Name: Text Symbol<br/>ID: esri_mapping_textSymbolButton</td></tr>
<tr><td><span title="esri_mapping_textSymbolMoreButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More ...<br/>ID: esri_mapping_textSymbolMoreButton</td></tr>
<tr><td></td><td>Name: Use Service Cache<br/>ID: esri_mapping_toggleImageServiceViewMode</td></tr>
<tr><td></td><td>Name: Ungroup<br/>ID: esri_mapping_ungroupSelectedLayerButton<br/>Condition: esri_mapping_canUngroupLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_UpgradeStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericUpgrade32.png"></span></td><td>Name: Upgrade<br/>ID: esri_mapping_UpgradeStyleButton</td></tr>
<tr><td><span title="esri_mapping_versionViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/VersionManager32.png"></span></td><td>Name: Manage Versions<br/>ID: esri_mapping_versionViewButton<br/>Condition: esri_mapping_itemSelectedIsVersionableCondition</td></tr>
<tr><td><span title="esri_mapping_vertexSnappingButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingVertex32.png"></span></td><td>Name: Vertex Snapping<br/>ID: esri_mapping_vertexSnappingButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_viewDomePropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AttributesWindow32.png"></span></td><td>Name: View Dome Properties<br/>ID: esri_mapping_viewDomePropertiesButton</td></tr>
<tr><td><span title="esri_mapping_viewshedPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AttributesWindow32.png"></span></td><td>Name: Viewshed Properties<br/>ID: esri_mapping_viewshedPropertiesButton</td></tr>
<tr><td></td><td>Name: Turn Off<br/>ID: esri_mapping_visibilityOffSelectedLayersButton<br/>Condition: esri_mapping_CanTurnOffLayerVisibility</td></tr>
<tr><td></td><td>Name: Turn On<br/>ID: esri_mapping_visibilityOnSelectedLayersButton<br/>Condition: esri_mapping_CanTurnOnLayerVisibility</td></tr>
<tr><td><span title="esri_mapping_voxelDeleteSliceOrDynamicSectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete<br/>ID: esri_mapping_voxelDeleteSliceOrDynamicSectionButton<br/>Condition: esri_license_AdvancedLicenseCondition</td></tr>
<tr><td></td><td>Name: Horizontal Section<br/>ID: esri_mapping_voxelDynamicSection_CreateHorizontalButton<br/>Condition: esri_license_AdvancedLicenseCondition</td></tr>
<tr><td></td><td>Name: Vertical Section<br/>ID: esri_mapping_voxelDynamicSection_CreateVerticalButton<br/>Condition: esri_license_AdvancedLicenseCondition</td></tr>
<tr><td></td><td>Name: Duplicate Section<br/>ID: esri_mapping_voxelDynamicSection_duplicateButton<br/>Condition: esri_mapping_singleVoxelLayerSelectedInLocalSceneCondition</td></tr>
<tr><td><span title="esri_mapping_voxelDynamicSection_editButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchTool32.png"></span></td><td>Name: Edit<br/>ID: esri_mapping_voxelDynamicSection_editButton<br/>Condition: esri_mapping_singleVoxelLayerSelectedInLocalSceneCondition</td></tr>
<tr><td><span title="esri_mapping_voxelDynamicSection_lockButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLockYellow32.png"></span></td><td>Name: Lock Section<br/>ID: esri_mapping_voxelDynamicSection_lockButton<br/>Condition: esri_mapping_singleVoxelLayerSelectedInLocalSceneCondition</td></tr>
<tr><td><span title="esri_mapping_voxelDynamicSection_removeButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Remove<br/>ID: esri_mapping_voxelDynamicSection_removeButton<br/>Condition: esri_mapping_singleVoxelLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: Edit<br/>ID: esri_mapping_voxelIsosurface_editButton<br/>Condition: esri_mapping_singleVoxelLayerSelectedInLocalSceneCondition</td></tr>
<tr><td><span title="esri_mapping_voxelIsosurface_lockColorButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolColorLocked32.png"></span></td><td>Name: Lock Color<br/>ID: esri_mapping_voxelIsosurface_lockColorButton<br/>Condition: esri_mapping_singleVoxelLayerSelectedInLocalSceneCondition</td></tr>
<tr><td><span title="esri_mapping_voxelIsosurface_removeButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Remove<br/>ID: esri_mapping_voxelIsosurface_removeButton<br/>Condition: esri_mapping_singleVoxelLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_voxelIsosurfaceContainer_removeAllButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Remove All Isosurfaces<br/>ID: esri_mapping_voxelIsosurfaceContainer_removeAllButton<br/>Condition: esri_mapping_singleVoxelLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: Create Isosurface<br/>ID: esri_mapping_voxelLayer_createIsosurfaceButton<br/>Condition: esri_mapping_singleVoxelLayerSelectedInLocalSceneCondition</td></tr>
<tr><td></td><td>Name: Slice and Section<br/>ID: esri_mapping_voxelLayer_exploreButton<br/>Condition: esri_mapping_singleVoxelLayerSelectedInLocalSceneCondition</td></tr>
<tr><td></td><td>Name: Create Section<br/>ID: esri_mapping_voxelSectionsContainer_createButton<br/>Condition: esri_mapping_singleVoxelLayerSelectedInLocalSceneCondition</td></tr>
<tr><td><span title="esri_mapping_voxelSectionsContainer_removeAllButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Remove All Sections<br/>ID: esri_mapping_voxelSectionsContainer_removeAllButton<br/>Condition: esri_mapping_singleVoxelLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: Create Slice<br/>ID: esri_mapping_voxelSlice_createButton<br/>Condition: esri_mapping_singleVoxelLayerSelectedInLocalSceneCondition</td></tr>
<tr><td></td><td>Name: Horizontal Slice<br/>ID: esri_mapping_voxelSlice_CreateHorizontalButton<br/>Condition: esri_license_AdvancedLicenseCondition</td></tr>
<tr><td></td><td>Name: Vertical Slice<br/>ID: esri_mapping_voxelSlice_CreateVerticalButton<br/>Condition: esri_license_AdvancedLicenseCondition</td></tr>
<tr><td><span title="esri_mapping_voxelSlice_editButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchTool32.png"></span></td><td>Name: Edit<br/>ID: esri_mapping_voxelSlice_editButton<br/>Condition: esri_mapping_singleVoxelLayerSelectedInLocalSceneCondition</td></tr>
<tr><td><span title="esri_mapping_voxelSlice_FlipButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRotateFlipHorizontal32.png"></span></td><td>Name: Flip<br/>ID: esri_mapping_voxelSlice_FlipButton<br/>Condition: esri_license_AdvancedLicenseCondition</td></tr>
<tr><td></td><td>Name: Push or Pull<br/>ID: esri_mapping_voxelSlice_MoveButton<br/>Condition: esri_license_AdvancedLicenseCondition</td></tr>
<tr><td></td><td>Name: Orient<br/>ID: esri_mapping_voxelSlice_OrientButton<br/>Condition: esri_license_AdvancedLicenseCondition</td></tr>
<tr><td><span title="esri_mapping_voxelSlice_removeButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Remove<br/>ID: esri_mapping_voxelSlice_removeButton<br/>Condition: esri_mapping_singleVoxelLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: Tilt<br/>ID: esri_mapping_voxelSlice_TiltButton<br/>Condition: esri_license_AdvancedLicenseCondition</td></tr>
<tr><td><span title="esri_mapping_voxelSliceContainer_removeAllButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Remove All Slices<br/>ID: esri_mapping_voxelSliceContainer_removeAllButton<br/>Condition: esri_mapping_singleVoxelLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: Duplicate Section<br/>ID: esri_mapping_voxelStaticSection_duplicateButton<br/>Condition: esri_mapping_singleVoxelLayerSelectedInLocalSceneCondition</td></tr>
<tr><td><span title="esri_mapping_voxelStaticSection_removeButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Remove<br/>ID: esri_mapping_voxelStaticSection_removeButton<br/>Condition: esri_mapping_singleVoxelLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_voxelStaticSection_unlockButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericUnLockYellow32.png"></span></td><td>Name: Unlock Section<br/>ID: esri_mapping_voxelStaticSection_unlockButton<br/>Condition: esri_mapping_singleVoxelLayerSelectedInLocalSceneCondition</td></tr>
<tr><td></td><td>Name: Zoom To Locked Section<br/>ID: esri_mapping_voxelStaticSection_ZoomToButton<br/>Condition: esri_mapping_singleVoxelLayerSelectedInLocalSceneConditionEx</td></tr>
<tr><td><span title="esri_mapping_voxelStaticSectionContainer_removeAllButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Remove All Sections<br/>ID: esri_mapping_voxelStaticSectionContainer_removeAllButton<br/>Condition: esri_mapping_singleVoxelLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_zoomFullButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFullExtent16.png"></span></td><td>Name: Zoom Full Extent<br/>ID: esri_mapping_zoomFullButton</td></tr>
<tr><td><span title="esri_mapping_zoomToCandidateLocation"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomGeneric32.png"></span></td><td>Name: Zoom To<br/>ID: esri_mapping_zoomToCandidateLocation</td></tr>
<tr><td><span title="esri_mapping_ZoomToElevationSourceButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerZoomTo16.png"></span></td><td>Name: Zoom To Elevation Source<br/>ID: esri_mapping_ZoomToElevationSourceButton</td></tr>
<tr><td><span title="esri_mapping_ZoomToElevationSurfaceButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerZoomTo16.png"></span></td><td>Name: Zoom To Elevation Surface<br/>ID: esri_mapping_ZoomToElevationSurfaceButton</td></tr>
<tr><td><span title="esri_mapping_zoomToLayerSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionZoomToSelected32.png"></span></td><td>Name: Zoom To Selection<br/>ID: esri_mapping_zoomToLayerSelectionButton<br/>Condition: esri_mapping_selectionSupportedLayersSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_zoomToMakeVisibleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerZoomToMakeVisible32.png"></span></td><td>Name: Zoom To Make Visible<br/>ID: esri_mapping_zoomToMakeVisibleButton</td></tr>
<tr><td><span title="esri_mapping_zoomToSelectedKMLFeatures"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomGeneric32.png"></span></td><td>Name: Zoom to node<br/>ID: esri_mapping_zoomToSelectedKMLFeatures</td></tr>
<tr><td><span title="esri_mapping_zoomToSelectedLayersButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerZoomTo32.png"></span></td><td>Name: Zoom To Layer<br/>ID: esri_mapping_zoomToSelectedLayersButton<br/>Condition: esri_mapping_inValidGroupLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_zoomToSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionZoomToSelected32.png"></span></td><td>Name: Zoom To Selection<br/>ID: esri_mapping_zoomToSelectionButton</td></tr>
<tr><td><span title="esri_onlineItemAddToActiveMapButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td><td>Name: Add To Current Map<br/>ID: esri_onlineItemAddToActiveMapButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_projectItemAddToActiveMapButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td><td>Name: Add To Current Map<br/>ID: esri_projectItemAddToActiveMapButton<br/>Condition: esri_mapping_openProjectState</td></tr>
<tr><td><span title="esri_projectItemAddToNewDiagramMapButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/OpenDiagView32.png"></span></td><td>Name: Add To New Diagram Map<br/>ID: esri_projectItemAddToNewDiagramMapButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: Local Scene<br/>ID: esri_projectItemAddToNewLocalSceneButton<br/>Condition: esri_mapping_openProjectState</td></tr>
<tr><td></td><td>Name: Map<br/>ID: esri_projectItemAddToNewMapButton<br/>Condition: esri_mapping_openProjectState</td></tr>
<tr><td></td><td>Name: Global Scene<br/>ID: esri_projectItemAddToNewSceneButton<br/>Condition: esri_mapping_openProjectState</td></tr>
<tr><td><span title="esri_subtypesview_commitButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td><td>Name: Save<br/>ID: esri_subtypesview_commitButton<br/>Condition: esri_mapping_subtypesView_hasEditsCondition</td></tr>
<tr><td></td><td>Name: Attribute Rules<br/>ID: esri_subtypeview_attributeRulesButton<br/>Condition: esri_mapping_designview_canOpenAttributeRules</td></tr>
<tr><td></td><td>Name: Contingent Values<br/>ID: esri_subtypeview_contingentValuesButton<br/>Condition: esri_mapping_subtypesPane</td></tr>
<tr><td><span title="esri_subtypeview_designButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSubtypeManager32.png"></span></td><td>Name: Create/Manage<br/>ID: esri_subtypeview_designButton<br/>Condition: esri_subtypes_canManageCondition</td></tr>
<tr><td><span title="esri_subtypeview_domainsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainsView32.png"></span></td><td>Name: Domains<br/>ID: esri_subtypeview_domainsButton<br/>Condition: esri_mapping_subtypesPane</td></tr>
<tr><td><span title="esri_subtypeview_editRedo"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditRedo_B_32.png"></span></td><td>Name: Redo<br/>ID: esri_subtypeview_editRedo<br/>Condition: esri_mapping_subtypesView_redoCondition</td></tr>
<tr><td><span title="esri_subtypeview_editUndo"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditUndo_B_32.png"></span></td><td>Name: Undo<br/>ID: esri_subtypeview_editUndo<br/>Condition: esri_mapping_subtypesView_undoCondition</td></tr>
<tr><td></td><td>Name: Field Groups<br/>ID: esri_subtypeview_fieldGroupsButton<br/>Condition: esri_mapping_subtypesPane</td></tr>
<tr><td><span title="esri_subtypeview_fieldsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView32.png"></span></td><td>Name: Fields<br/>ID: esri_subtypeview_fieldsButton<br/>Condition: esri_mapping_subtypesPane</td></tr>
<tr><td><span title="esri_versionview_ChangeToSelectedVersionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ChangeVersion32.png"></span></td><td>Name: Change to Selected Version<br/>ID: esri_versionview_ChangeToSelectedVersionButton</td></tr>
<tr><td><span title="esri_versionview_commitButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td><td>Name: Save<br/>ID: esri_versionview_commitButton<br/>Condition: esri_license_hasStandardLicenseAndVersionsHaveEditsCondition</td></tr>
<tr><td><span title="esri_versionview_deleteVersionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete<br/>ID: esri_versionview_deleteVersionButton<br/>Condition: esri_mapping_versionsView_canDeleteCondition</td></tr>
<tr><td><span title="esri_versionview_newVersionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/VersionCreate32.png"></span></td><td>Name: New<br/>ID: esri_versionview_newVersionButton<br/>Condition: esri_mapping_versionsView_canAddNewAndReconcileCondition</td></tr>
<tr><td><span title="esri_versionview_reconcileVersionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/VersionReconcilePost32.png"></span></td><td>Name: Reconcile/Post<br/>ID: esri_versionview_reconcileVersionButton<br/>Condition: esri_mapping_versionsView_canReconcileAndPostCondition</td></tr>
<tr><td><span title="esri_versionview_refreshVersionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/VersionRefresh32.png"></span></td><td>Name: Refresh Versions<br/>ID: esri_versionview_refreshVersionButton</td></tr>
<tr><td><span title="esri_versionview_restoreVersionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditUndo_B_32.png"></span></td><td>Name: Restore<br/>ID: esri_versionview_restoreVersionButton<br/>Condition: esri_mapping_versionsView_canRestoreCondition</td></tr>
<tr><td><span title="RGDBProjectItemSyncButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRefresh32.png"></span></td><td>Name: Sync<br/>ID: RGDBProjectItemSyncButton</td></tr>
</table>

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Target layer<br/>ID: esri_mapping_graphicsTargetLayerComboBox<br/>Condition: esri_mapping_addGraphicsLayersCondition</td></tr>
<tr><td>Name: Expression<br/>ID: esri_mapping_labelClassExpressionComboBox<br/>Condition: esri_mapping_singleFeatureLayerSelectedCondition</td></tr>
<tr><td>Name: Font Size<br/>ID: esri_mapping_labelTextSymbolFontSizeComboBox<br/>Condition: esri_mapping_labeledLayerSelectedCondition</td></tr>
<tr><td>Name: Font Style<br/>ID: esri_mapping_labelTextSymbolFontStyleComboBox<br/>Condition: esri_mapping_labeledLayerSelectedCondition</td></tr>
<tr><td>Name: Layer Definition Query<br/>ID: esri_mapping_layerDefQueryComboBox<br/>Condition: esri_mapping_queryDefSupportedLayersSelectedCondition</td></tr>
<tr><td>Name: Mode <br/>ID: esri_mapping_nearPlaneClippingMode<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td>Name: Alias Source<br/>ID: esri_mapping_rangeAliasLayerSourceComboBox</td></tr>
<tr><td>Name: Active Range<br/>ID: esri_mapping_rangeNamesComboBox</td></tr>
<tr><td>Name: Renderer:<br/>ID: esri_mapping_rasterLayerRenderer</td></tr>
<tr><td>Name: Show: <br/>ID: esri_mapping_StyleClassCombobox</td></tr>
<tr><td>Name: Variable<br/>ID: esri_mapping_voxelLayerVariableComboBox<br/>Condition: esri_mapping_singleVoxelLayerSelectedInLocalSceneCondition</td></tr>
<tr><td>Name: Owner:<br/>ID: esri_versionview_versionOwnerComboBox</td></tr>
</table>

<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Label Features In This Class<br/>ID: esri_mapping_labelClassEnableCheckBox<br/>Condition: esri_mapping_labeledLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: Show Location<br/>ID: esri_mapping_location_displayLocationButton</td></tr>
<tr><td></td><td>Name: Accuracy Buffer<br/>ID: esri_mapping_location_toggleAccuracyBufferButton</td></tr>
<tr><td></td><td>Name: Single Value<br/>ID: esri_mapping_rangeSingleValueCheckBox</td></tr>
<tr><td></td><td>Name: Show Previous Observations<br/>ID: esri_mapping_streamLayerShowPreviousObservationsCheckBox<br/>Condition: esri_mapping_singleFeatureLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: Show Track Lines<br/>ID: esri_mapping_streamLayerShowTrackLinesCheckBox<br/>Condition: esri_mapping_singleStreamLayerSupportTrackLinesSelectedCondition</td></tr>
</table>

<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>ID: esri_mapping_animationKeyframeControl</td></tr>
<tr><td></td><td>ID: esri_mapping_animationListControl</td></tr>
<tr><td></td><td>ID: esri_mapping_animationMoveControl</td></tr>
<tr><td></td><td>ID: esri_mapping_animationOverlayControl</td></tr>
<tr><td></td><td>ID: esri_mapping_animationPlaybackControl</td></tr>
<tr><td></td><td>ID: esri_mapping_basicFeatureLayerBlendModeComboBox</td></tr>
<tr><td></td><td>ID: esri_mapping_binningAppearanceCustomControl<br/>Condition: esri_mapping_singleBinningLayerSelectedCondition</td></tr>
<tr><td></td><td>ID: esri_mapping_binningLockLevelCustomControl<br/>Condition: esri_mapping_singleBinningLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: Shows more or less detail in binning layers.<br/>ID: esri_mapping_binningSizeTweaker</td></tr>
<tr><td></td><td>ID: esri_mapping_binningThresholdControl<br/>Condition: esri_mapping_singleBinningLayerSelectedCondition</td></tr>
<tr><td></td><td>ID: esri_mapping_currentRangeControl</td></tr>
<tr><td></td><td>ID: esri_mapping_currentTimeControl</td></tr>
<tr><td></td><td>Name: Download Map<br/>ID: esri_mapping_downloadMap<br/>Condition: esri_mapping_mapHasAtLeastOneSyncEnabledLayerCondition</td></tr>
<tr><td></td><td>Name: Drawing<br/>ID: esri_mapping_elevationSurfaceDrawing</td></tr>
<tr><td></td><td>Name: Surface<br/>ID: esri_mapping_elevationSurfaceRibbon</td></tr>
<tr><td></td><td>Name: Eye-Dome lighting<br/>ID: esri_mapping_EyeDomeLightingSliderControl<br/>Condition: esri_mapping_EDLEnabledCondition</td></tr>
<tr><td></td><td>ID: esri_mapping_fullRangeControl</td></tr>
<tr><td></td><td>ID: esri_mapping_fullTimeControl</td></tr>
<tr><td></td><td>Name: Font<br/>ID: esri_mapping_labelClassFontControl<br/>Condition: esri_mapping_labeledLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_labelClassInBeyondComboBox"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerScaleMax16.png"></span></td><td>Name: In Beyond<br/>ID: esri_mapping_labelClassInBeyondComboBox<br/>Condition: esri_mapping_labeledLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: Label Class<br/>ID: esri_mapping_labelClassNameComboBox<br/>Condition: esri_mapping_singleFeatureLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_labelClassOutBeyondComboBox"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerScaleMin16.png"></span></td><td>Name: Out Beyond<br/>ID: esri_mapping_labelClassOutBeyondComboBox<br/>Condition: esri_mapping_labeledLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: Set color for current label class<br/>ID: esri_mapping_labelTextSymbolColorPicker<br/>Condition: esri_mapping_labeledLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: Font Settings<br/>ID: esri_mapping_labelTextSymbolVariableFontSettings<br/>Condition: esri_mapping_labeledLayerSelectedCondition</td></tr>
<tr><td></td><td>ID: esri_mapping_layerBlendModeComboBox</td></tr>
<tr><td></td><td>Name: Brightness<br/>ID: esri_mapping_layerBrightness<br/>Condition: esri_mapping_allRasterLayersSelectedCondition</td></tr>
<tr><td></td><td>Name: Contrast<br/>ID: esri_mapping_layerContrast<br/>Condition: esri_mapping_allRasterLayersSelectedCondition</td></tr>
<tr><td></td><td>Name: Layer Extrusion<br/>ID: esri_mapping_layerExtrusionFieldAndUnit</td></tr>
<tr><td></td><td>Name: Gamma<br/>ID: esri_mapping_layerGamma<br/>Condition: esri_mapping_rasterLayerStretchTypeApplicableCondition</td></tr>
<tr><td><span title="esri_mapping_layerInBeyondComboBox"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerScaleMax16.png"></span></td><td>Name: In Beyond<br/>ID: esri_mapping_layerInBeyondComboBox</td></tr>
<tr><td><span title="esri_mapping_layerMasking"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerMasking32.png"></span></td><td>Name: Masking<br/>ID: esri_mapping_layerMasking<br/>Condition: esri_mapping_subtypeValueLayerAndStreamServiceNotSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_layerOutBeyondComboBox"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerScaleMin16.png"></span></td><td>Name: Out Beyond<br/>ID: esri_mapping_layerOutBeyondComboBox</td></tr>
<tr><td><span title="esri_mapping_layerReferenceScaleComboBox"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapReferenceScale16.png"></span></td><td>Name: Reference Scale<br/>ID: esri_mapping_layerReferenceScaleComboBox</td></tr>
<tr><td></td><td>Name: Transparency<br/>ID: esri_mapping_layerTransparency</td></tr>
<tr><td></td><td>ID: esri_mapping_measureToolsMenu<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td></td><td>Name: Point Display Controls<br/>ID: esri_mapping_PointCloudRibbonThinning_CustomControl<br/>Condition: esri_mapping_singlePointCloudLayerSelectedCondition</td></tr>
<tr><td></td><td>ID: esri_mapping_profileViewControl<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td></td><td>ID: esri_mapping_rangePlaybackSpeedControl</td></tr>
<tr><td></td><td>ID: esri_mapping_rangeStepControl</td></tr>
<tr><td></td><td>Name: Compression<br/>ID: esri_mapping_rasterLayerCompression<br/>Condition: esri_mapping_imageServiceAndMosaicLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: DRA<br/>ID: esri_mapping_rasterStretchDRA</td></tr>
<tr><td></td><td>ID: esri_mapping_snappingOpenTrayButton</td></tr>
<tr><td></td><td>ID: esri_mapping_streamingDataCustomControl<br/>Condition: esri_mapping_singleFeatureLayerSelectedCondition</td></tr>
<tr><td></td><td>ID: esri_mapping_TimePlaybackSpeedControl</td></tr>
<tr><td></td><td>ID: esri_mapping_timeSnappingControl</td></tr>
<tr><td></td><td>ID: esri_mapping_TimeStepControl</td></tr>
<tr><td></td><td>ID: esri_mapping_timeZoneControl</td></tr>
<tr><td></td><td>Name: Elevation<br/>ID: esri_mapping_voxelLayerElevation<br/>Condition: esri_license_AdvancedLicenseCondition</td></tr>
<tr><td></td><td>Name: Lighting<br/>ID: esri_mapping_voxelLayerLighting<br/>Condition: esri_license_AdvancedLicenseCondition</td></tr>
</table>

<h3><a id="dynamicmenu">dynamicMenu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Enable Pop-ups<br/>ID: esri_mapping_enablePopupsMenu</td></tr>
<tr><td></td><td>Name: Enable Modifications<br/>ID: esri_mapping_IM_Layer_modificationEnabledMenu</td></tr>
<tr><td></td><td>Name: Depth Priority<br/>ID: esri_mapping_layerDepthPriorityDynamicMenu</td></tr>
<tr><td></td><td>Name: Layer Visibility<br/>ID: esri_mapping_layerVisibilityDynamicMenu</td></tr>
<tr><td></td><td>Name: Selectable Layers<br/>ID: esri_mapping_selectableLayersMenu</td></tr>
<tr><td></td><td>Name: Change Basemap Layer Type<br/>ID: esri_mapping_setBasemapLayerTypeMenu</td></tr>
<tr><td><span title="esri_mapping_updateBookmarksMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/BookmarkRefresh16.png"></span></td><td>Name: Update<br/>ID: esri_mapping_updateBookmarksMenu</td></tr>
<tr><td></td><td>Name: Add To Map<br/>ID: esri_projectItemAddToMapDynamicMenu</td></tr>
</table>

<h3><a id="editbox">editBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Filter Text:<br/>ID: esri_domainview_filterEditBox<br/>Condition: esri_mapping_domainsPane</td></tr>
<tr><td>Name: Filter Domain:<br/>ID: esri_fieldsview_filterDomainEditBox<br/>Condition: esri_mapping_fieldsPane</td></tr>
<tr><td>Name: Filter Name:<br/>ID: esri_fieldsview_filterNameEditBox<br/>Condition: esri_mapping_fieldsPane</td></tr>
<tr><td>Name: Name: <br/>ID: esri_versionview_versionNameEditBox<br/>Condition: esri_mapping_VersionsPane</td></tr>
</table>

<h3><a id="labelcontrol">labelControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name:  <br/>ID: esri_emptyLabel1</td></tr>
<tr><td>Name:  <br/>ID: esri_emptyLabel2</td></tr>
<tr><td>ID: esri_mapping_emptyLabel</td></tr>
<tr><td>ID: esri_mapping_emptyLabel2</td></tr>
<tr><td>Name: Flicker<br/>ID: esri_mapping_flickerNameLabel</td></tr>
<tr><td>Name: Target layer:<br/>ID: esri_mapping_graphicsTargetLayerLabel</td></tr>
<tr><td>Name: Field <br/>ID: esri_mapping_labelClassFieldLabel<br/>Condition: esri_mapping_singleFeatureLayerSelectedCondition</td></tr>
<tr><td>Name: Class <br/>ID: esri_mapping_labelClassNameLabel<br/>Condition: esri_mapping_singleFeatureLayerSelectedCondition</td></tr>
<tr><td>Name: Size<br/>ID: esri_mapping_layerSymbolSizeLabel</td></tr>
<tr><td>Name: Alias:<br/>ID: esri_mapping_rangeAliasLayerSourceLabel</td></tr>
<tr><td>Name: Name:<br/>ID: esri_mapping_rangeNameLabel</td></tr>
<tr><td>Name: Variable <br/>ID: esri_mapping_voxelLayerVariableLabel<br/>Condition: esri_mapping_singleVoxelLayerSelectedInLocalSceneCondition</td></tr>
</table>

<h3><a id="spinner">spinner</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Flicker<br/>ID: esri_mapping_layerFlickerSpinner</td></tr>
<tr><td>Name: Angle:<br/>ID: esri_mapping_rasterRotateAngleSpinner</td></tr>
<tr><td>Name: Distance <br/>ID: esri_mapping_spinner_nearPlaneClippingDistance<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
</table>

<h3><a id="tool">tool</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Address Inspector<br/>ID: esri_mapping_addressInspectorTool<br/>Condition: esri_mapping_addressInspectorCondition</td></tr>
<tr><td><span title="esri_mapping_createProfileViewTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/3DAnalystInterpolateProfileGraphCreate32.png"></span></td><td>Name: Create<br/>ID: esri_mapping_createProfileViewTool<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td></td><td>Name: Cut and Fill<br/>ID: esri_mapping_cutFillTool<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td></td><td>Name: Elevation Profile<br/>ID: esri_mapping_elevationProfileTool<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td><span title="esri_mapping_elevationSurfaceSwipeTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EffectsSwipe32.png"></span></td><td>Name: Swipe<br/>ID: esri_mapping_elevationSurfaceSwipeTool<br/>Condition: esri_mapping_EnableSwipeCondition</td></tr>
<tr><td></td><td>Name: Exploratory Analysis<br/>ID: esri_mapping_exploratoryAnalysisInteractionTool<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td></td><td>Name: Exploratory Analysis<br/>ID: esri_mapping_exploratoryAnalysisTool<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td><span title="esri_mapping_exploreTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/3DNavigationTool32.png"></span></td><td>Name: Explore<br/>ID: esri_mapping_exploreTool<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td></td><td>Name: Eyedropper<br/>ID: esri_mapping_eyedropperTool</td></tr>
<tr><td><span title="esri_mapping_FlickerTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EffectsFlicker32.png"></span></td><td>Name: Flicker<br/>ID: esri_mapping_FlickerTool</td></tr>
<tr><td><span title="esri_mapping_georeference_MoveButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMoveTool32.png"></span></td><td>Name: Move<br/>ID: esri_mapping_georeference_MoveButton</td></tr>
<tr><td><span title="esri_mapping_georeference_RotateButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRotateTool32.png"></span></td><td>Name: Rotate<br/>ID: esri_mapping_georeference_RotateButton</td></tr>
<tr><td><span title="esri_mapping_georeference_ScaleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingScaleTool32.png"></span></td><td>Name: Scale<br/>ID: esri_mapping_georeference_ScaleButton</td></tr>
<tr><td><span title="esri_mapping_infographicTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PopupChartInfographic32.png"></span></td><td>Name: Infographics<br/>ID: esri_mapping_infographicTool<br/>Condition: esri_mapping_infographic_signedIn_condition</td></tr>
<tr><td><span title="esri_mapping_layerSwipeTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EffectsSwipe32.png"></span></td><td>Name: Swipe<br/>ID: esri_mapping_layerSwipeTool<br/>Condition: esri_mapping_EnableSwipeCondition</td></tr>
<tr><td></td><td>Name: Line of Sight<br/>ID: esri_mapping_lineOfSightTool<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td><span title="esri_mapping_measureAreaTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MeasureArea32.png"></span></td><td>Name: Measure Area<br/>ID: esri_mapping_measureAreaTool<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_measureDistanceTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MeasureDistance32.png"></span></td><td>Name: Measure Distance<br/>ID: esri_mapping_measureDistanceTool<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_measureFeaturesTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MeasureFeature32.png"></span></td><td>Name: Measure Features<br/>ID: esri_mapping_measureFeaturesTool<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_measureTerrainDistanceTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MeasureDistance32.png"></span></td><td>Name: Measure Terrain Distance<br/>ID: esri_mapping_measureTerrainDistanceTool<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td><span title="esri_mapping_measureVerticalTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MeasureHeight32.png"></span></td><td>Name: Measure Vertical<br/>ID: esri_mapping_measureVerticalTool<br/>Condition: esri_mapping_ViewingMode3DOrStereoCondition</td></tr>
<tr><td></td><td>Name: Object Detection<br/>ID: esri_mapping_objectDetectionTool<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td><span title="esri_mapping_oldMeasureAreaTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MeasureArea32.png"></span></td><td>Name: Measure Area<br/>ID: esri_mapping_oldMeasureAreaTool<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_oldMeasureDistanceTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MeasureDistance32.png"></span></td><td>Name: Measure Distance<br/>ID: esri_mapping_oldMeasureDistanceTool<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_oldMeasureFeaturesTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MeasureFeature32.png"></span></td><td>Name: Measure Features<br/>ID: esri_mapping_oldMeasureFeaturesTool<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_oldMeasureTerrainDistanceTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MeasureDistance32.png"></span></td><td>Name: Measure Terrain Distance<br/>ID: esri_mapping_oldMeasureTerrainDistanceTool<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td><span title="esri_mapping_oldMeasureVerticalTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MeasureHeight32.png"></span></td><td>Name: Measure Vertical<br/>ID: esri_mapping_oldMeasureVerticalTool<br/>Condition: esri_mapping_ViewingMode3DOrStereoCondition</td></tr>
<tr><td><span title="esri_mapping_rasterViewRotate"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/RasterNorthUp32.png"></span></td><td>Name: Rotate<br/>ID: esri_mapping_rasterViewRotate<br/>Condition: esri_mapping_featureLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_rectangleZoom"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomIn32.png"></span></td><td>Name: Rectangle Zoom In<br/>ID: esri_mapping_rectangleZoom<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_rectangleZoomOut"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomOut32.png"></span></td><td>Name: Rectangle Zoom Out<br/>ID: esri_mapping_rectangleZoomOut<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td></td><td>Name: Box<br/>ID: esri_mapping_selectByBoxTool<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td><span title="esri_mapping_selectByCircleTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectCircleTool32.png"></span></td><td>Name: Circle<br/>ID: esri_mapping_selectByCircleTool<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td></td><td>Name: Cylinder<br/>ID: esri_mapping_selectByCylinderTool<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td><span title="esri_mapping_selectByLassoTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectLassoTool32.png"></span></td><td>Name: Lasso<br/>ID: esri_mapping_selectByLassoTool<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_selectByLineTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectLineTool32.png"></span></td><td>Name: Line<br/>ID: esri_mapping_selectByLineTool<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_selectByPolygonTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectPolygonTool32.png"></span></td><td>Name: Polygon<br/>ID: esri_mapping_selectByPolygonTool<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_selectByRectangleTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectTool32.png"></span></td><td>Name: Rectangle<br/>ID: esri_mapping_selectByRectangleTool<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td></td><td>Name: Sphere<br/>ID: esri_mapping_selectBySphereTool<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td><span title="esri_mapping_selectByTraceTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectTraceTool32.png"></span></td><td>Name: Trace<br/>ID: esri_mapping_selectByTraceTool<br/>Condition: esri_mapping_mapViewingMode2DState</td></tr>
<tr><td></td><td>Name: Box<br/>ID: esri_mapping_selectLasPointsByBoxTool<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td></td><td>Name: Power Line<br/>ID: esri_mapping_selectLasPointsByCatenaryCurve<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td></td><td>Name: Circle<br/>ID: esri_mapping_selectLasPointsByCircleTool<br/>Condition: esri_analyst3D_las2DFullResolutionCondition</td></tr>
<tr><td></td><td>Name: Cylinder<br/>ID: esri_mapping_selectLasPointsByCylinderTool<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td></td><td>Name: Lasso<br/>ID: esri_mapping_selectLasPointsByLassoTool<br/>Condition: esri_analyst3D_las2DFullResolutionCondition</td></tr>
<tr><td></td><td>Name: Line<br/>ID: esri_mapping_selectLasPointsByLineTool<br/>Condition: esri_analyst3D_las2DFullResolutionCondition</td></tr>
<tr><td></td><td>Name: Polygon<br/>ID: esri_mapping_selectLasPointsByPolygonTool<br/>Condition: esri_analyst3D_las2DFullResolutionCondition</td></tr>
<tr><td></td><td>Name: Rectangle<br/>ID: esri_mapping_selectLasPointsByRectangleTool<br/>Condition: esri_analyst3D_las2DFullResolutionCondition</td></tr>
<tr><td></td><td>Name: Sphere<br/>ID: esri_mapping_selectLasPointsBySphereTool<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td></td><td>Name: Slice Box<br/>ID: esri_mapping_sliceBoxTool<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td></td><td>Name: Slice Cylinder<br/>ID: esri_mapping_sliceCylinderTool<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td></td><td>Name: Slice Rectangle<br/>ID: esri_mapping_sliceRectTool<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td></td><td>Name: Slice Sphere<br/>ID: esri_mapping_sliceSphereTool<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td></td><td>Name: Threat Dome<br/>ID: esri_mapping_threatDomeTool<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td></td><td>Name: Viewshed<br/>ID: esri_mapping_viewshedTool<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td></td><td>Name: Slice and Section<br/>ID: esri_mapping_voxelLayer_sliceTool<br/>Condition: esri_mapping_singleVoxelLayerSelectedInLocalSceneCondition</td></tr>
</table>

<h2><a id="categories">categories</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_mapping_elementFactories</td></tr>
<tr><td>ID: esri_mapping_fieldValueEditTemplate</td></tr>
<tr><td>ID: esri_mapping_layerFactories</td></tr>
<tr><td>ID: esri_mapping_mapViews</td></tr>
<tr><td>ID: esri_mapping_measurePlanarOnlyToolGroup</td></tr>
<tr><td>ID: esri_mapping_measureToolGroup</td></tr>
<tr><td>ID: esri_mapping_showSimplifiedTOC</td></tr>
<tr><td>ID: esri_mapping_styleFileManager</td></tr>
<tr><td>ID: esri_mapping_toc_mapMemberChildLoaders</td></tr>
<tr><td>ID: esri_mapping_tocViews</td></tr>
</table>

<h2><a id="conditions">conditions</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: License is advanced<br/>ID: esri_license_AdvancedLicenseCondition</td></tr>
<tr><td>Name: Business Analyust license is active<br/>ID: esri_license_hasBusinessAnalystLicenseAndOpenMapProjectCondition</td></tr>
<tr><td>Name: License is standard and versions view has edits<br/>ID: esri_license_hasStandardLicenseAndVersionsHaveEditsCondition</td></tr>
<tr><td>Name: License is standard<br/>ID: esri_license_hasStandardLicenseCondition</td></tr>
<tr><td>Name: License is standard or datasource is file geodatabase<br/>ID: esri_license_hasStandardLicenseOrDatasourceIsFileGDBCondition</td></tr>
<tr><td>ID: esri_mapping_3DLightingAndShading</td></tr>
<tr><td>Name: MapHasBookmarks<br/>ID: esri_mapping_activeMapHasBookmarksCondition</td></tr>
<tr><td>Name: The active map view has selected features.<br/>ID: esri_mapping_activeMapView_hasFeatureSelectionCondition</td></tr>
<tr><td>ID: esri_mapping_addGraphicsLayersCondition</td></tr>
<tr><td>ID: esri_mapping_addressInspectorCondition</td></tr>
<tr><td>Name: All the layers and standalone tables selected have oid<br/>ID: esri_mapping_allOidTablesSelectedCondition</td></tr>
<tr><td>Name: A raster layer is selected<br/>ID: esri_mapping_allRasterLayersSelectedCondition</td></tr>
<tr><td>Name: The active map view has animation enabled.<br/>ID: esri_mapping_animationEnabledCondition</td></tr>
<tr><td>Name: A feature layer is selected<br/>ID: esri_mapping_annotationLayerSelectedCondition</td></tr>
<tr><td>Name: Attribute rules has valid edits<br/>ID: esri_mapping_attributeRules_hasEditsCondition</td></tr>
<tr><td>ID: esri_mapping_attributeRulesView_canExport</td></tr>
<tr><td>ID: esri_mapping_attributeRulesView_disabled</td></tr>
<tr><td>ID: esri_mapping_attributeRulesView_editable</td></tr>
<tr><td>ID: esri_mapping_attributeRulesView_enabled</td></tr>
<tr><td>ID: esri_mapping_attributeRulesView_reviewer</td></tr>
<tr><td>ID: esri_mapping_attributeRulesView_rulesSelected</td></tr>
<tr><td>Name: Enable map-basemap converter<br/>ID: esri_mapping_BasemapConvertCondition</td></tr>
<tr><td>Name: Enable Basemap Gallery<br/>ID: esri_mapping_BasemapGalleryCondition</td></tr>
<tr><td>ID: esri_mapping_buildingSceneLayersSelectedCondition</td></tr>
<tr><td>Name: A map or a single group layer is selected<br/>ID: esri_mapping_CanAddGroupLayerCondition</td></tr>
<tr><td>ID: esri_mapping_canAddIntegratedMeshModification</td></tr>
<tr><td>Name: The selected layers can be copied<br/>ID: esri_mapping_canCopySelectedLayersCondition</td></tr>
<tr><td>Name: The selected layers can be grouped<br/>ID: esri_mapping_CanGroupSelectedLayersCondition</td></tr>
<tr><td>ID: esri_mapping_canRemoveIntegratedMeshModification</td></tr>
<tr><td>Name: The selected layers can be removed<br/>ID: esri_mapping_canRemoveSelectedLayersCondition</td></tr>
<tr><td>Name: Multiple layers are selected and at least one of them is turned on<br/>ID: esri_mapping_CanTurnOffLayerVisibility</td></tr>
<tr><td>Name: Multiple layers are selected and at least one of them is turned off<br/>ID: esri_mapping_CanTurnOnLayerVisibility</td></tr>
<tr><td>Name: A single group layer, with children, is selected<br/>ID: esri_mapping_canUngroupLayerSelectedCondition</td></tr>
<tr><td>Name: A map member with data sources selected<br/>ID: esri_mapping_catalogViewEditingDataSourcesCondition</td></tr>
<tr><td>Name: No composite sublayer and feature layer using stream service is selected<br/>ID: esri_mapping_compositeSublayerAndStreamServiceNotSelectedCondition</td></tr>
<tr><td>Name: No composite sublayer is selected<br/>ID: esri_mapping_compositeSublayerNotSelectedCondition</td></tr>
<tr><td>Name: Can add contingent value<br/>ID: esri_mapping_contingentValues_canAddContingentValuesCondition</td></tr>
<tr><td>Name: Retire contingent value<br/>ID: esri_mapping_contingentValues_canRetireValuesCondition</td></tr>
<tr><td>Name: Contingent values have valid edits<br/>ID: esri_mapping_contingentValues_hasEditsCondition</td></tr>
<tr><td>Name: Data source supports viewing subtypes<br/>ID: esri_mapping_contingentValuesView_canOpenSubtypesCondition</td></tr>
<tr><td>Name: A data layer is selected<br/>ID: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: A data source is versionable and selected<br/>ID: esri_mapping_dataSourceSelectedIsValidForChangeMomentCondition</td></tr>
<tr><td>Name: A data source is versionable and selected<br/>ID: esri_mapping_dataSourceSelectedIsValidForChangeVersionCondition</td></tr>
<tr><td>Name: A data source is versionable and selected<br/>ID: esri_mapping_dataSourceSelectedIsVersionableAndNotFeatureServiceCondition</td></tr>
<tr><td>Name: A data source is versionable and selected<br/>ID: esri_mapping_dataSourceSelectedIsVersionableCondition</td></tr>
<tr><td>Name: Data source supports viewing attribute rules<br/>ID: esri_mapping_designview_canOpenAttributeRules</td></tr>
<tr><td>Name: A network diagram layer is selected<br/>ID: esri_mapping_diagramLayerSelectedCondition</td></tr>
<tr><td>Name: License is standard or datasource is file geodatabase and domains are editable.<br/>ID: esri_mapping_domainsView_canEditDomainsCondition</td></tr>
<tr><td>Name: Domains are selected in the fields view for paste.<br/>ID: esri_mapping_domainsView_copiedCondition</td></tr>
<tr><td>Name: Domains are selected in the fields view for cut.<br/>ID: esri_mapping_domainsView_cutCondition</td></tr>
<tr><td>Name: Domains are selected in the fields view for delete.<br/>ID: esri_mapping_domainsView_deleteCondition</td></tr>
<tr><td>Name: Domains have been modified or deleted in the domains view.<br/>ID: esri_mapping_domainsView_hasEditsCondition</td></tr>
<tr><td>Name: Domains are selected in the domains view for copy.<br/>ID: esri_mapping_domainsView_selectedCondition</td></tr>
<tr><td>Name: An image service layer with table is selected<br/>ID: esri_mapping_dynamicImageServiceLayerWithTableSelectedCondition</td></tr>
<tr><td>Name: Datasources currently being edited<br/>ID: esri_mapping_editingDataSourcesCondition</td></tr>
<tr><td>ID: esri_mapping_EDLEnabledCondition</td></tr>
<tr><td>Name: An elevation source is selected<br/>ID: esri_mapping_ElevationSourceSelectedCondition</td></tr>
<tr><td>Name: An elevation surface is selected<br/>ID: esri_mapping_ElevationSurfaceSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_EnableDrawingCondition</td></tr>
<tr><td>ID: esri_mapping_enableMyLocationEnabledCondition</td></tr>
<tr><td>ID: esri_mapping_EnableSwipeCondition</td></tr>
<tr><td>ID: esri_mapping_EnableSymbologyCondition</td></tr>
<tr><td>ID: esri_mapping_FaceCullingCondition</td></tr>
<tr><td>ID: esri_mapping_FeatureLayerIn2DMapCondition</td></tr>
<tr><td>Name: A feature layer is selected<br/>ID: esri_mapping_featureLayerSelectedCondition</td></tr>
<tr><td>Name: A feature layer is selected and is versionable<br/>ID: esri_mapping_featureLayerSelectedIsVersionableState</td></tr>
<tr><td>Name: A feature layer is selected and is versioned<br/>ID: esri_mapping_featureLayerSelectedIsVersionedState</td></tr>
<tr><td>Name: Data source supports adding new fields<br/>ID: esri_mapping_fieldsView_canAdd</td></tr>
<tr><td>Name: Data source supports adding field groups<br/>ID: esri_mapping_fieldsView_canFieldGroups</td></tr>
<tr><td>Name: Data source supports viewing contingent values<br/>ID: esri_mapping_fieldsView_canOpenContingentValues</td></tr>
<tr><td>Name: Data source supports viewing domains<br/>ID: esri_mapping_fieldsView_canOpenDomains</td></tr>
<tr><td>Name: Data source supports viewing subtypes<br/>ID: esri_mapping_fieldsView_canOpenSubtypes</td></tr>
<tr><td>Name: Fields are selected in the fields view for paste.<br/>ID: esri_mapping_fieldsView_copiedCondition</td></tr>
<tr><td>Name: Fields are selected in the fields view for cut.<br/>ID: esri_mapping_fieldsView_cutCondition</td></tr>
<tr><td>Name: Fields are selected in the fields view for delete.<br/>ID: esri_mapping_fieldsView_deleteCondition</td></tr>
<tr><td>Name: Fields have been modified or deleted in the fields view.<br/>ID: esri_mapping_fieldsView_hasEditsCondition</td></tr>
<tr><td>Name: Fields are selected in the fields view for Undo.<br/>ID: esri_mapping_fieldsView_redoCondition</td></tr>
<tr><td>Name: Fields are selected in the fields view for copy.<br/>ID: esri_mapping_fieldsView_selectedCondition</td></tr>
<tr><td>Name: Fields are selected in the fields view for Undo.<br/>ID: esri_mapping_fieldsView_undoCondition</td></tr>
<tr><td>Name: Selected map has an active georeferencing edit session.<br/>ID: esri_mapping_GeoreferenceCondition</td></tr>
<tr><td>ID: esri_mapping_graphicsLayersExistCondition</td></tr>
<tr><td>ID: esri_mapping_hasStandardLicenseAndItemSelectedIsVersionableCondition</td></tr>
<tr><td>Name: An image service layer or a mosaic layer is selected<br/>ID: esri_mapping_imageServiceAndMosaicLayerSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_imageServiceLayerDownloadEnabledCondition</td></tr>
<tr><td>Name: An image service layer is selected<br/>ID: esri_mapping_imageServiceLayerSelectedCondition</td></tr>
<tr><td>Name: An image service layer with table is selected<br/>ID: esri_mapping_imageServiceLayerWithTableSelectedCondition</td></tr>
<tr><td>Name: The user is signed in to the AGOL portal.<br/>ID: esri_mapping_infographic_signedIn_condition</td></tr>
<tr><td>Name: A valid group layer is selected<br/>ID: esri_mapping_inValidGroupLayerSelectedCondition</td></tr>
<tr><td>Name: Feature Class is selected<br/>ID: esri_mapping_isFeatureClassSelectedCondition</td></tr>
<tr><td>Name: The ground surface is selected<br/>ID: esri_mapping_IsGroundSurfaceSelectedCondition</td></tr>
<tr><td>Name: Non feature service feature layer is selected<br/>ID: esri_mapping_isSelectedFeatureLayerValidForIndexesCondition</td></tr>
<tr><td>Name: Non feature service table is selected<br/>ID: esri_mapping_isSelectedTableValidForIndexesCondition</td></tr>
<tr><td>Name: ShapeField is selected<br/>ID: esri_mapping_isShapeFileSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_itemSelectedIsVersionableAndNoEditsAndNotBranchClientServerCondition</td></tr>
<tr><td>ID: esri_mapping_itemSelectedIsVersionableAndNoEditsCondition</td></tr>
<tr><td>ID: esri_mapping_itemSelectedIsVersionableCondition</td></tr>
<tr><td>Name: Selected Layer is not a Subtype layer and not a StreamLayer.<br/>ID: esri_mapping_JoinsAndRelatesEnabledCondition</td></tr>
<tr><td>ID: esri_mapping_kmlLayersSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_labeledLayer2DCondition</td></tr>
<tr><td>ID: esri_mapping_labeledLayerSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_labeledSceneLayerSelectedCondition</td></tr>
<tr><td>Name: Show the labeling pane<br/>ID: esri_mapping_LabelingPaneVisibleCondition</td></tr>
<tr><td>ID: esri_mapping_layerExtrusionCondition</td></tr>
<tr><td>Name: A layer is selected<br/>ID: esri_mapping_layerSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_LayersWithSymbologySelectedCondition</td></tr>
<tr><td>ID: esri_mapping_layoutPane</td></tr>
<tr><td>Name: A layer legend class is selected<br/>ID: esri_mapping_legendClassSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_LightingCondition</td></tr>
<tr><td>Name: A link chart entity is selected<br/>ID: esri_mapping_linkChartEntitySelectedCondition</td></tr>
<tr><td>Name: A link chart relationship is selected<br/>ID: esri_mapping_linkChartRelationshipSelectedCondition</td></tr>
<tr><td>Name: A link chart is selected<br/>ID: esri_mapping_linkChartSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_locateProvidersReadyToUseNoMap</td></tr>
<tr><td>ID: esri_mapping_locateProvidersReadyToUseWithMap</td></tr>
<tr><td>ID: esri_mapping_locationTabGroupCondition</td></tr>
<tr><td>Name: Map Pane View is a 2D map<br/>ID: esri_mapping_MapCondition</td></tr>
<tr><td>Name: Enable 2D-3D map converter<br/>ID: esri_mapping_MapConvertCondition</td></tr>
<tr><td>ID: esri_mapping_mapHasAtLeastOneSyncableLayerCondition</td></tr>
<tr><td>ID: esri_mapping_mapHasAtLeastOneSyncEnabledLayerCondition</td></tr>
<tr><td>Name: A feature layer is selected and is archive enabled<br/>ID: esri_mapping_mapMemberSelectedIsArchiveEnabledCondition</td></tr>
<tr><td>Name: A feature layer is selected and its parent datasource supports GDB validation<br/>ID: esri_mapping_mapMemberSelectedSupportsGdbValidationCondition</td></tr>
<tr><td>Name: The current map is not a BaseMap<br/>ID: esri_mapping_mapNotBaseMapCondition</td></tr>
<tr><td>ID: esri_mapping_mapOrDesignViewOrAviationOrDRPanes</td></tr>
<tr><td>ID: esri_mapping_mapOrDesignViewOrConflictsPanes</td></tr>
<tr><td>ID: esri_mapping_mapOrDesignViewPanes</td></tr>
<tr><td>ID: esri_mapping_mapOrEditViewPanes</td></tr>
<tr><td>ID: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td>Name: A project has a map project item<br/>ID: esri_mapping_mapProjectItemCondition</td></tr>
<tr><td>Name: A map is selected<br/>ID: esri_mapping_mapSelectedCondition</td></tr>
<tr><td>Name: 2D Map<br/>ID: esri_mapping_mapViewingMode2DCondition</td></tr>
<tr><td>Name: 3D Globe<br/>ID: esri_mapping_mapViewingMode3DGlobeCondition</td></tr>
<tr><td>Name: 3D Scene<br/>ID: esri_mapping_mapViewingMode3DPerspectiveCondition</td></tr>
<tr><td>ID: esri_mapping_mixedLayersSelectedCondition</td></tr>
<tr><td>Name: A mosaic image sub layer is selected<br/>ID: esri_mapping_mosaicImageSubLayerSelectedCondition</td></tr>
<tr><td>Name: Multiple layers are selected<br/>ID: esri_mapping_multipleLayersSelectedCondition</td></tr>
<tr><td>Name: A network analyst layer is selected<br/>ID: esri_mapping_NALayerOrSublayerSelectedCondition</td></tr>
<tr><td>Name: A network analyst layer is selected<br/>ID: esri_mapping_NALayerSelectedCondition</td></tr>
<tr><td>Name: Selected raster layer uses a netcdf or multidimensional raster data source<br/>ID: esri_mapping_netcdfOrMdimRasterDataSourceSelectedCondition</td></tr>
<tr><td>Name: Selected feature layer uses a netcdf data source<br/>ID: esri_mapping_netcdfStandardDataSourceSelectedCondition</td></tr>
<tr><td>Name: Datasources currently being edited<br/>ID: esri_mapping_notEditingDataSourcesCondition</td></tr>
<tr><td>ID: esri_mapping_notStereoMapViewPane</td></tr>
<tr><td>ID: esri_mapping_only2DFeatureLayersSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_only3DFeatureLayersSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_only3DObjectLayersOr3DPointLayersSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_onlyAnnotationLayersSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_onlyAnnotationSubLayersSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_onlyBimCategoryLayerSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_onlyBimCompositeLayerSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_onlyBimLayerSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_onlyCadLayerSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_onlyDimensionLayersSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_onlyFeatureLayersSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_onlyFeatureLayersSelectedOn3DViewCondition</td></tr>
<tr><td>ID: esri_mapping_onlyGraphicsLayersSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_onlyImageServiceLayersSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_onlyIntegratedMeshLayersSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_onlyMosaicImageSubLayersSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_onlyMosaicLayersSelectedCondition</td></tr>
<tr><td>Name: Only point cloud layers are selected<br/>ID: esri_mapping_onlyPointCloudLayersSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_onlyRasterLayersSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_onlyStreamLayersSelectedCondition</td></tr>
<tr><td>Name: All Selected Layers are Subtype layers<br/>ID: esri_mapping_onlySubtypeGroupLayersSelectedCondition</td></tr>
<tr><td>Name: Only standalone tables or feature layers selected.<br/>ID: esri_mapping_onlyTableLayersSelectedCondition</td></tr>
<tr><td>Name: A project is open and Image Analyst license is available.<br/>ID: esri_mapping_openProjectAndHasIAELicCondition</td></tr>
<tr><td>Name: A project is opened<br/>ID: esri_mapping_openProjectCondition</td></tr>
<tr><td>ID: esri_mapping_pane_core</td></tr>
<tr><td>Name: An elevation source has been copied to the clipboard<br/>ID: esri_mapping_PasteElevationSourceSelectedCondition</td></tr>
<tr><td>Name: An elevation surfaces has been copied to the clipboard<br/>ID: esri_mapping_PasteElevationSurfacesSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_pasteLayersIntoGroupCondition</td></tr>
<tr><td>ID: esri_mapping_pasteLayersIntoMapCondition</td></tr>
<tr><td>Name: Enable Basemap Gallery for Preview<br/>ID: esri_mapping_PreviewBasemapGalleryCondition</td></tr>
<tr><td>Name: Selected raster layer uses a query data source<br/>ID: esri_mapping_queryDataSourceSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_queryDefSupportedLayersSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_queryDefSupportedSingleLayerSelectedCondition</td></tr>
<tr><td>Name: The active map view has range enabled.<br/>ID: esri_mapping_rangeEnabledCondition</td></tr>
<tr><td>ID: esri_mapping_RasterHasSensorModelCondition</td></tr>
<tr><td>ID: esri_mapping_rasterLayerBandCombinationApplicableCondition</td></tr>
<tr><td>ID: esri_mapping_rasterLayerStretchTypeApplicableCondition</td></tr>
<tr><td>Name: Show the symbology pane<br/>ID: esri_mapping_RasterSymbologyPaneVisibleCondition</td></tr>
<tr><td>ID: esri_mapping_renderingRulesSupportedCondition</td></tr>
<tr><td>Name: Selected map has an active georeferencing edit session.<br/>ID: esri_mapping_SceneGeoreferenceCondition</td></tr>
<tr><td>ID: esri_mapping_sceneLayerSelectedCondition</td></tr>
<tr><td>Name: Map Pane View is a 3D map<br/>ID: esri_mapping_SceneMapCondition</td></tr>
<tr><td>ID: esri_mapping_selectionSupportedLayersSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_selectionSupportedSceneLayersSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_selectionSupportsAttributeRulesView</td></tr>
<tr><td>ID: esri_mapping_selectionSupportsContingentValues</td></tr>
<tr><td>ID: esri_mapping_selectionSupportsDesignView</td></tr>
<tr><td>ID: esri_mapping_selectionSupportsDesignViewDomains</td></tr>
<tr><td>ID: esri_mapping_selectionSupportsDesignViewSubtypes</td></tr>
<tr><td>Name: The layer elevation property page can be shown.<br/>ID: esri_mapping_showLayerElevationCondition</td></tr>
<tr><td>ID: esri_mapping_showLocationInfoEnabledCondition</td></tr>
<tr><td>ID: esri_mapping_singleBasicFeatureLayerSelectedCondition</td></tr>
<tr><td>Name: A single binning layer is selected<br/>ID: esri_mapping_singleBinningLayerSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_singleEditingEligibleLayerSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_singleFeatureLayerSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_singleFeatureLayerVersionedSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_singleFeatureLayerVersionedSelectedCondition</td></tr>
<tr><td>Name: A single group layer is selected<br/>ID: esri_mapping_singleGroupLayerSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_singleLabelClassSelectedCondition</td></tr>
<tr><td>Name: A single layer is selected<br/>ID: esri_mapping_singleLayerSelectedCondition</td></tr>
<tr><td>Name: A single link chart entity is selected<br/>ID: esri_mapping_singleLinkChartEntitySelectedCondition</td></tr>
<tr><td>Name: A single link chart relationship is selected<br/>ID: esri_mapping_singleLinkChartRelationshipSelectedCondition</td></tr>
<tr><td>Name: A single link chart is selected<br/>ID: esri_mapping_singleLinkChartSelectedCondition</td></tr>
<tr><td>Name: A single map member is selected<br/>ID: esri_mapping_singleMapMemberSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_singleMdimISLayerSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_singleMdimMosaicImgSubLayerSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_singleMdimMosaicLayerSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_singleMdimRasterLayerSelectedCondition</td></tr>
<tr><td>Name: Exactly one point cloud layer is selected<br/>ID: esri_mapping_singlePointCloudLayerSelectedCondition</td></tr>
<tr><td>Name: A single standalone table is selected<br/>ID: esri_mapping_singleStandaloneTableSelectedCondition</td></tr>
<tr><td>Name: A single standalone table is selected<br/>ID: esri_mapping_singleStandaloneVideoSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_singleStreamLayerSupportTrackLinesSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_singleVoxelLayerSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_singleVoxelLayerSelectedInLocalSceneCondition</td></tr>
<tr><td>ID: esri_mapping_singleVoxelLayerSelectedInLocalSceneConditionEx</td></tr>
<tr><td>Name: A standalone table is selected<br/>ID: esri_mapping_standaloneSubTableSelectedCondition</td></tr>
<tr><td>Name: A standalone table is selected<br/>ID: esri_mapping_standaloneTableSelectedCondition</td></tr>
<tr><td>Name: A standalone video is selected<br/>ID: esri_mapping_standaloneVideoSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_stereoMapViewPane</td></tr>
<tr><td>ID: esri_mapping_streamLayerCondition</td></tr>
<tr><td>ID: esri_mapping_streamLayerSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_streamLayerWithNoTrackIdSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_streamLayerWithTrackIdSelectedCondition</td></tr>
<tr><td>Name: Feature layer using a stream service data connection is not selected<br/>ID: esri_mapping_StreamServiceNotSelectedCondition</td></tr>
<tr><td>Name: No subtype layer or subtype value layer is selected<br/>ID: esri_mapping_subtypeGroupLayerParentAndChildNotSelectedCondition</td></tr>
<tr><td>Name: A Subtype layer is selected<br/>ID: esri_mapping_subtypeGroupLayerSelectedCondition</td></tr>
<tr><td>Name: Subtypes are selected in the fields view for paste.<br/>ID: esri_mapping_subtypesView_copiedCondition</td></tr>
<tr><td>Name: Subtypes are selected in the fields view for cut.<br/>ID: esri_mapping_subtypesView_cutCondition</td></tr>
<tr><td>Name: Subtypes are selected in the fields view for delete.<br/>ID: esri_mapping_subtypesView_deleteCondition</td></tr>
<tr><td>Name: Subtypes have been modified or deleted in the subtypes view.<br/>ID: esri_mapping_subtypesView_hasEditsCondition</td></tr>
<tr><td>Name: Subtypes are selected in the fields view for Undo.<br/>ID: esri_mapping_subtypesView_redoCondition</td></tr>
<tr><td>Name: Subtypes are selected in the fields view for copy.<br/>ID: esri_mapping_subtypesView_selectedCondition</td></tr>
<tr><td>Name: Subtypes are selected in the fields view for Undo.<br/>ID: esri_mapping_subtypesView_undoCondition</td></tr>
<tr><td>Name: No subtype value layer and feature layer using stream service is selected<br/>ID: esri_mapping_subtypeValueLayerAndStreamServiceNotSelectedCondition</td></tr>
<tr><td>Name: No subtype value layer is selected<br/>ID: esri_mapping_SubtypeValueLayerNotSelectedCondition</td></tr>
<tr><td>Name: Parcel Fabric version supports parcel topology rules.<br/>ID: esri_mapping_SupportParcelTopologyRulesCondition</td></tr>
<tr><td>Name: Show the symbology pane<br/>ID: esri_mapping_SymbologyPaneVisibleCondition</td></tr>
<tr><td>Name: The active map view has time enabled.<br/>ID: esri_mapping_timeEnabledCondition</td></tr>
<tr><td>Name: A feature layer or a standalone table is selected<br/>ID: esri_mapping_tocTableCondition</td></tr>
<tr><td>Name: A standalone table is selected but not a sub-table of a layer<br/>ID: esri_mapping_topLevelOnlyStandaloneTableSelectedCondition</td></tr>
<tr><td>Name: A trace network layer is selected<br/>ID: esri_mapping_traceNetworkCondition</td></tr>
<tr><td>Name: A utility network layer is selected<br/>ID: esri_mapping_utilityNetworkCondition</td></tr>
<tr><td>ID: esri_mapping_vectorTileLayersSelectedCondition</td></tr>
<tr><td>Name: License is standard<br/>ID: esri_mapping_versionsView_canAddNewAndReconcileCondition</td></tr>
<tr><td>Name: Version(s) have been selected in the versions view, and the license level is standard or higher<br/>ID: esri_mapping_versionsView_canDeleteCondition</td></tr>
<tr><td>Name: License is standard<br/>ID: esri_mapping_versionsView_canReconcileAndPostCondition</td></tr>
<tr><td>Name: Version(s) have been selected in the versions view, and the license level is standard or higher<br/>ID: esri_mapping_versionsView_canRestoreCondition</td></tr>
<tr><td>Name: Versions have been modified or deleted in the versions view<br/>ID: esri_mapping_versionsView_hasEditsCondition</td></tr>
<tr><td>Name: Version(s) have been selected in the versions view<br/>ID: esri_mapping_versionsView_hasSelectionCondition</td></tr>
<tr><td>Name: 3D Scene or Globe<br/>ID: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td>Name: 3D Scene or Globe or Stereo<br/>ID: esri_mapping_ViewingMode3DOrStereoCondition</td></tr>
<tr><td>ID: esri_mapping_voxelLayersSelectedCondition</td></tr>
<tr><td>ID: esri_mapping_voxelLayersSelectedConditionEx</td></tr>
<tr><td>Name: A WFS Layer is selected<br/>ID: esri_mapping_WfsLayerSelectedCondition</td></tr>
<tr><td>Name: WMS Service layer is selected<br/>ID: esri_mapping_WMSServiceLayerSelectedCondition</td></tr>
<tr><td>Name: WMS sub layer is selected<br/>ID: esri_mapping_WMSSubLayerSelectedCondition</td></tr>
<tr><td>Name: WMTS Service layer is selected<br/>ID: esri_mapping_WMTSServiceLayerSelectedCondition</td></tr>
<tr><td>ID: esri_MappingContainer</td></tr>
<tr><td>ID: esri_StylesContainer</td></tr>
<tr><td>Name: The subtypes view is not read only and has at least one integer field.<br/>ID: esri_subtypes_canManageCondition</td></tr>
<tr><td>ID: esri_versionManager_canDeleteVersion</td></tr>
</table>

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Export Movie<br/>ID: esri_mapping_animationDockPane<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td>Name: Animation Properties<br/>ID: esri_mapping_animationEditorDockPane<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td>Name: Preview Frame<br/>ID: esri_mapping_animationPreviewDockPane<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td>Name: Animation Timeline<br/>ID: esri_mapping_animationTimelineDockPane<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td>Name: Bookmarks<br/>ID: esri_mapping_bookmarksManagerDockPane<br/>Condition: esri_mapping_mapProjectItemCondition</td></tr>
<tr><td>Name: Building Filter<br/>ID: esri_mapping_buildingSceneLayerObject3DRenderingFilterDockPane<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td>Name: Create Scene Layer Package<br/>ID: esri_mapping_createSceneLayerPackageDockPane</td></tr>
<tr><td>Name: Device Location<br/>ID: esri_mapping_deviceLocationInfoDockPane<br/>Condition: esri_mapping_showLocationInfoEnabledCondition</td></tr>
<tr><td>Name: Domain Usage<br/>ID: esri_mapping_domainsinuseDockPane</td></tr>
<tr><td>Name: Feature Class Properties<br/>ID: esri_mapping_featureClassDockPane<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td>Name: Geocode Table<br/>ID: esri_mapping_geocodeTableDockPane<br/>Condition: esri_mapping_onlyTableLayersSelectedCondition</td></tr>
<tr><td>Name: Pop-up<br/>ID: esri_mapping_infoDockPane</td></tr>
<tr><td>Name: Exploratory Analysis<br/>ID: esri_mapping_interactiveAnalysisDockPane</td></tr>
<tr><td>Name: Label Class<br/>ID: esri_mapping_labelClassDockPane<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td>Name: Locate<br/>ID: esri_mapping_locateDockPane<br/>Condition: esri_mapping_locateProvidersReadyToUseWithMap</td></tr>
<tr><td>Name: Configure Pop-ups<br/>ID: esri_mapping_popupsDockPane<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td>Name: Symbology<br/>ID: esri_mapping_symbologyDockPane<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td>Name: History<br/>ID: esri_mapping_temporalViewerDockPane<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td>Name: Voxel Exploration<br/>ID: esri_mapping_voxelLayerExploreDockPane<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
</table>

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Bookmarks<br/>ID: esri_fullmotionvideo_bookmarksNavigateGallery<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td><span title="esri_mapping_addDataGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td><td>Name: Add Data<br/>ID: esri_mapping_addDataGallery<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_animationOverlayGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/OverlayMain32.png"></span></td><td>Name: Add Overlay<br/>ID: esri_mapping_animationOverlayGallery</td></tr>
<tr><td><span title="esri_mapping_attributeRules_addRuleGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td><td>Name: Add Rule<br/>ID: esri_mapping_attributeRules_addRuleGallery<br/>Condition: esri_mapping_attributeRulesView_editable</td></tr>
<tr><td></td><td>Name: Ready to Use Rules<br/>ID: esri_mapping_attributeRules_datareviewerRuleGallery<br/>Condition: esri_mapping_attributeRulesView_reviewer</td></tr>
<tr><td><span title="esri_mapping_basemapGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Basemap32.png"></span></td><td>Name: Basemap<br/>ID: esri_mapping_basemapGallery<br/>Condition: esri_mapping_BasemapGalleryCondition</td></tr>
<tr><td><span title="esri_mapping_bookmarksNavigateGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Bookmark32.png"></span></td><td>Name: Bookmarks<br/>ID: esri_mapping_bookmarksNavigateGallery<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td><span title="esri_mapping_bookmarksUpdateGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/BookmarkRefresh16.png"></span></td><td>Name: Update<br/>ID: esri_mapping_bookmarksUpdateGallery<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_importToKeyframeGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimImport32.png"></span></td><td>Name: Import<br/>ID: esri_mapping_importToKeyframeGallery</td></tr>
<tr><td><span title="esri_mapping_interactiveAnalysisGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ViewGallery32.png"></span></td><td>Name: Exploratory Analysis<br/>ID: esri_mapping_interactiveAnalysisGallery<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td><span title="esri_mapping_labelPlacementStyleGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingRibbonPlacement32.png"></span></td><td>Name: Label Placement Style<br/>ID: esri_mapping_labelPlacementStyleGallery<br/>Condition: esri_mapping_labeledLayer2DCondition</td></tr>
<tr><td><span title="esri_mapping_labelTextSymbolStylesGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingRibbonTextSymbol32.png"></span></td><td>Name: Text Symbol Style<br/>ID: esri_mapping_labelTextSymbolStylesGallery<br/>Condition: esri_mapping_labeledLayerSelectedCondition</td></tr>
<tr><td></td><td>Name: Face Culling<br/>ID: esri_mapping_layer3DFaceCullingGallery<br/>Condition: esri_mapping_FaceCullingCondition</td></tr>
<tr><td></td><td>Name: Lighting<br/>ID: esri_mapping_layer3DLightingGallery<br/>Condition: esri_mapping_LightingCondition</td></tr>
<tr><td><span title="esri_mapping_layerBinsSymbologyGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology32.png"></span></td><td>Name: Symbology<br/>ID: esri_mapping_layerBinsSymbologyGallery<br/>Condition: esri_mapping_EnableSymbologyCondition</td></tr>
<tr><td></td><td>Name: Type<br/>ID: esri_mapping_layerExtrusionTypeGallery<br/>Condition: esri_mapping_onlyFeatureLayersSelectedOn3DViewCondition</td></tr>
<tr><td></td><td>Name: Building Filter<br/>ID: esri_mapping_layerObject3DRenderingFilterGallery</td></tr>
<tr><td><span title="esri_mapping_layerSymbologyGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology32.png"></span></td><td>Name: Symbology<br/>ID: esri_mapping_layerSymbologyGallery<br/>Condition: esri_mapping_EnableSymbologyCondition</td></tr>
<tr><td></td><td>ID: esri_mapping_locateGallery<br/>Condition: esri_mapping_locateProvidersReadyToUseWithMap</td></tr>
<tr><td><span title="esri_mapping_pointCloudLayerSymbologyGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology32.png"></span></td><td>Name: Symbology<br/>ID: esri_mapping_pointCloudLayerSymbologyGallery<br/>Condition: esri_mapping_singlePointCloudLayerSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_previewBasemapGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Basemap32.png"></span></td><td>Name: Basemap<br/>ID: esri_mapping_previewBasemapGallery<br/>Condition: esri_mapping_PreviewBasemapGalleryCondition</td></tr>
<tr><td><span title="esri_mapping_rasterBandCombinationGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/RasterImageBandCombination32.png"></span></td><td>Name: Band Combination<br/>ID: esri_mapping_rasterBandCombinationGallery<br/>Condition: esri_mapping_rasterLayerBandCombinationApplicableCondition</td></tr>
<tr><td><span title="esri_mapping_rasterLayerSymbologyGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology32.png"></span></td><td>Name: Symbology<br/>ID: esri_mapping_rasterLayerSymbologyGallery<br/>Condition: esri_mapping_allRasterLayersSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_rasterMosaicMethodsGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MosaicSortMethod32.png"></span></td><td>Name: Sort<br/>ID: esri_mapping_rasterMosaicMethodsGallery<br/>Condition: esri_mapping_dynamicImageServiceLayerWithTableSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_rasterMosaicOperatorsGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MosaicOperator32.png"></span></td><td>Name: Resolve Overlap<br/>ID: esri_mapping_rasterMosaicOperatorsGallery<br/>Condition: esri_mapping_dynamicImageServiceLayerWithTableSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_rasterRenderingRulesGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/RasterProcessingTemplate32.png"></span></td><td>Name: Processing Templates<br/>ID: esri_mapping_rasterRenderingRulesGallery<br/>Condition: esri_mapping_renderingRulesSupportedCondition</td></tr>
<tr><td><span title="esri_mapping_rasterResamplingTypeGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/RasterImageDisplayResampling32.png"></span></td><td>Name: Resampling Type<br/>ID: esri_mapping_rasterResamplingTypeGallery<br/>Condition: esri_mapping_allRasterLayersSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_rasterStretchTypeGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/RasterImageDisplayStretchType32.png"></span></td><td>Name: Stretch Type<br/>ID: esri_mapping_rasterStretchTypeGallery<br/>Condition: esri_mapping_rasterLayerStretchTypeApplicableCondition</td></tr>
<tr><td><span title="esri_mapping_rasterTemplateGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/RasterFunctionEditor32.png"></span></td><td>Name: Template<br/>ID: esri_mapping_rasterTemplateGallery<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td></td><td>Name: Drawing Mode<br/>ID: esri_mapping_sceneViewModeGallery<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td><span title="esri_mapping_simpleLayerGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddSimpleLayer32.png"></span></td><td>Name: Add Preset<br/>ID: esri_mapping_simpleLayerGallery<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_tableRelatesGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableRelatedData32.png"></span></td><td>Name: Related Data<br/>ID: esri_mapping_tableRelatesGallery</td></tr>
<tr><td></td><td>Name: Filter<br/>ID: esri_mapping_tocFilterGallery</td></tr>
<tr><td><span title="esri_mapping_voxelLayerSymbologyGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology32.png"></span></td><td>Name: Symbology<br/>ID: esri_mapping_voxelLayerSymbologyGallery<br/>Condition: esri_mapping_singleVoxelLayerSelectedInLocalSceneConditionEx</td></tr>
<tr><td><span title="esri_mapping_wmsSubLayerSymbologyGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology32.png"></span></td><td>Name: Symbology<br/>ID: esri_mapping_wmsSubLayerSymbologyGallery<br/>Condition: esri_mapping_WMSSubLayerSelectedCondition</td></tr>
</table>

<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_contingentvalues_designViewGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView16.png"></span></td><td>Name: Design<br/>ID: esri_contingentvalues_designViewGroup</td></tr>
<tr><td><span title="esri_domainview_changesGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_16.png"></span></td><td>Name:  Changes <br/>ID: esri_domainview_changesGroup</td></tr>
<tr><td><span title="esri_domainview_filterGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Filter16.png"></span></td><td>Name: Filter<br/>ID: esri_domainview_filterGroup</td></tr>
<tr><td><span title="esri_fieldview_changesGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_16.png"></span></td><td>Name:  Changes <br/>ID: esri_fieldview_changesGroup</td></tr>
<tr><td><span title="esri_fieldview_designGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView16.png"></span></td><td>Name: Design<br/>ID: esri_fieldview_designGroup</td></tr>
<tr><td><span title="esri_fieldview_filterGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Filter16.png"></span></td><td>Name: Filter<br/>ID: esri_fieldview_filterGroup</td></tr>
<tr><td></td><td>Name: Field Order<br/>ID: esri_fieldview_sortGroup</td></tr>
<tr><td><span title="esri_mapping__pointCloudLayerEffectsGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EffectsTransparency16.png"></span></td><td>Name: Effects<br/>ID: esri_mapping__pointCloudLayerEffectsGroup</td></tr>
<tr><td><span title="esri_mapping_activeRange"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapRange16.png"></span></td><td>Name: Active Range<br/>ID: esri_mapping_activeRange</td></tr>
<tr><td></td><td>Name: Add Rules<br/>ID: esri_mapping_AddAttributeRulesButtonGroup</td></tr>
<tr><td><span title="esri_mapping_animation"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimBuild16.png"></span></td><td>Name: Animation<br/>ID: esri_mapping_animation<br/>Condition: esri_mapping_mapOrDesignViewOrConflictsPanes</td></tr>
<tr><td><span title="esri_mapping_animationAppend"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimAppendKey32.png"></span></td><td>Name: Create<br/>ID: esri_mapping_animationAppend</td></tr>
<tr><td><span title="esri_mapping_animationExport"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimExportMovie32.png"></span></td><td>Name: Export<br/>ID: esri_mapping_animationExport</td></tr>
<tr><td><span title="esri_mapping_animationKeyframe"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimSetKey16.png"></span></td><td>Name: Edit<br/>ID: esri_mapping_animationKeyframe</td></tr>
<tr><td></td><td>Name: Manage<br/>ID: esri_mapping_animationList</td></tr>
<tr><td><span title="esri_mapping_animationOverlay"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/OverlayMain16.png"></span></td><td>Name: Overlay<br/>ID: esri_mapping_animationOverlay</td></tr>
<tr><td><span title="esri_mapping_animationPlayback"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SliderPlay16.png"></span></td><td>Name: Playback<br/>ID: esri_mapping_animationPlayback</td></tr>
<tr><td><span title="esri_mapping_animationVisualization"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LooseCurve16.png"></span></td><td>Name: Display<br/>ID: esri_mapping_animationVisualization</td></tr>
<tr><td><span title="esri_mapping_annotationLayerSymbology"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology16.png"></span></td><td>Name: Drawing<br/>ID: esri_mapping_annotationLayerSymbology</td></tr>
<tr><td><span title="esri_mapping_archiveGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView16.png"></span></td><td>Name: Archiving<br/>ID: esri_mapping_archiveGroup</td></tr>
<tr><td><span title="esri_mapping_AttributeRulesButtonGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_16.png"></span></td><td>Name: Attribute Rules<br/>ID: esri_mapping_AttributeRulesButtonGroup</td></tr>
<tr><td><span title="esri_mapping_AttributeRulesDesignViewGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView16.png"></span></td><td>Name: Design<br/>ID: esri_mapping_AttributeRulesDesignViewGroup</td></tr>
<tr><td></td><td>Name: BIM Cloud<br/>ID: esri_mapping_bimCloudControlsGroup</td></tr>
<tr><td></td><td>Name: Appearance<br/>ID: esri_mapping_binningAppearanceGroup</td></tr>
<tr><td></td><td>Name: Drawing<br/>ID: esri_mapping_binningDrawingGroup</td></tr>
<tr><td><span title="esri_mapping_binningLayerDrawingGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology16.png"></span></td><td>Name: Drawing<br/>ID: esri_mapping_binningLayerDrawingGroup</td></tr>
<tr><td></td><td>Name: Layer<br/>ID: esri_mapping_binningLayerGroup</td></tr>
<tr><td><span title="esri_mapping_binningSizeGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlackUpArrowNoTail16.png"></span></td><td>Name: Size<br/>ID: esri_mapping_binningSizeGroup</td></tr>
<tr><td><span title="esri_mapping_binningSummaryGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Statistics16.png"></span></td><td>Name: Summary<br/>ID: esri_mapping_binningSummaryGroup</td></tr>
<tr><td><span title="esri_mapping_binningThresholdGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapReferenceScale16.png"></span></td><td>Name: Binning Threshold<br/>ID: esri_mapping_binningThresholdGroup</td></tr>
<tr><td></td><td>Name: Conversion<br/>ID: esri_mapping_buildingLayerConversionGroup</td></tr>
<tr><td></td><td>Name: Filter<br/>ID: esri_mapping_buildingLayerObject3DRenderingFilterGroup</td></tr>
<tr><td><span title="esri_mapping_ContingentValuesGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_16.png"></span></td><td>Name: Contingent Values<br/>ID: esri_mapping_ContingentValuesGroup</td></tr>
<tr><td><span title="esri_mapping_currentRange"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapRange16.png"></span></td><td>Name: Current Range<br/>ID: esri_mapping_currentRange</td></tr>
<tr><td><span title="esri_mapping_currentTime"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapTime16.png"></span></td><td>Name: Current Time<br/>ID: esri_mapping_currentTime</td></tr>
<tr><td></td><td>Name: Clipboard<br/>ID: esri_mapping_dataSources_ClipboardGroup</td></tr>
<tr><td></td><td>ID: esri_mapping_dataSources_CloseGroup</td></tr>
<tr><td></td><td>Name: Manage Changes<br/>ID: esri_mapping_dataSources_ManageChangesGroup</td></tr>
<tr><td></td><td>Name: Tools<br/>ID: esri_mapping_dataSources_ReplaceToolsGroup</td></tr>
<tr><td></td><td>Name: View<br/>ID: esri_mapping_dataSources_ViewGroup</td></tr>
<tr><td><span title="esri_mapping_designView_clipboardGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td><td>Name: Clipboard<br/>ID: esri_mapping_designView_clipboardGroup</td></tr>
<tr><td><span title="esri_mapping_designViewGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView16.png"></span></td><td>Name: Design<br/>ID: esri_mapping_designViewGroup</td></tr>
<tr><td><span title="esri_mapping_designViewGroupOnlyFieldsView"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView16.png"></span></td><td>Name: Design<br/>ID: esri_mapping_designViewGroupOnlyFieldsView</td></tr>
<tr><td></td><td>Name: Device Location<br/>ID: esri_mapping_deviceLocationGroup</td></tr>
<tr><td></td><td>Name: Windows<br/>ID: esri_mapping_dockWindows</td></tr>
<tr><td></td><td>Name: Drawing<br/>ID: esri_mapping_elevationDrawingGroup</td></tr>
<tr><td><span title="esri_mapping_elevationEffectsGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EffectsTransparency16.png"></span></td><td>Name: Effects<br/>ID: esri_mapping_elevationEffectsGroup</td></tr>
<tr><td></td><td>Name: Surface<br/>ID: esri_mapping_elevationSurfaceGroup</td></tr>
<tr><td><span title="esri_mapping_featureLayerAttributeGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpen16.png"></span></td><td>Name: Table<br/>ID: esri_mapping_featureLayerAttributeGroup</td></tr>
<tr><td></td><td>Name: Filter Versions<br/>ID: esri_mapping_filterVersionsGroup</td></tr>
<tr><td><span title="esri_mapping_fullRange"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FullRangeExtent16.png"></span></td><td>Name: Full Extent<br/>ID: esri_mapping_fullRange</td></tr>
<tr><td><span title="esri_mapping_fullTime"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FullTimeExtent16.png"></span></td><td>Name: Full Extent<br/>ID: esri_mapping_fullTime</td></tr>
<tr><td><span title="esri_mapping_geocodeToolsGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocator16.png"></span></td><td>Name: Geocoding<br/>ID: esri_mapping_geocodeToolsGroup</td></tr>
<tr><td></td><td>Name: Close<br/>ID: esri_mapping_georeference_CloseGroup<br/>Condition: esri_mapping_SceneGeoreferenceCondition</td></tr>
<tr><td></td><td>Name: Alignment<br/>ID: esri_mapping_georeference_GeoreferenceGroup<br/>Condition: esri_mapping_SceneMapCondition</td></tr>
<tr><td><span title="esri_mapping_georeference_PrepareGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolGroup16.png"></span></td><td>Name: Prepare<br/>ID: esri_mapping_georeference_PrepareGroup<br/>Condition: esri_mapping_SceneGeoreferenceCondition</td></tr>
<tr><td></td><td>Name: Alignment<br/>ID: esri_mapping_georeference_RasterGeoreferenceGroup<br/>Condition: esri_mapping_MapCondition</td></tr>
<tr><td></td><td>Name: Save<br/>ID: esri_mapping_georeference_SaveGroup<br/>Condition: esri_mapping_SceneGeoreferenceCondition</td></tr>
<tr><td><span title="esri_mapping_graphicsLayerArrangeGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Picture16.png"></span></td><td>Name: Arrange<br/>ID: esri_mapping_graphicsLayerArrangeGroup</td></tr>
<tr><td><span title="esri_mapping_graphicsLayerEditGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Picture16.png"></span></td><td>Name: Edit<br/>ID: esri_mapping_graphicsLayerEditGroup</td></tr>
<tr><td><span title="esri_mapping_graphicsLayerInsertGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Picture16.png"></span></td><td>Name: Insert<br/>ID: esri_mapping_graphicsLayerInsertGroup</td></tr>
<tr><td><span title="esri_mapping_graphicsLayerSymbology"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology16.png"></span></td><td>Name: Drawing<br/>ID: esri_mapping_graphicsLayerSymbology</td></tr>
<tr><td><span title="esri_mapping_imageServiceLayerToolsGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingTool16.png"></span></td><td>Name: Tools<br/>ID: esri_mapping_imageServiceLayerToolsGroup</td></tr>
<tr><td><span title="esri_mapping_inquiryGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PopupChartInfographic16.png"></span></td><td>Name: Inquiry<br/>ID: esri_mapping_inquiryGroup</td></tr>
<tr><td><span title="esri_mapping_integratedMeshLayerModificationGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology16.png"></span></td><td>Name: Modification<br/>ID: esri_mapping_integratedMeshLayerModificationGroup</td></tr>
<tr><td><span title="esri_mapping_integratedMeshLayerOperationGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology16.png"></span></td><td>Name: Operation<br/>ID: esri_mapping_integratedMeshLayerOperationGroup</td></tr>
<tr><td><span title="esri_mapping_kmlLayerLabelingTextSymbolGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingRibbonTextSymbol16.png"></span></td><td>Name: Text Symbol<br/>ID: esri_mapping_kmlLayerLabelingTextSymbolGroup</td></tr>
<tr><td><span title="esri_mapping_labelingGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapRibbonLabeling16.png"></span></td><td>Name: Labeling<br/>ID: esri_mapping_labelingGroup</td></tr>
<tr><td><span title="esri_mapping_labelingLabelClassGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingRibbonLabelClass16.png"></span></td><td>Name: Label Class<br/>ID: esri_mapping_labelingLabelClassGroup</td></tr>
<tr><td><span title="esri_mapping_labelingLayerGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingRibbonLayer16.png"></span></td><td>Name: Layer<br/>ID: esri_mapping_labelingLayerGroup</td></tr>
<tr><td><span title="esri_mapping_labelingMapGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapRibbonLabeling16.png"></span></td><td>Name: Map<br/>ID: esri_mapping_labelingMapGroup</td></tr>
<tr><td><span title="esri_mapping_labelingPlacementStyleGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingRibbonPlacement16.png"></span></td><td>Name: Label Placement<br/>ID: esri_mapping_labelingPlacementStyleGroup</td></tr>
<tr><td><span title="esri_mapping_labelingScalesGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerScaleMax16.png"></span></td><td>Name: Visibility Range<br/>ID: esri_mapping_labelingScalesGroup</td></tr>
<tr><td><span title="esri_mapping_labelingTextSymbolGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingRibbonTextSymbol16.png"></span></td><td>Name: Text Symbol<br/>ID: esri_mapping_labelingTextSymbolGroup</td></tr>
<tr><td><span title="esri_mapping_layer3DGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerFaceCullingHideBack16.png"></span></td><td>Name: Faces<br/>ID: esri_mapping_layer3DGroup</td></tr>
<tr><td><span title="esri_mapping_layerArchivingGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseConnectionTime16.png"></span></td><td>Name: Archiving<br/>ID: esri_mapping_layerArchivingGroup</td></tr>
<tr><td><span title="esri_mapping_layerCompareGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EffectsTransparency16.png"></span></td><td>Name: Compare<br/>ID: esri_mapping_layerCompareGroup</td></tr>
<tr><td></td><td>Name: Exclusion<br/>ID: esri_mapping_layerDataExclusionGroup</td></tr>
<tr><td><span title="esri_mapping_layerDefQueryGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SQLQuery16.png"></span></td><td>Name: Definition Query<br/>ID: esri_mapping_layerDefQueryGroup</td></tr>
<tr><td><span title="esri_mapping_layerEffectsGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EffectsTransparency16.png"></span></td><td>Name: Effects<br/>ID: esri_mapping_layerEffectsGroup</td></tr>
<tr><td></td><td>Name: Extrusion<br/>ID: esri_mapping_layerExtrusion</td></tr>
<tr><td><span title="esri_mapping_layerGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent16.png"></span></td><td>Name: Layer<br/>ID: esri_mapping_layerGroup</td></tr>
<tr><td></td><td>Name: Filter<br/>ID: esri_mapping_layerObject3DRenderingFilterGroup</td></tr>
<tr><td><span title="esri_mapping_layerReferenceScaleGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapReferenceScale16.png"></span></td><td>Name: Reference Scale<br/>ID: esri_mapping_layerReferenceScaleGroup</td></tr>
<tr><td><span title="esri_mapping_layerRelationshipsGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSpatialJoin16.png"></span></td><td>Name: Relationship<br/>ID: esri_mapping_layerRelationshipsGroup</td></tr>
<tr><td><span title="esri_mapping_layerScaleVisibilityGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerScaleMax16.png"></span></td><td>Name: Visibility Range<br/>ID: esri_mapping_layerScaleVisibilityGroup</td></tr>
<tr><td><span title="esri_mapping_layerSelectionGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSelectAll16.png"></span></td><td>Name: Selection<br/>ID: esri_mapping_layerSelectionGroup</td></tr>
<tr><td><span title="esri_mapping_layerSymbology"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology16.png"></span></td><td>Name: Drawing<br/>ID: esri_mapping_layerSymbology</td></tr>
<tr><td><span title="esri_mapping_layerSymbologyMixedLayers"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology16.png"></span></td><td>Name: Drawing<br/>ID: esri_mapping_layerSymbologyMixedLayers</td></tr>
<tr><td><span title="esri_mapping_layerSymbologyWMSSubLayers"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology16.png"></span></td><td>Name: Drawing<br/>ID: esri_mapping_layerSymbologyWMSSubLayers</td></tr>
<tr><td><span title="esri_mapping_layerToolsGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerFeatures16.png"></span></td><td>Name: Export<br/>ID: esri_mapping_layerToolsGroup</td></tr>
<tr><td><span title="esri_mapping_layerVersioningGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/VersionManager16.png"></span></td><td>Name: Versioning<br/>ID: esri_mapping_layerVersioningGroup</td></tr>
<tr><td><span title="esri_mapping_lightingAndShading_LAS_PCL"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerFaceCullingHideBack16.png"></span></td><td>Name: Lighting and Shading<br/>ID: esri_mapping_lightingAndShading_LAS_PCL<br/>Condition: esri_mapping_3DLightingAndShading</td></tr>
<tr><td><span title="esri_mapping_lightingAndShadingGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerFaceCullingHideBack16.png"></span></td><td>Name: Lighting and Shading<br/>ID: esri_mapping_lightingAndShadingGroup<br/>Condition: esri_mapping_3DLightingAndShading</td></tr>
<tr><td></td><td>Name: Display<br/>ID: esri_mapping_location_displayGroup</td></tr>
<tr><td></td><td>Name: Navigation<br/>ID: esri_mapping_location_locationNavigationGroup</td></tr>
<tr><td><span title="esri_mapping_mdimRasterLayerAnalysisGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/RasterIScientificVariables16.png"></span></td><td>Name: Analysis<br/>ID: esri_mapping_mdimRasterLayerAnalysisGroup</td></tr>
<tr><td><span title="esri_mapping_mosaicLayerSelectionGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectTool16.png"></span></td><td>Name: Selection<br/>ID: esri_mapping_mosaicLayerSelectionGroup</td></tr>
<tr><td><span title="esri_mapping_navigateGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/3DNavigationTool16.png"></span></td><td>Name: Navigate<br/>ID: esri_mapping_navigateGroup</td></tr>
<tr><td><span title="esri_mapping_navigation"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/NavControl16.png"></span></td><td>Name: Navigation<br/>ID: esri_mapping_navigation<br/>Condition: esri_mapping_mapOrDesignViewOrConflictsPanes</td></tr>
<tr><td><span title="esri_mapping_offlineGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/RasterBandCombinationLandUse16.png"></span></td><td>Name: Offline<br/>ID: esri_mapping_offlineGroup</td></tr>
<tr><td><span title="esri_mapping_organizeStyles"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td><td>Name: Organize<br/>ID: esri_mapping_organizeStyles</td></tr>
<tr><td></td><td>Name: Overprint<br/>ID: esri_mapping_overprint</td></tr>
<tr><td><span title="esri_mapping_pointCloudLayerAppearanceDrawingGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology16.png"></span></td><td>Name: Drawing<br/>ID: esri_mapping_pointCloudLayerAppearanceDrawingGroup</td></tr>
<tr><td><span title="esri_mapping_pointCloudLayerAppearancePointThinningGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PointDensity16.png"></span></td><td>Name: Point Display<br/>ID: esri_mapping_pointCloudLayerAppearancePointThinningGroup</td></tr>
<tr><td></td><td>Name: Profile Viewing<br/>ID: esri_mapping_profileViewGroup<br/>Condition: esri_mapping_ViewingMode3DCondition</td></tr>
<tr><td></td><td>Name: Project<br/>ID: esri_mapping_projectFile</td></tr>
<tr><td><span title="esri_mapping_range"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapRange16.png"></span></td><td>Name: View<br/>ID: esri_mapping_range</td></tr>
<tr><td><span title="esri_mapping_rangePlayback"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SliderPlay16.png"></span></td><td>Name: Playback<br/>ID: esri_mapping_rangePlayback</td></tr>
<tr><td><span title="esri_mapping_rangeStep"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SliderStepForward16.png"></span></td><td>Name: Step<br/>ID: esri_mapping_rangeStep</td></tr>
<tr><td><span title="esri_mapping_rasterLayerCompressionGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/RasterCompression16.png"></span></td><td>Name: Compression<br/>ID: esri_mapping_rasterLayerCompressionGroup</td></tr>
<tr><td><span title="esri_mapping_rasterLayerEnhancementGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EffectsBrightness16.png"></span></td><td>Name: Enhancement<br/>ID: esri_mapping_rasterLayerEnhancementGroup</td></tr>
<tr><td><span title="esri_mapping_rasterLayerImageDisplayOrderGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MosaicSortMethod16.png"></span></td><td>Name: Image Display Order<br/>ID: esri_mapping_rasterLayerImageDisplayOrderGroup</td></tr>
<tr><td><span title="esri_mapping_rasterLayerMultidimensionalGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectTool16.png"></span></td><td>Name: Multidimensional Filter<br/>ID: esri_mapping_rasterLayerMultidimensionalGroup</td></tr>
<tr><td><span title="esri_mapping_rasterLayerProcessingTemplatesGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/RasterProcessingTemplate16.png"></span></td><td>Name: Processing<br/>ID: esri_mapping_rasterLayerProcessingTemplatesGroup</td></tr>
<tr><td><span title="esri_mapping_rasterLayerRenderingGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology16.png"></span></td><td>Name: Rendering<br/>ID: esri_mapping_rasterLayerRenderingGroup</td></tr>
<tr><td><span title="esri_mapping_rasterLayerRotateGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/RasterImageTopUp16.png"></span></td><td>Name: Rotate<br/>ID: esri_mapping_rasterLayerRotateGroup</td></tr>
<tr><td><span title="esri_mapping_rasterLayerToolsGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingTool16.png"></span></td><td>Name: Tools<br/>ID: esri_mapping_rasterLayerToolsGroup</td></tr>
<tr><td><span title="esri_mapping_sceneGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Bring_To_Front32.png"></span></td><td>Name: Scene<br/>ID: esri_mapping_sceneGroup<br/>Condition: esri_mapping_mapOrDesignViewOrConflictsPanes</td></tr>
<tr><td><span title="esri_mapping_sceneLayerSelectionGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSelectAll16.png"></span></td><td>Name: Selection<br/>ID: esri_mapping_sceneLayerSelectionGroup</td></tr>
<tr><td><span title="esri_mapping_sceneLayerSymbology"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology16.png"></span></td><td>Name: Drawing<br/>ID: esri_mapping_sceneLayerSymbology</td></tr>
<tr><td><span title="esri_mapping_selectionGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectTool16.png"></span></td><td>Name: Selection<br/>ID: esri_mapping_selectionGroup</td></tr>
<tr><td></td><td>Name: Streaming Data<br/>ID: esri_mapping_streamingDataGroup</td></tr>
<tr><td></td><td>Name: Previous Observations<br/>ID: esri_mapping_streamLayerPreviousObservations<br/>Condition: esri_mapping_streamLayerWithNoTrackIdSelectedCondition</td></tr>
<tr><td><span title="esri_mapping_streamLayerSymbology"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology16.png"></span></td><td>Name: Drawing<br/>ID: esri_mapping_streamLayerSymbology</td></tr>
<tr><td><span title="esri_mapping_subtypeGroupLayerSymbology"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology16.png"></span></td><td>Name: Drawing<br/>ID: esri_mapping_subtypeGroupLayerSymbology</td></tr>
<tr><td><span title="esri_mapping_syncViewGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SyncCenter16.png"></span></td><td>Name: Link<br/>ID: esri_mapping_syncViewGroup<br/>Condition: esri_mapping_mapOrDesignViewOrConflictsPanes</td></tr>
<tr><td><span title="esri_mapping_thumbnailGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ItemThumbnailCreate16.png"></span></td><td>Name: Thumbnail<br/>ID: esri_mapping_thumbnailGroup<br/>Condition: esri_mapping_mapOrDesignViewOrConflictsPanes</td></tr>
<tr><td><span title="esri_mapping_time"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapTime16.png"></span></td><td>Name: View<br/>ID: esri_mapping_time</td></tr>
<tr><td><span title="esri_mapping_timePlayback"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SliderPlay16.png"></span></td><td>Name: Playback<br/>ID: esri_mapping_timePlayback</td></tr>
<tr><td><span title="esri_mapping_timeSnapping"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FullTimeExtent16.png"></span></td><td>Name: Snapping<br/>ID: esri_mapping_timeSnapping</td></tr>
<tr><td><span title="esri_mapping_timeStep"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SliderStepForward16.png"></span></td><td>Name: Step<br/>ID: esri_mapping_timeStep</td></tr>
<tr><td><span title="esri_mapping_timeZoneGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FullTimeExtent16.png"></span></td><td>Name: Time Zone<br/>ID: esri_mapping_timeZoneGroup</td></tr>
<tr><td></td><td>Name: Version Administration<br/>ID: esri_mapping_VersionAdministrationGroup</td></tr>
<tr><td></td><td>Name: Manage Versions<br/>ID: esri_mapping_VersionChangesGroup</td></tr>
<tr><td><span title="esri_mapping_versionMapViewGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ChangeVersion16.png"></span></td><td>Name:  Map View <br/>ID: esri_mapping_versionMapViewGroup</td></tr>
<tr><td><span title="esri_mapping_viewClippingGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingClipFeatures16.png"></span></td><td>Name: View Clipping<br/>ID: esri_mapping_viewClippingGroup<br/>Condition: esri_mapping_mapOrDesignViewOrConflictsPanes</td></tr>
<tr><td><span title="esri_mapping_viewGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Map16.png"></span></td><td>Name: View<br/>ID: esri_mapping_viewGroup<br/>Condition: esri_mapping_mapOrDesignViewOrConflictsPanes</td></tr>
<tr><td></td><td>Name: Explore<br/>ID: esri_mapping_voxelLayerDataExploreGroup</td></tr>
<tr><td></td><td>Name: Drawing<br/>ID: esri_mapping_voxelLayerDrawingGroup</td></tr>
<tr><td></td><td>Name: Elevation<br/>ID: esri_mapping_voxelLayerElevationGroup</td></tr>
<tr><td></td><td>Name: Isosurface<br/>ID: esri_mapping_voxelLayerIsosurfaceGroup</td></tr>
<tr><td></td><td>Name: Lighting<br/>ID: esri_mapping_voxelLayerLightingGroup</td></tr>
<tr><td></td><td>Name: Variable<br/>ID: esri_mapping_voxelLayerVariableGroup</td></tr>
<tr><td><span title="esri_project_mapping_home"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylesFolder16.png"></span></td><td>Name: Project<br/>ID: esri_project_mapping_home</td></tr>
<tr><td><span title="esri_project_styles"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylesFolder16.png"></span></td><td>Name: Styles<br/>ID: esri_project_styles</td></tr>
<tr><td><span title="esri_project_styles_create"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylesFolder16.png"></span></td><td>Name: Create<br/>ID: esri_project_styles_create</td></tr>
<tr><td><span title="esri_project_styles_manage"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylesFolder16.png"></span></td><td>Name: Manage<br/>ID: esri_project_styles_manage</td></tr>
<tr><td><span title="esri_project_styles_project"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylesFolder16.png"></span></td><td>Name: Project<br/>ID: esri_project_styles_project</td></tr>
<tr><td></td><td>Name:  Changes <br/>ID: esri_subtypeview_changesGroup</td></tr>
<tr><td><span title="esri_subtypeview_designViewGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView16.png"></span></td><td>Name: Design<br/>ID: esri_subtypeview_designViewGroup</td></tr>
<tr><td><span title="esri_subtypeview_managementGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSubtypeManager16.png"></span></td><td>Name: Subtypes<br/>ID: esri_subtypeview_managementGroup</td></tr>
</table>

<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Feature Layers<br/>ID: esri_catalog_parcelFeatureLayersPropertyPage</td></tr>
<tr><td>Name: Parcel Rules<br/>ID: esri_catalog_parcelRulesPropertyPage<br/>Condition: esri_mapping_SupportParcelTopologyRulesCondition</td></tr>
<tr><td>Name: Annotation Class<br/>ID: esri_mapping_annotationSubLayerAnnotationClassPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_annotationSubLayerGeneralPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_annotationSubLayerGeneralPage</td></tr>
<tr><td>Name: Summary Statistics<br/>ID: esri_mapping_binningSummaryStatisticsPage</td></tr>
<tr><td>Name: Clip Layers<br/>ID: esri_mapping_clipLayersPropertyPage<br/>Condition: esri_mapping_mapNotBaseMapCondition</td></tr>
<tr><td>Name: Color Management<br/>ID: esri_mapping_colorManagementPropertyPage</td></tr>
<tr><td>Name: About the locator<br/>ID: esri_mapping_CompositeLocatorGeneralPropertyPage</td></tr>
<tr><td>Name: Input fields<br/>ID: esri_mapping_CompositeLocatorInputAddressFieldsPropertyPage</td></tr>
<tr><td>Name: Participating locators<br/>ID: esri_mapping_CompositeLocatorInputMappingPropertyPage</td></tr>
<tr><td>Name: Outputs<br/>ID: esri_mapping_CompositeLocatorOutputsPropertyPage</td></tr>
<tr><td>Name: Performance<br/>ID: esri_mapping_CompositeLocatorPerformancePropertyPage</td></tr>
<tr><td>Name: Result order<br/>ID: esri_mapping_CompositeLocatorResultOrder</td></tr>
<tr><td>Name: Coordinate Systems<br/>ID: esri_mapping_coordinateSystemPropertyPage</td></tr>
<tr><td>Name: Extent<br/>ID: esri_mapping_customFullExtentMapPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_mapping_descriptionPropertyPage</td></tr>
<tr><td>Name: Display<br/>ID: esri_mapping_dynamicServiceLayerDisplayPropertyPage<br/>Condition: esri_mapping_compositeSublayerNotSelectedCondition</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalElevationSourcePropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalElevationSourcePropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalGroupLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalGroupLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalGroupLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalGroupLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalGroupLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLinkChartLinkSetPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLinkChartNodeSetPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalLinkChartPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalMapPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalMultiMapPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalStandaloneTablePropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalStandaloneVideoPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalTimelineLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_generalTimelinePropertyPage</td></tr>
<tr><td>Name: Standard Heights<br/>ID: esri_mapping_heightListPropertyPage</td></tr>
<tr><td>Name: Illumination<br/>ID: esri_mapping_illuminationPropertyPage</td></tr>
<tr><td>Name: Joins<br/>ID: esri_mapping_joinsPropertyPage<br/>Condition: esri_mapping_subtypeValueLayerAndStreamServiceNotSelectedCondition</td></tr>
<tr><td>Name: Joins<br/>ID: esri_mapping_joinsPropertyPage</td></tr>
<tr><td>Name: Labels<br/>ID: esri_mapping_labelGeneralMultiMapPropertyPage<br/>Condition: esri_mapping_notStereoMapViewPane</td></tr>
<tr><td>Name: Labels<br/>ID: esri_mapping_labelGeneralPropertyPage<br/>Condition: esri_mapping_notStereoMapViewPane</td></tr>
<tr><td>Name: Cache<br/>ID: esri_mapping_layerCachePropertyPage<br/>Condition: esri_mapping_compositeSublayerAndStreamServiceNotSelectedCondition</td></tr>
<tr><td>Name: Cache<br/>ID: esri_mapping_layerCachePropertyPage<br/>Condition: esri_mapping_compositeSublayerAndStreamServiceNotSelectedCondition</td></tr>
<tr><td>Name: Cache<br/>ID: esri_mapping_layerCachePropertyPage<br/>Condition: esri_mapping_compositeSublayerNotSelectedCondition</td></tr>
<tr><td>Name: Cache<br/>ID: esri_mapping_layerCachePropertyPage<br/>Condition: esri_mapping_compositeSublayerNotSelectedCondition</td></tr>
<tr><td>Name: Cache<br/>ID: esri_mapping_layerCachePropertyPage<br/>Condition: esri_mapping_compositeSublayerNotSelectedCondition</td></tr>
<tr><td>Name: Cache<br/>ID: esri_mapping_layerCachePropertyPage<br/>Condition: esri_mapping_compositeSublayerNotSelectedCondition</td></tr>
<tr><td>Name: Cache<br/>ID: esri_mapping_layerCachePropertyPage<br/>Condition: esri_mapping_compositeSublayerNotSelectedCondition</td></tr>
<tr><td>Name: Cache<br/>ID: esri_mapping_layerCachePropertyPage<br/>Condition: esri_mapping_compositeSublayerNotSelectedCondition</td></tr>
<tr><td>Name: Cache<br/>ID: esri_mapping_layerCachePropertyPage<br/>Condition: esri_mapping_compositeSublayerNotSelectedCondition</td></tr>
<tr><td>Name: Cache<br/>ID: esri_mapping_layerCachePropertyPage<br/>Condition: esri_mapping_compositeSublayerNotSelectedCondition</td></tr>
<tr><td>Name: Cache<br/>ID: esri_mapping_layerCachePropertyPage<br/>Condition: esri_mapping_compositeSublayerNotSelectedCondition</td></tr>
<tr><td>Name: Cache<br/>ID: esri_mapping_layerCachePropertyPage</td></tr>
<tr><td>Name: Cache<br/>ID: esri_mapping_layerCachePropertyPage</td></tr>
<tr><td>Name: Cache<br/>ID: esri_mapping_layerCachePropertyPage<br/>Condition: esri_mapping_compositeSublayerNotSelectedCondition</td></tr>
<tr><td>Name: Cache<br/>ID: esri_mapping_layerCachePropertyPage<br/>Condition: esri_mapping_compositeSublayerNotSelectedCondition</td></tr>
<tr><td>Name: Cache<br/>ID: esri_mapping_layerCachePropertyPage<br/>Condition: esri_mapping_compositeSublayerNotSelectedCondition</td></tr>
<tr><td>Name: Cache<br/>ID: esri_mapping_layerCachePropertyPage<br/>Condition: esri_mapping_compositeSublayerNotSelectedCondition</td></tr>
<tr><td>Name: Cache<br/>ID: esri_mapping_layerCachePropertyPage<br/>Condition: esri_mapping_compositeSublayerNotSelectedCondition</td></tr>
<tr><td>Name: Definition Query<br/>ID: esri_mapping_layerDefintionQueryPage<br/>Condition: esri_mapping_SubtypeValueLayerNotSelectedCondition</td></tr>
<tr><td>Name: Definition Query<br/>ID: esri_mapping_layerDefintionQueryPage</td></tr>
<tr><td>Name: Definition Query<br/>ID: esri_mapping_layerDefintionQueryPage</td></tr>
<tr><td>Name: Definition Query<br/>ID: esri_mapping_layerDefintionQueryPage<br/>Condition: esri_mapping_imageServiceLayerWithTableSelectedCondition</td></tr>
<tr><td>Name: Definition Query<br/>ID: esri_mapping_layerDefintionQueryPage</td></tr>
<tr><td>Name: Display<br/>ID: esri_mapping_layerDisplayPropertyPage</td></tr>
<tr><td>Name: Display<br/>ID: esri_mapping_layerDisplayPropertyPage</td></tr>
<tr><td>Name: Display<br/>ID: esri_mapping_layerDisplayPropertyPage</td></tr>
<tr><td>Name: Elevation<br/>ID: esri_mapping_layerElevationPropertyPage<br/>Condition: esri_mapping_showLayerElevationCondition</td></tr>
<tr><td>Name: Elevation<br/>ID: esri_mapping_layerElevationPropertyPage<br/>Condition: esri_mapping_showLayerElevationCondition</td></tr>
<tr><td>Name: Elevation<br/>ID: esri_mapping_layerElevationPropertyPage<br/>Condition: esri_mapping_showLayerElevationCondition</td></tr>
<tr><td>Name: Elevation<br/>ID: esri_mapping_layerElevationPropertyPage<br/>Condition: esri_mapping_showLayerElevationCondition</td></tr>
<tr><td>Name: Elevation<br/>ID: esri_mapping_layerElevationPropertyPage<br/>Condition: esri_mapping_showLayerElevationCondition</td></tr>
<tr><td>Name: Elevation<br/>ID: esri_mapping_layerElevationPropertyPage<br/>Condition: esri_mapping_showLayerElevationCondition</td></tr>
<tr><td>Name: Elevation<br/>ID: esri_mapping_layerElevationPropertyPage<br/>Condition: esri_mapping_showLayerElevationCondition</td></tr>
<tr><td>Name: Elevation<br/>ID: esri_mapping_layerElevationPropertyPage<br/>Condition: esri_mapping_compositeSublayerNotSelectedCondition</td></tr>
<tr><td>Name: Elevation<br/>ID: esri_mapping_layerElevationPropertyPage<br/>Condition: esri_mapping_compositeSublayerNotSelectedCondition</td></tr>
<tr><td>Name: Elevation<br/>ID: esri_mapping_layerElevationPropertyPage<br/>Condition: esri_mapping_compositeSublayerNotSelectedCondition</td></tr>
<tr><td>Name: Elevation<br/>ID: esri_mapping_layerElevationPropertyPage<br/>Condition: esri_mapping_showLayerElevationCondition</td></tr>
<tr><td>Name: Elevation<br/>ID: esri_mapping_layerElevationPropertyPage<br/>Condition: esri_mapping_showLayerElevationCondition</td></tr>
<tr><td>Name: Elevation<br/>ID: esri_mapping_layerElevationPropertyPage<br/>Condition: esri_mapping_showLayerElevationCondition</td></tr>
<tr><td>Name: Elevation<br/>ID: esri_mapping_layerElevationPropertyPage<br/>Condition: esri_mapping_showLayerElevationCondition</td></tr>
<tr><td>Name: Elevation<br/>ID: esri_mapping_layerElevationPropertyPage<br/>Condition: esri_mapping_showLayerElevationCondition</td></tr>
<tr><td>Name: Indexes<br/>ID: esri_mapping_layerIndexesPropertyPage<br/>Condition: esri_mapping_isSelectedFeatureLayerValidForIndexesCondition</td></tr>
<tr><td>Name: Index<br/>ID: esri_mapping_layerIndexesPropertyPage</td></tr>
<tr><td>Name: Display<br/>ID: esri_mapping_layerISDisplayPage<br/>Condition: esri_mapping_imageServiceLayerWithTableSelectedCondition</td></tr>
<tr><td>Name: Display<br/>ID: esri_mapping_layerMosaicDisplayPage</td></tr>
<tr><td>Name: Mosaic<br/>ID: esri_mapping_layerMosaicRulePage<br/>Condition: esri_mapping_dynamicImageServiceLayerWithTableSelectedCondition</td></tr>
<tr><td>Name: Mosaic<br/>ID: esri_mapping_layerMosaicRulePage<br/>Condition: esri_mapping_dynamicImageServiceLayerWithTableSelectedCondition</td></tr>
<tr><td>Name: Diagram Properties<br/>ID: esri_mapping_layerNetworkDiagramPropertiesPage</td></tr>
<tr><td>Name: Network Properties<br/>ID: esri_mapping_layerNetworkPropertiesPage</td></tr>
<tr><td>Name: Processing Templates<br/>ID: esri_mapping_layerProcessingTemplatePage<br/>Condition: esri_mapping_imageServiceAndMosaicLayerSelectedCondition</td></tr>
<tr><td>Name: Processing Templates<br/>ID: esri_mapping_layerProcessingTemplatePage<br/>Condition: esri_mapping_renderingRulesSupportedCondition</td></tr>
<tr><td>Name: Processing Templates<br/>ID: esri_mapping_layerProcessingTemplatePage<br/>Condition: esri_mapping_renderingRulesSupportedCondition</td></tr>
<tr><td>Name: Range<br/>ID: esri_mapping_layerRangePage<br/>Condition: esri_mapping_SubtypeValueLayerNotSelectedCondition</td></tr>
<tr><td>Name: Range<br/>ID: esri_mapping_layerRangePage</td></tr>
<tr><td>Name: Range<br/>ID: esri_mapping_layerRangePage</td></tr>
<tr><td>Name: Range<br/>ID: esri_mapping_layerRangePage<br/>Condition: esri_mapping_netcdfOrMdimRasterDataSourceSelectedCondition</td></tr>
<tr><td>Name: Range<br/>ID: esri_mapping_layerRangePage<br/>Condition: esri_mapping_dynamicImageServiceLayerWithTableSelectedCondition</td></tr>
<tr><td>Name: Display<br/>ID: esri_mapping_layerRasterDisplayPage</td></tr>
<tr><td>Name: Selection<br/>ID: esri_mapping_layerSelectionPropertyPage</td></tr>
<tr><td>Name: Selection<br/>ID: esri_mapping_layerSelectionPropertyPage</td></tr>
<tr><td>Name: Selection<br/>ID: esri_mapping_layerSelectionPropertyPage<br/>Condition: esri_mapping_imageServiceLayerWithTableSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_layerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Time<br/>ID: esri_mapping_layerTimePage<br/>Condition: esri_mapping_subtypeValueLayerAndStreamServiceNotSelectedCondition</td></tr>
<tr><td>Name: Time<br/>ID: esri_mapping_layerTimePage</td></tr>
<tr><td>Name: Time<br/>ID: esri_mapping_layerTimePage</td></tr>
<tr><td>Name: Time<br/>ID: esri_mapping_layerTimePage<br/>Condition: esri_mapping_netcdfOrMdimRasterDataSourceSelectedCondition</td></tr>
<tr><td>Name: Time<br/>ID: esri_mapping_layerTimePage<br/>Condition: esri_mapping_dynamicImageServiceLayerWithTableSelectedCondition</td></tr>
<tr><td>Name: Alternate Name Tables<br/>ID: esri_mapping_locatorEagleAlternateDataPropertyPage</td></tr>
<tr><td>Name: About the locator<br/>ID: esri_mapping_locatorEagleGeneralPropertyPage</td></tr>
<tr><td>Name: Geocoding options<br/>ID: esri_mapping_locatorEagleGeocodingOptionsPropertyPage</td></tr>
<tr><td>Name: Input fields<br/>ID: esri_mapping_locatorEagleInputFieldsPropertyPage</td></tr>
<tr><td>Name: Output fields<br/>ID: esri_mapping_locatorEagleOutputsPropertyPage</td></tr>
<tr><td>Name: Performance<br/>ID: esri_mapping_locatorEaglePerformancePropertyPage</td></tr>
<tr><td>Name: Reference Data Tables<br/>ID: esri_mapping_locatorEagleReferenceDataPropertyPage</td></tr>
<tr><td>Name: About the locator<br/>ID: esri_mapping_LocatorGeneralPropertyPage</td></tr>
<tr><td>Name: Geocoding options<br/>ID: esri_mapping_locatorGeocodingOptionsPropertyPage</td></tr>
<tr><td>Name: Input fields<br/>ID: esri_mapping_locatorInputAddressFieldsPropertyPage</td></tr>
<tr><td>Name: Outputs<br/>ID: esri_mapping_locatorOutputsPropertyPage</td></tr>
<tr><td>Name: Performance<br/>ID: esri_mapping_locatorPerformancePropertyPage</td></tr>
<tr><td>Name: Place name alias table<br/>ID: esri_mapping_locatorPlaceNameAliasTablePropertyPage</td></tr>
<tr><td>Name: Reference data tables<br/>ID: esri_mapping_locatorReferenceDataTablesPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_multiGeneralLinkChartLinkSetPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_multiGeneralLinkChartNodeSetPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_multiGeneralLinkChartPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_multiGeneralStandaloneTablePropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_multiGeneralStandaloneVideoPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_multiGeneralTimelineLayerPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_multiGeneralTimelinePropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_multiLayerPropertySheet</td></tr>
<tr><td>Name: Travel Mode<br/>ID: esri_mapping_naLayerTravelModePropertyPage</td></tr>
<tr><td>Name: Cache<br/>ID: esri_mapping_pointCloudLayerCachePropertyPage</td></tr>
<tr><td>Name: Elevation<br/>ID: esri_mapping_pointCloudLayerElevationPropertyPage</td></tr>
<tr><td>Name: Point Cloud Layer Filter<br/>ID: esri_mapping_pointCloudLayerFilterPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_mapping_pointCloudLayerGeneralPropertyPage</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_pointCloudLayerSourcePropertyPage<br/>Condition: esri_mapping_dataLayerSelectedCondition</td></tr>
<tr><td>Name: Query Parameters<br/>ID: esri_mapping_queryParametersPropertyPage<br/>Condition: esri_mapping_queryDataSourceSelectedCondition</td></tr>
<tr><td>Name: Relates<br/>ID: esri_mapping_relatesPropertyPage<br/>Condition: esri_mapping_subtypeValueLayerAndStreamServiceNotSelectedCondition</td></tr>
<tr><td>Name: Relates<br/>ID: esri_mapping_relatesPropertyPage<br/>Condition: esri_mapping_subtypeValueLayerAndStreamServiceNotSelectedCondition</td></tr>
<tr><td>Name: Relates<br/>ID: esri_mapping_relatesPropertyPage</td></tr>
<tr><td>Name: Relates<br/>ID: esri_mapping_relatesPropertyPage</td></tr>
<tr><td>Name: Scale Format<br/>ID: esri_mapping_scaleFormatPropertyPage</td></tr>
<tr><td>Name: Standard Scales<br/>ID: esri_mapping_scaleListPropertyPage</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_SourcePropertyPage</td></tr>
<tr><td>Name: Selection<br/>ID: esri_mapping_standaloneSelectionPropertyPage</td></tr>
<tr><td>Name: Definition Query<br/>ID: esri_mapping_standaloneTableDefinitionQueryPropertyPage</td></tr>
<tr><td>Name: Display<br/>ID: esri_mapping_standaloneTableDisplayPropertyPage</td></tr>
<tr><td>Name: Indexes<br/>ID: esri_mapping_StandaloneTableIndexesPropertyPage<br/>Condition: esri_mapping_isSelectedTableValidForIndexesCondition</td></tr>
<tr><td>Name: Joins<br/>ID: esri_mapping_standaloneTableJoinsPropertyPage</td></tr>
<tr><td>Name: Relates<br/>ID: esri_mapping_standaloneTableRelatesPropertyPage</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_standaloneTableSourcePropertyPage</td></tr>
<tr><td>Name: Source<br/>ID: esri_mapping_standaloneVideoSourcePropertyPage</td></tr>
<tr><td>Name: Stereo<br/>ID: esri_mapping_stereoScopicPropertyPage<br/>Condition: esri_mapping_stereoMapViewPane</td></tr>
<tr><td>Name: Subtype<br/>ID: esri_mapping_subtypeLayersPropertyPage</td></tr>
<tr><td>Name: WMTS<br/>ID: esri_mapping_tiledServiceLayerConfigurationPropertyPage<br/>Condition: esri_mapping_WMTSServiceLayerSelectedCondition</td></tr>
<tr><td>Name: Errors<br/>ID: esri_mapping_topologyErrorsPropertyPage</td></tr>
<tr><td>Name: Feature Layers<br/>ID: esri_mapping_topologyFeatureLayersPropertyPage</td></tr>
<tr><td>Name: Rules<br/>ID: esri_mapping_topologyRulesPropertyPage</td></tr>
<tr><td>Name: Network Attributes<br/>ID: esri_mapping_traceNetworkAttributesPropertyPage</td></tr>
<tr><td>Name: Network Diagrams<br/>ID: esri_mapping_traceNetworkDiagramsPropertyPage</td></tr>
<tr><td>Name: Trace Network<br/>ID: esri_mapping_traceNetworkPropertyPage</td></tr>
<tr><td>Name: Network Topology<br/>ID: esri_mapping_traceNetworkTopologyPropertyPage</td></tr>
<tr><td>Name: Transformation<br/>ID: esri_mapping_transformationPropertyPage</td></tr>
<tr><td>Name: Network Diagrams<br/>ID: esri_mapping_utilityNetworkDiagramsPropertyPage</td></tr>
<tr><td>Name: WFS<br/>ID: esri_mapping_wfsPropertyPage<br/>Condition: esri_mapping_WfsLayerSelectedCondition</td></tr>
<tr><td>Name: Layers<br/>ID: esri_mapping_WMSLayersPropertyPage<br/>Condition: esri_mapping_WMSServiceLayerSelectedCondition</td></tr>
</table>

<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Open 2D Layers context menu<br/>ID: esri_mapping_2DCategoryContextMenu</td></tr>
<tr><td></td><td>Name: Open scene context menu<br/>ID: esri_mapping_3d_mapContextMenu</td></tr>
<tr><td></td><td>Name: Open 3D Layers context menu<br/>ID: esri_mapping_3DCategoryContextMenu</td></tr>
<tr><td><span title="esri_mapping_addDataMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td><td>Name: Add To New<br/>ID: esri_mapping_addDataMenu</td></tr>
<tr><td><span title="esri_mapping_addStyleMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylexFileAdd32.png"></span></td><td>Name: Add<br/>ID: esri_mapping_addStyleMenu</td></tr>
<tr><td></td><td>Name: Control Points<br/>ID: esri_mapping_animationControlPointMenu</td></tr>
<tr><td></td><td>Name: Look At<br/>ID: esri_mapping_animationLookAtMenu</td></tr>
<tr><td></td><td>Name: Edit Animation<br/>ID: esri_mapping_animationMoveHandle2DMenu</td></tr>
<tr><td></td><td>Name: Edit Animation<br/>ID: esri_mapping_animationMoveHandle3DMenu</td></tr>
<tr><td></td><td>Name: Edit Animation<br/>ID: esri_mapping_animationMoveHandleCP_2DMenu</td></tr>
<tr><td></td><td>Name: Edit Animation<br/>ID: esri_mapping_animationMoveHandleCP_3DMenu</td></tr>
<tr><td></td><td>Name: Annotation sublayer properties<br/>ID: esri_mapping_annotationSubLayerContextMenu</td></tr>
<tr><td></td><td>Name: Band Combinations<br/>ID: esri_mapping_bandCombinationMenu</td></tr>
<tr><td></td><td>Name: View<br/>ID: esri_mapping_basemapContextMenu</td></tr>
<tr><td><span title="esri_mapping_basemapConvertMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/3D2DDisplay32.png"></span></td><td>Name: Convert<br/>ID: esri_mapping_basemapConvertMenu</td></tr>
<tr><td></td><td>Name: Open binning layer context menu<br/>ID: esri_mapping_binningLayerContextMenu</td></tr>
<tr><td></td><td>Name: Bookmark Options<br/>ID: esri_mapping_bookmarkOptionsMenu</td></tr>
<tr><td></td><td>Name: Open layer context menu<br/>ID: esri_mapping_buildingDisciplineLayerContextMenu</td></tr>
<tr><td></td><td>Name: Open layer context menu<br/>ID: esri_mapping_buildingDisciplineSceneLayerContextMenu</td></tr>
<tr><td></td><td>Name: Open layer context menu<br/>ID: esri_mapping_buildingLayerContextMenu</td></tr>
<tr><td></td><td>Name: Open layer context menu<br/>ID: esri_mapping_buildingSceneLayerContextMenu</td></tr>
<tr><td></td><td>Name: View<br/>ID: esri_mapping_containmentMapContextMenu</td></tr>
<tr><td></td><td>Name: Convert Coordinates<br/>ID: esri_mapping_ConvertCoordinatesMenu</td></tr>
<tr><td></td><td>Name: Data Source<br/>ID: esri_mapping_dataSourceContextMenu</td></tr>
<tr><td></td><td>Name: Design<br/>ID: esri_mapping_designViewMenu</td></tr>
<tr><td></td><td>Name: Design<br/>ID: esri_mapping_designViewUnregisteredMenu</td></tr>
<tr><td></td><td>Name: Open elevation surface context menu<br/>ID: esri_mapping_ElevationSourceContextMenu</td></tr>
<tr><td></td><td>Name: Open elevation surface category context menu<br/>ID: esri_mapping_ElevationSurfaceCategoryContextMenu</td></tr>
<tr><td></td><td>Name: Open elevation surface context menu<br/>ID: esri_mapping_ElevationSurfaceContextMenu</td></tr>
<tr><td></td><td>Name: Cut and Fill<br/>ID: esri_mapping_exploratoryCutFillMenu</td></tr>
<tr><td></td><td>Name: Line of Sight<br/>ID: esri_mapping_exploratoryLOSMenu</td></tr>
<tr><td></td><td>Name: Slice<br/>ID: esri_mapping_exploratorySliceBoxMenu</td></tr>
<tr><td></td><td>Name: Slice<br/>ID: esri_mapping_exploratorySliceCylinderMenu</td></tr>
<tr><td></td><td>Name: Slice<br/>ID: esri_mapping_exploratorySliceRectMenu</td></tr>
<tr><td></td><td>Name: Slice<br/>ID: esri_mapping_exploratorySliceSphereMenu</td></tr>
<tr><td></td><td>Name: View Dome<br/>ID: esri_mapping_exploratoryViewDomeMenu</td></tr>
<tr><td></td><td>Name: Viewshed<br/>ID: esri_mapping_exploratoryViewshedMenu</td></tr>
<tr><td></td><td>Name: View<br/>ID: esri_mapping_FileStyleContextMenu</td></tr>
<tr><td></td><td>Name: View<br/>ID: esri_mapping_FileStylxContextMenu</td></tr>
<tr><td></td><td>Name: Open graphics Layer layer context menu<br/>ID: esri_mapping_graphicsLayerContextMenu</td></tr>
<tr><td></td><td>Name: Open group layer context menu<br/>ID: esri_mapping_groupLayerContextMenu</td></tr>
<tr><td></td><td>Name: Open image service context menu<br/>ID: esri_mapping_imageServiceLayerContextMenu</td></tr>
<tr><td><span title="esri_mapping_importStyleMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylxFileImport32.png"></span></td><td>Name: Import<br/>ID: esri_mapping_importStyleMenu</td></tr>
<tr><td></td><td>Name: Open layer context menu<br/>ID: esri_mapping_integratedMeshContextMenu</td></tr>
<tr><td></td><td>Name: Selection<br/>ID: esri_mapping_integratedMeshsceneLayer_selectionSubMenu</td></tr>
<tr><td></td><td>ID: esri_mapping_kmlFeatureContextMenu</td></tr>
<tr><td></td><td>Name: Open KML layer context menu<br/>ID: esri_mapping_kmlLayerContextMenu</td></tr>
<tr><td></td><td>ID: esri_mapping_kmlNonGeographicFeatureContextMenu</td></tr>
<tr><td></td><td>Name: Open label class context menu<br/>ID: esri_mapping_labelClassMenu</td></tr>
<tr><td></td><td>Name: Paste<br/>ID: esri_mapping_labelClassPasteMenu</td></tr>
<tr><td></td><td>Name: Convert Labels<br/>ID: esri_mapping_labelConvertLabelsSubMenu</td></tr>
<tr><td></td><td>Name: Convert Labels<br/>ID: esri_mapping_labelConvertLayerLabelsSubMenu</td></tr>
<tr><td><span title="esri_mapping_labelingOptionsMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingProperties32.png"></span></td><td>Name: More<br/>ID: esri_mapping_labelingOptionsMenu</td></tr>
<tr><td><span title="esri_mapping_labelingOptionsSubMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingProperties16.png"></span></td><td>Name: Labeling<br/>ID: esri_mapping_labelingOptionsSubMenu</td></tr>
<tr><td></td><td>Name: Open LAS context menu<br/>ID: esri_mapping_lasDatasetLayerContextMenu</td></tr>
<tr><td><span title="esri_mapping_layercandidate_menu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylesFolder32.png"></span></td><td>Name: Locate Candidate<br/>ID: esri_mapping_layercandidate_menu</td></tr>
<tr><td><span title="esri_mapping_layercandidate_multiselection_menu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylesFolder32.png"></span></td><td>Name: Layer Multiselect Candidate<br/>ID: esri_mapping_layercandidate_multiselection_menu</td></tr>
<tr><td></td><td>Name: Open layer context menu<br/>ID: esri_mapping_layerContextMenu</td></tr>
<tr><td></td><td>Name: Depth Priority<br/>ID: esri_mapping_layerDepthPrioritySubMenu</td></tr>
<tr><td></td><td>Name: Open link chart context menu<br/>ID: esri_mapping_linkChartContextMenu</td></tr>
<tr><td></td><td>Name: Open link chart relationship context menu<br/>ID: esri_mapping_linkChartLinkSetContextMenu</td></tr>
<tr><td></td><td>Name: Open link chart entity context menu<br/>ID: esri_mapping_linkChartNodeSetContextMenu</td></tr>
<tr><td></td><td>ID: esri_mapping_locate_layerSearchOptionsMenu</td></tr>
<tr><td><span title="esri_mapping_locatecandidate_menu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylesFolder32.png"></span></td><td>Name: Locate Candidate<br/>ID: esri_mapping_locatecandidate_menu</td></tr>
<tr><td><span title="esri_mapping_locatecandidate_multiselection_menu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylesFolder32.png"></span></td><td>Name: Locate Multiselect Candidate<br/>ID: esri_mapping_locatecandidate_multiselection_menu</td></tr>
<tr><td></td><td>Name: View<br/>ID: esri_mapping_map2DContextMenu</td></tr>
<tr><td><span title="esri_mapping_map2DConvertMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/3D2DDisplay32.png"></span></td><td>Name: Convert<br/>ID: esri_mapping_map2DConvertMenu</td></tr>
<tr><td></td><td>Name: View<br/>ID: esri_mapping_map3DContextMenu</td></tr>
<tr><td><span title="esri_mapping_map3DConvertMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/3D2DDisplay32.png"></span></td><td>Name: Convert<br/>ID: esri_mapping_map3DConvertMenu</td></tr>
<tr><td></td><td>Name: View<br/>ID: esri_mapping_mapContainerContextMenu</td></tr>
<tr><td></td><td>Name: Open map context menu<br/>ID: esri_mapping_mapContextMenu</td></tr>
<tr><td><span title="esri_mapping_mapStereoConvertMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/3D2DDisplay32.png"></span></td><td>Name: Convert<br/>ID: esri_mapping_mapStereoConvertMenu</td></tr>
<tr><td></td><td>Name: Open raster mosaic boundary context menu<br/>ID: esri_mapping_mosaicBoundarySubLayerContextMenu</td></tr>
<tr><td></td><td>Name: Open raster mosaic footprint context menu<br/>ID: esri_mapping_mosaicFootprintSubLayerContextMenu</td></tr>
<tr><td></td><td>Name: Open raster mosaic image context menu<br/>ID: esri_mapping_mosaicImageSubLayerContextMenu</td></tr>
<tr><td></td><td>Name: Open raster mosaic context menu<br/>ID: esri_mapping_mosaicLayerContextMenu</td></tr>
<tr><td></td><td>Name: Open raster mosaic seamline context menu<br/>ID: esri_mapping_mosaicSeamlineSubLayerContextMenu</td></tr>
<tr><td></td><td>Name: Open network analysis layer context menu<br/>ID: esri_mapping_naLayerContextMenu</td></tr>
<tr><td></td><td>Name: Open network dataset layer context menu<br/>ID: esri_mapping_networkDatasetLayerContextMenu</td></tr>
<tr><td></td><td>Name: View<br/>ID: esri_mapping_networkDiagramContextMenu</td></tr>
<tr><td></td><td>Name: Open diagram layer context menu<br/>ID: esri_mapping_networkDiagramLayerContextMenu</td></tr>
<tr><td><span title="esri_mapping_newStyleMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylxFileNew32.png"></span></td><td>Name: New<br/>ID: esri_mapping_newStyleMenu</td></tr>
<tr><td></td><td>Name: Open NITF layer context menu<br/>ID: esri_mapping_nitfLayerContextMenu</td></tr>
<tr><td></td><td>Name: Open point cloud layer context menu<br/>ID: esri_mapping_pointCloudLayerContextMenu</td></tr>
<tr><td></td><td>Name: Selection<br/>ID: esri_mapping_popupToolContextMenu</td></tr>
<tr><td></td><td>Name: View<br/>ID: esri_mapping_PortalStylxContextMenu</td></tr>
<tr><td></td><td>Name: Open raster layer context menu<br/>ID: esri_mapping_rasterLayerContextMenu</td></tr>
<tr><td></td><td>Name: Selection<br/>ID: esri_mapping_rasterSelectionSubMenu</td></tr>
<tr><td></td><td>Name: Reorder Layers<br/>ID: esri_mapping_reorderLayersMenu</td></tr>
<tr><td></td><td>Name: Selection<br/>ID: esri_mapping_sceneLayer_selectionSubMenu</td></tr>
<tr><td></td><td>Name: Open layer context menu<br/>ID: esri_mapping_scenelayerContextMenu</td></tr>
<tr><td></td><td>Name: Selection<br/>ID: esri_mapping_selection2DContextMenu</td></tr>
<tr><td></td><td>Name: Selection<br/>ID: esri_mapping_selection3DContextMenu</td></tr>
<tr><td></td><td>Name: Selection<br/>ID: esri_mapping_selectionSubMenu</td></tr>
<tr><td></td><td>Name: Open service layer context menu<br/>ID: esri_mapping_serviceLayerContextMenu</td></tr>
<tr><td></td><td>Name: Selection<br/>ID: esri_mapping_standaloneTable_selectionSubMenu</td></tr>
<tr><td></td><td>Name: Open standalone table context menu<br/>ID: esri_mapping_standaloneTableContextMenu</td></tr>
<tr><td></td><td>Name: Open standalone video context menu<br/>ID: esri_mapping_standaloneVideoContextMenu</td></tr>
<tr><td></td><td>Name: Open standalone video context menu<br/>ID: esri_mapping_standaloneVideosCategoryContextMenu</td></tr>
<tr><td></td><td>Name: View<br/>ID: esri_mapping_stereoMapContextMenu</td></tr>
<tr><td></td><td>Name: View<br/>ID: esri_mapping_styleContainerContextMenu</td></tr>
<tr><td></td><td>Name: View<br/>ID: esri_mapping_StyleContentContextMenu</td></tr>
<tr><td></td><td>Name: View<br/>ID: esri_mapping_StyleContextMenu</td></tr>
<tr><td></td><td>Name: Item<br/>ID: esri_mapping_StyleItemContextMenu</td></tr>
<tr><td></td><td>Name: Item<br/>ID: esri_mapping_StyleItemProjectItemContextMenu</td></tr>
<tr><td></td><td>Name: Open subtype layer context menu<br/>ID: esri_mapping_subtypeGroupLayerContextMenu</td></tr>
<tr><td></td><td>Name: Open subtype value layer context menu<br/>ID: esri_mapping_subtypeValueLayerContextMenu</td></tr>
<tr><td><span title="esri_mapping_syncViewExtentMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SyncExtent32.png"></span></td><td>Name: Link Views<br/>ID: esri_mapping_syncViewExtentMenu</td></tr>
<tr><td><span title="esri_mapping_tablecandidate_menu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylesFolder32.png"></span></td><td>Name: Locate Candidate<br/>ID: esri_mapping_tablecandidate_menu</td></tr>
<tr><td><span title="esri_mapping_tablecandidate_multiselection_menu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylesFolder32.png"></span></td><td>Name: Layer Multiselect Candidate<br/>ID: esri_mapping_tablecandidate_multiselection_menu</td></tr>
<tr><td></td><td>Name: Open Terrain layer context menu<br/>ID: esri_mapping_terrainLayerContextMenu</td></tr>
<tr><td></td><td>Name: Open timeline context menu<br/>ID: esri_mapping_timelineContextMenu</td></tr>
<tr><td></td><td>Name: Open timeline layer context menu<br/>ID: esri_mapping_timelineLayerContextMenu</td></tr>
<tr><td></td><td>Name: Open TIN layer context menu<br/>ID: esri_mapping_tinLayerContextMenu</td></tr>
<tr><td></td><td>Name: Open Content Pane Context Menu<br/>ID: esri_mapping_tocContextMenu</td></tr>
<tr><td></td><td>Name: Open content pane filter menu<br/>ID: esri_mapping_tocFilterMenu</td></tr>
<tr><td></td><td>Name: Open trace network layer context menu<br/>ID: esri_mapping_traceNetworkLayerContextMenu</td></tr>
<tr><td></td><td>Name: Open layer context menu<br/>ID: esri_mapping_unregisteredLayerContextMenu</td></tr>
<tr><td></td><td>Name: Open standalone table context menu<br/>ID: esri_mapping_unregisteredStandaloneTableContextMenu</td></tr>
<tr><td></td><td>Name: Open utility network layer context menu<br/>ID: esri_mapping_utilityNetworkLayerContextMenu</td></tr>
<tr><td></td><td>Name: Open VectorTiles layer context menu<br/>ID: esri_mapping_vectorTilesLayerContextMenu</td></tr>
<tr><td></td><td>Name: Open section context menu<br/>ID: esri_mapping_voxelDynamicSectionContextMenu</td></tr>
<tr><td></td><td>Name: Open isosurfaces container context menu<br/>ID: esri_mapping_voxelIsosurfaceContainerContextMenu</td></tr>
<tr><td></td><td>Name: Open isosurface context menu<br/>ID: esri_mapping_voxelIsosurfaceContextMenu</td></tr>
<tr><td></td><td>Name: Open layer context menu<br/>ID: esri_mapping_voxelLayerContextMenu</td></tr>
<tr><td></td><td>Name: Open section container context menu<br/>ID: esri_mapping_voxelSectionsContainerContextMenu</td></tr>
<tr><td></td><td>Name: Open slice context menu<br/>ID: esri_mapping_voxelSliceContextMenu</td></tr>
<tr><td></td><td>Name: Open slices container context menu<br/>ID: esri_mapping_voxelSlicesContainerContextMenu</td></tr>
<tr><td></td><td>Name: Open section context menu<br/>ID: esri_mapping_voxelStaticSectionContextMenu</td></tr>
<tr><td></td><td>Name: Open section container context menu<br/>ID: esri_mapping_voxelStaticSectionsContainerContextMenu</td></tr>
<tr><td></td><td>Name: View<br/>ID: esri_mapping_webStylxContextMenu</td></tr>
</table>

<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_mapping_cutFillPolygonToolbar</td></tr>
<tr><td>ID: esri_mapping_profileCreatingToolbar</td></tr>
<tr><td>ID: esri_mapping_profileViewingToolbar</td></tr>
<tr><td>ID: esri_mapping_sliceBoxToolbar</td></tr>
<tr><td>ID: esri_mapping_sliceCylinderToolbar</td></tr>
<tr><td>ID: esri_mapping_slicePlaneToolbar</td></tr>
<tr><td>ID: esri_mapping_sliceSphereToolbar</td></tr>
<tr><td>ID: esri_mapping_voxelSliceToolbar</td></tr>
</table>

<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Mapping<br/>ID: esri_mapping</td></tr>
</table>

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="buttonpalette">buttonPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Path<br/>ID: esri_mapping_animationFeedbackPalette</td></tr>
<tr><td>Name: Convert<br/>ID: esri_mapping_convertMapPalette</td></tr>
<tr><td>Name: Link Views<br/>ID: esri_mapping_syncViewExtentPalette</td></tr>
</table>

<h3><a id="toolpalette">toolPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Convert<br/>ID: esri_mapping_labelConvertLabelsToolPalette</td></tr>
<tr><td>Name: New Map<br/>ID: esri_mapping_newMapPalette</td></tr>
<tr><td>Name: New Item<br/>ID: esri_mapping_newStyleItem</td></tr>
<tr><td>Name: Measure<br/>ID: esri_mapping_oldMeasureToolPalette</td></tr>
<tr><td>Name: Select<br/>ID: esri_mapping_rasterLayerSelectionMenu</td></tr>
<tr><td>Name: Operations<br/>ID: esri_mapping_rasterLayerSelectionOperationMenu</td></tr>
<tr><td>Name: Select<br/>ID: esri_mapping_selectToolPalette</td></tr>
</table>

<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Attribute Rules<br/>ID: esri_mapping_attributeRulesPane</td></tr>
<tr><td></td><td>Name: Contingent Values<br/>ID: esri_mapping_contingentValuesPane</td></tr>
<tr><td><span title="esri_mapping_domainsPane"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainsView16.png"></span></td><td>Name: Domains<br/>ID: esri_mapping_domainsPane</td></tr>
<tr><td><span title="esri_mapping_fieldsPane"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView16.png"></span></td><td>Name: Fields<br/>ID: esri_mapping_fieldsPane</td></tr>
<tr><td><span title="esri_mapping_mapPane"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Map16.png"></span></td><td>Name: Map<br/>ID: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_mapping_subtypesPane"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSubtypesView16.png"></span></td><td>Name: Subtypes<br/>ID: esri_mapping_subtypesPane</td></tr>
<tr><td><span title="esri_mapping_versionsPane"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/VersionManager16.png"></span></td><td>Name: Versions<br/>ID: esri_mapping_versionsPane</td></tr>
</table>

<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Annotation SubLayer Properties<br/>ID: esri_mapping_annotationSubLayerPropertySheet</td></tr>
<tr><td>Name: Binning Properties<br/>ID: esri_mapping_binningLayerPropertySheet</td></tr>
<tr><td>Name: Layer Properties<br/>ID: esri_mapping_buildingDisciplineSceneLayerPropertySheet</td></tr>
<tr><td>Name: Layer Properties<br/>ID: esri_mapping_buildingSceneLayerPropertySheet</td></tr>
<tr><td>Name: Layer Properties<br/>ID: esri_mapping_dynamicServiceLayerPropertySheet</td></tr>
<tr><td>Name: Elevation Source Properties<br/>ID: esri_mapping_elevationSourcePropertySheet</td></tr>
<tr><td>Name: Feature Layer Properties<br/>ID: esri_mapping_featureLayerPropertySheet</td></tr>
<tr><td>Name: Feature Layer Properties<br/>ID: esri_mapping_featureMosaicSubLayerPropertySheet</td></tr>
<tr><td>Name: Group Layer Properties<br/>ID: esri_mapping_groupLayerPropertySheet</td></tr>
<tr><td>Name: Scale Properties<br/>ID: esri_mapping_heightSettingsPropertySheet</td></tr>
<tr><td>Name: Image Service Layer Properties<br/>ID: esri_mapping_imageMosaicSubLayerPropertySheet</td></tr>
<tr><td>Name: Image Service Layer Properties<br/>ID: esri_mapping_imageServiceLayerPropertySheet</td></tr>
<tr><td>Name: Layer Properties<br/>ID: esri_mapping_integratedMeshSceneServicelayerPropertySheet</td></tr>
<tr><td>Name: Layer Properties<br/>ID: esri_mapping_kmlLayerPropertySheet</td></tr>
<tr><td>Name: Layer Properties<br/>ID: esri_mapping_layerPropertySheet</td></tr>
<tr><td>Name: Link Chart Relationship Properties<br/>ID: esri_mapping_linkChartLinkSetPropertySheet</td></tr>
<tr><td>Name: Link Chart Entity Properties<br/>ID: esri_mapping_linkChartNodeSetPropertySheet</td></tr>
<tr><td>Name: Link Chart Properties<br/>ID: esri_mapping_linkChartPropertySheet</td></tr>
<tr><td>Name: Locator Properties<br/>ID: esri_mapping_locatorCompositePropertySheet</td></tr>
<tr><td>Name: Locator Properties<br/>ID: esri_mapping_locatorEaglePropertySheet</td></tr>
<tr><td>Name: Locator Properties<br/>ID: esri_mapping_locatorPropertySheet</td></tr>
<tr><td>Name: Map Properties<br/>ID: esri_mapping_mapPropertySheet</td></tr>
<tr><td>Name: Mosaic Layer Properties<br/>ID: esri_mapping_mosaicLayerPropertySheet</td></tr>
<tr><td>Name: Multiple Annotation Sublayer Properties<br/>ID: esri_mapping_multiAnnotationSubLayerPropertySheet</td></tr>
<tr><td>Name: Elevation Source Properties<br/>ID: esri_mapping_multiElevationSourcePropertySheet</td></tr>
<tr><td>Name: Feature Layer Properties<br/>ID: esri_mapping_multiFeatureLayerPropertySheet</td></tr>
<tr><td>Name: Layer Properties<br/>ID: esri_mapping_multiLayerPropertySheet</td></tr>
<tr><td>Name: Link Chart Relationship Properties<br/>ID: esri_mapping_multiLinkChartLinkSetPropertySheet</td></tr>
<tr><td>Name: Link Chart Entity Properties<br/>ID: esri_mapping_multiLinkChartNodeSetPropertySheet</td></tr>
<tr><td>Name: Link Chart Properties<br/>ID: esri_mapping_multiLinkChartPropertySheet</td></tr>
<tr><td>Name: Multiple Map Properties<br/>ID: esri_mapping_multiMapPropertySheet</td></tr>
<tr><td>Name: Standalone Table Properties<br/>ID: esri_mapping_multiStandaloneTablePropertySheet</td></tr>
<tr><td>Name: Standalone Video Properties<br/>ID: esri_mapping_multiStandvideoVideoPropertySheet</td></tr>
<tr><td>Name: Timeline Layer Properties<br/>ID: esri_mapping_multiTimelineLayerPropertySheet</td></tr>
<tr><td>Name: Timeline Properties<br/>ID: esri_mapping_multiTimelinePropertySheet</td></tr>
<tr><td>Name: Network Analysis Layer Properties<br/>ID: esri_mapping_naLayerPropertySheet</td></tr>
<tr><td>Name: Network Dataset Layer Properties<br/>ID: esri_mapping_ndsLayerPropertySheet</td></tr>
<tr><td>Name: Network Diagram Layer Properties<br/>ID: esri_mapping_networkDiagramLayerPropertySheet</td></tr>
<tr><td>Name: Parcel Fabric Layer Properties<br/>ID: esri_mapping_parcelLayerPropertySheet</td></tr>
<tr><td>Name: Point Cloud Layer Properties<br/>ID: esri_mapping_pointCloudLayerPropertySheet</td></tr>
<tr><td>Name: Raster Layer Properties<br/>ID: esri_mapping_rasterLayerPropertySheet</td></tr>
<tr><td>Name: Scale Properties<br/>ID: esri_mapping_scaleSettingsPropertySheet</td></tr>
<tr><td>Name: Layer Properties<br/>ID: esri_mapping_sceneServicelayerPropertySheet</td></tr>
<tr><td>Name: Layer Properties<br/>ID: esri_mapping_simpleLayerPropertySheet</td></tr>
<tr><td>Name: Standalone Table Properties<br/>ID: esri_mapping_standaloneTablePropertySheet</td></tr>
<tr><td>Name: Standalone Video Properties<br/>ID: esri_mapping_standaloneVideoPropertySheet</td></tr>
<tr><td>Name: Layer Properties<br/>ID: esri_mapping_subtypeGroupLayerPropertySheet</td></tr>
<tr><td>Name: Layer Properties<br/>ID: esri_mapping_tiledServiceLayerPropertySheet</td></tr>
<tr><td>Name: Timeline Layer Properties<br/>ID: esri_mapping_timelineLayerPropertySheet</td></tr>
<tr><td>Name: Timeline Properties<br/>ID: esri_mapping_timelinePropertySheet</td></tr>
<tr><td>Name: Properties<br/>ID: esri_mapping_topologyLayerPropertySheet</td></tr>
<tr><td>Name: Trace Network Layer Properties<br/>ID: esri_mapping_traceNetworkLayerPropertySheet</td></tr>
<tr><td>Name: Utility Network Layer Properties<br/>ID: esri_mapping_utilityNetworkLayerPropertySheet</td></tr>
<tr><td>Name: Layer Properties<br/>ID: esri_mapping_vectorTileLayerPropertySheet</td></tr>
<tr><td>Name: Layer Properties<br/>ID: esri_mapping_voxelLayerPropertySheet</td></tr>
</table>

<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Open new attribute rule gallery.<br/>ID: esri_attributeRulesView_newCalculationRuleSplitButton</td></tr>
<tr><td>Name: Open add data dialog<br/>ID: esri_mapping_addDataSplitButton</td></tr>
<tr><td>Name: Open append transition palette<br/>ID: esri_mapping_animationAppendTransitionSplitButton</td></tr>
<tr><td>Name: Apply<br/>ID: esri_mapping_dataSourcesApplyPalette</td></tr>
<tr><td>Name: Enable Location<br/>ID: esri_mapping_deviceLocation_enableMyLocationSplitButton</td></tr>
<tr><td>Name: Open current explore tool<br/>ID: esri_mapping_exploreSplitButton</td></tr>
<tr><td>Name: Open current infographics<br/>ID: esri_mapping_infographicSplitButton</td></tr>
<tr><td>Name: Open exploratory analysis palette<br/>ID: esri_mapping_interactiveAnalysisSplitButton</td></tr>
<tr><td>Name: Open current layer symbology<br/>ID: esri_mapping_layerBinsSymbologySplitButton</td></tr>
<tr><td>Name: Open current layer symbology<br/>ID: esri_mapping_layerSymbologySplitButton</td></tr>
<tr><td>Name: Open current WMS sub layer symbology<br/>ID: esri_mapping_layerSymbologyWMSSubLayerSplitButton</td></tr>
<tr><td>Name: Search for addresses<br/>ID: esri_mapping_locateSplitButton</td></tr>
<tr><td>Name: Expand menu of Measure Tools<br/>ID: esri_mapping_measureSplitButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td>Name: Controls the display of point cloud points<br/>ID: esri_mapping_pointCloudLayerSymbologySplitButton</td></tr>
<tr><td>Name: Open profile tool<br/>ID: esri_mapping_profileViewSplitButton</td></tr>
<tr><td>Name: Choose a stretch type for the raster layer<br/>ID: esri_mapping_rasterLayerStretchTypeSplitButton</td></tr>
<tr><td>Name: Open current raster layer symbology<br/>ID: esri_mapping_rasterLayerSymbologySplitButton</td></tr>
<tr><td>Name: Expand Snapping to show Snap Modes<br/>ID: esri_mapping_snappingSplitButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td>Name: Open current layer symbology<br/>ID: esri_mapping_voxelLayerSymbologySplitButton</td></tr>
</table>

<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_fieldsview_sortButtons</td></tr>
<tr><td>ID: esri_layouts_thumbnail_SubGroup</td></tr>
<tr><td>ID: esri_mapping_designView_editBtns</td></tr>
<tr><td>ID: esri_mapping_deviceLocationSubGroup</td></tr>
<tr><td>ID: esri_mapping_enableAnimation_subGroup</td></tr>
<tr><td>ID: esri_mapping_firstLayerSubGroup</td></tr>
<tr><td>ID: esri_mapping_secondLayerSubGroup</td></tr>
</table>

<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Annotation Layer<br/>ID: esri_mapping_annotationLayerTabGroup</td></tr>
<tr><td>Name: Building<br/>ID: esri_mapping_bimLayerTabGroup</td></tr>
<tr><td>Name: Binning<br/>ID: esri_mapping_BinningTabGroup</td></tr>
<tr><td>Name: Building Scene Layer<br/>ID: esri_mapping_buildingSceneLayerTabGroup</td></tr>
<tr><td>Name: CAD Layer<br/>ID: esri_mapping_cadLayerTabGroup</td></tr>
<tr><td>Name: Manage<br/>ID: esri_mapping_DataSourcesTabGroup</td></tr>
<tr><td>Name: Data Source<br/>ID: esri_mapping_DataSourceTabGroup</td></tr>
<tr><td>Name: Dimension Layer<br/>ID: esri_mapping_dimensionLayerTabGroup</td></tr>
<tr><td>Name: Elevation Surface<br/>ID: esri_mapping_elevationSurfaceTabGroup</td></tr>
<tr><td>Name: Feature Layer<br/>ID: esri_mapping_featureLayerTabGroup</td></tr>
<tr><td>Name: Graphics Layer<br/>ID: esri_mapping_graphicsLayerTabGroup</td></tr>
<tr><td>Name: Image Service Layer<br/>ID: esri_mapping_imageServiceLayerTabGroup</td></tr>
<tr><td>Name: Integrated Mesh Layer<br/>ID: esri_mapping_integratedMeshLayerTabGroup</td></tr>
<tr><td>Name: KML Layer<br/>ID: esri_mapping_kmlLayerTabGroup</td></tr>
<tr><td>Name: Legend Class<br/>ID: esri_mapping_legendClassTabGroup</td></tr>
<tr><td>Name: Manage<br/>ID: esri_mapping_MappingTabGroup</td></tr>
<tr><td>Name: Map<br/>ID: esri_mapping_mapTabGroup</td></tr>
<tr><td>Name: Layer<br/>ID: esri_mapping_mixedLayerTabGroup</td></tr>
<tr><td>Name: Image Layer<br/>ID: esri_mapping_mosaicImageSubLayerTabGroup</td></tr>
<tr><td>Name: Mosaic Layer<br/>ID: esri_mapping_mosaicLayerTabGroup</td></tr>
<tr><td>Name: Point Cloud Layer<br/>ID: esri_mapping_pointCloudLayerTabGroup</td></tr>
<tr><td>Name: Raster Layer<br/>ID: esri_mapping_rasterLayerTabGroup</td></tr>
<tr><td>Name: Scene Layer<br/>ID: esri_mapping_sceneLayerTabGroup</td></tr>
<tr><td>Name: Stream Layer<br/>ID: esri_mapping_streamLayerTabGroup</td></tr>
<tr><td>Name: Manage<br/>ID: esri_mapping_StyleTabGroup</td></tr>
<tr><td>Name: Subtype Group Layer<br/>ID: esri_mapping_subtypeGroupLayerTabGroup</td></tr>
<tr><td>Name: Standalone Table<br/>ID: esri_mapping_tableLayerTabGroup</td></tr>
<tr><td>Name: Table<br/>ID: esri_mapping_TableViewTabGroup</td></tr>
<tr><td>Name: Vector Tile Layer<br/>ID: esri_mapping_vectorTileLayerTabGroup</td></tr>
<tr><td>Name: Voxel Layer<br/>ID: esri_mapping_voxelLayerTabGroup</td></tr>
<tr><td>Name: WMS Sublayer<br/>ID: esri_mapping_wmsSubLayerTabGroup</td></tr>
</table>

<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Animation<br/>ID: esri_mapping_animationTab<br/>Condition: esri_mapping_animationEnabledCondition</td></tr>
<tr><td>Name: Appearance<br/>ID: esri_mapping_annotationLayerAppearanceTab<br/>Condition: esri_mapping_onlyAnnotationLayersSelectedCondition</td></tr>
<tr><td>Name: Data<br/>ID: esri_mapping_annotationLayerDataTab<br/>Condition: esri_mapping_onlyAnnotationLayersSelectedCondition</td></tr>
<tr><td>Name: Manage<br/>ID: esri_mapping_BimContextualTab<br/>Condition: esri_mapping_onlyBimLayerSelectedCondition</td></tr>
<tr><td>Name: Bin<br/>ID: esri_mapping_binContextualTab<br/>Condition: esri_mapping_singleBinningLayerSelectedCondition</td></tr>
<tr><td>Name: Manage<br/>ID: esri_mapping_buildingSceneLayerDataTab<br/>Condition: esri_mapping_buildingSceneLayersSelectedCondition</td></tr>
<tr><td>Name: Data<br/>ID: esri_mapping_dataLayerDataTab<br/>Condition: esri_mapping_onlyTableLayersSelectedCondition</td></tr>
<tr><td>Name: Data Sources<br/>ID: esri_mapping_dataSourcesEditroTab<br/>Condition: esri_mapping_catalogViewEditingDataSourcesCondition</td></tr>
<tr><td>Name: Versioning<br/>ID: esri_mapping_datasourceVersionTab<br/>Condition: esri_mapping_itemSelectedIsVersionableCondition</td></tr>
<tr><td>Name: Appearance<br/>ID: esri_mapping_dimensionLayerAppearanceTab<br/>Condition: esri_mapping_onlyDimensionLayersSelectedCondition</td></tr>
<tr><td>Name: Data<br/>ID: esri_mapping_dimensionLayerDataTab<br/>Condition: esri_mapping_onlyDimensionLayersSelectedCondition</td></tr>
<tr><td>Name: Appearance<br/>ID: esri_mapping_elevationSurfacesAppearanceTab<br/>Condition: esri_mapping_ElevationSurfaceSelectedCondition</td></tr>
<tr><td>Name: Appearance<br/>ID: esri_mapping_featureLayerAppearanceTab<br/>Condition: esri_mapping_onlyFeatureLayersSelectedCondition</td></tr>
<tr><td>Name: Manage<br/>ID: esri_mapping_featureLayerCadTab<br/>Condition: esri_mapping_onlyCadLayerSelectedCondition</td></tr>
<tr><td>Name: Data<br/>ID: esri_mapping_featureLayerDataTab<br/>Condition: esri_mapping_onlyFeatureLayersSelectedCondition</td></tr>
<tr><td>Name: Georeference<br/>ID: esri_mapping_georeference_GeoreferenceTab<br/>Condition: esri_mapping_GeoreferenceCondition</td></tr>
<tr><td>Name: Appearance<br/>ID: esri_mapping_graphicsLayerAppearanceTab<br/>Condition: esri_mapping_onlyGraphicsLayersSelectedCondition</td></tr>
<tr><td>Name: Graphics<br/>ID: esri_mapping_graphicsLayerGraphicsTab<br/>Condition: esri_mapping_graphicsLayersExistCondition</td></tr>
<tr><td>Name: Attribute Rules<br/>ID: esri_mapping_homeAttributeRulesViewTab<br/>Condition: esri_mapping_attributeRulesPane</td></tr>
<tr><td>Name: Contingent Values<br/>ID: esri_mapping_homeContingentValuesViewTab<br/>Condition: esri_mapping_contingentValuesPane</td></tr>
<tr><td>Name: Fields<br/>ID: esri_mapping_homeDesignViewTab<br/>Condition: esri_mapping_fieldsPane</td></tr>
<tr><td>Name: Domains<br/>ID: esri_mapping_homeDomainsViewTab<br/>Condition: esri_mapping_domainsPane</td></tr>
<tr><td>Name: Subtypes<br/>ID: esri_mapping_homeSubtypesViewTab<br/>Condition: esri_mapping_subtypesPane</td></tr>
<tr><td>Name: Map<br/>ID: esri_mapping_homeTab<br/>Condition: esri_mapping_pane_core</td></tr>
<tr><td>Name: Versions<br/>ID: esri_mapping_homeVersionManagerViewTab<br/>Condition: esri_mapping_versionsPane</td></tr>
<tr><td>Name: Appearance<br/>ID: esri_mapping_imageServiceLayerAppearanceTab<br/>Condition: esri_mapping_onlyImageServiceLayersSelectedCondition</td></tr>
<tr><td>Name: Data<br/>ID: esri_mapping_imageServiceLayerDataTab<br/>Condition: esri_mapping_onlyImageServiceLayersSelectedCondition</td></tr>
<tr><td>Name: Multidimensional<br/>ID: esri_mapping_imageServiceLayerMdimTab<br/>Condition: esri_mapping_singleMdimISLayerSelectedCondition</td></tr>
<tr><td>Name: Appearance<br/>ID: esri_mapping_integratedMeshLayerAppearanceTab<br/>Condition: esri_mapping_onlyIntegratedMeshLayersSelectedCondition</td></tr>
<tr><td>Name: Data<br/>ID: esri_mapping_integratedMeshLayerDataTab<br/>Condition: esri_mapping_onlyIntegratedMeshLayersSelectedCondition</td></tr>
<tr><td>Name: Appearance<br/>ID: esri_mapping_kmlLayerAppearanceTab<br/>Condition: esri_mapping_kmlLayersSelectedCondition</td></tr>
<tr><td>Name: Labeling<br/>ID: esri_mapping_kmlLayerLabelingTab<br/>Condition: esri_mapping_kmlLayersSelectedCondition</td></tr>
<tr><td>Name: Labeling<br/>ID: esri_mapping_labelingTab<br/>Condition: esri_mapping_onlyFeatureLayersSelectedCondition</td></tr>
<tr><td>Name: Device Location<br/>ID: esri_mapping_locationTab<br/>Condition: esri_mapping_locationTabGroupCondition</td></tr>
<tr><td>Name: Mapping<br/>ID: esri_mapping_MapContainer<br/>Condition: esri_MappingContainer</td></tr>
<tr><td>Name: Appearance<br/>ID: esri_mapping_mixedLayerAppearanceTab<br/>Condition: esri_mapping_mixedLayersSelectedCondition</td></tr>
<tr><td>Name: Appearance<br/>ID: esri_mapping_mosaicImageSubLayerAppearanceTab<br/>Condition: esri_mapping_onlyMosaicImageSubLayersSelectedCondition</td></tr>
<tr><td>Name: Data<br/>ID: esri_mapping_mosaicImageSubLayerDataTab<br/>Condition: esri_mapping_onlyMosaicImageSubLayersSelectedCondition</td></tr>
<tr><td>Name: Multidimensional<br/>ID: esri_mapping_mosaicImageSubLayerMdimTab<br/>Condition: esri_mapping_singleMdimMosaicImgSubLayerSelectedCondition</td></tr>
<tr><td>Name: Appearance<br/>ID: esri_mapping_mosaicLayerAppearanceTab<br/>Condition: esri_mapping_onlyMosaicLayersSelectedCondition</td></tr>
<tr><td>Name: Data<br/>ID: esri_mapping_mosaicLayerDataTab<br/>Condition: esri_mapping_onlyMosaicLayersSelectedCondition</td></tr>
<tr><td>Name: Multidimensional<br/>ID: esri_mapping_mosaicLayerMdimTab<br/>Condition: esri_mapping_singleMdimMosaicLayerSelectedCondition</td></tr>
<tr><td>Name: Appearance<br/>ID: esri_mapping_pointCloudLayerAppearanceTab<br/>Condition: esri_mapping_onlyPointCloudLayersSelectedCondition</td></tr>
<tr><td>Name: Range<br/>ID: esri_mapping_rangeTab<br/>Condition: esri_mapping_rangeEnabledCondition</td></tr>
<tr><td>Name: Appearance<br/>ID: esri_mapping_rasterLayerAppearanceTab<br/>Condition: esri_mapping_onlyRasterLayersSelectedCondition</td></tr>
<tr><td>Name: Data<br/>ID: esri_mapping_rasterLayerDataTab<br/>Condition: esri_mapping_onlyRasterLayersSelectedCondition</td></tr>
<tr><td>Name: Multidimensional<br/>ID: esri_mapping_rasterLayerMdimTab<br/>Condition: esri_mapping_singleMdimRasterLayerSelectedCondition</td></tr>
<tr><td>Name: Appearance<br/>ID: esri_mapping_sceneLayerAppearanceTab<br/>Condition: esri_mapping_only3DObjectLayersOr3DPointLayersSelectedCondition</td></tr>
<tr><td>Name: Data<br/>ID: esri_mapping_sceneLayerDataTab<br/>Condition: esri_mapping_only3DObjectLayersOr3DPointLayersSelectedCondition</td></tr>
<tr><td>Name: Appearance<br/>ID: esri_mapping_streamLayerAppearanceTab<br/>Condition: esri_mapping_onlyStreamLayersSelectedCondition</td></tr>
<tr><td>Name: Data<br/>ID: esri_mapping_streamLayerDataTab<br/>Condition: esri_mapping_onlyStreamLayersSelectedCondition</td></tr>
<tr><td>Name: Labeling<br/>ID: esri_mapping_streamLayerLabelingTab<br/>Condition: esri_mapping_onlyStreamLayersSelectedCondition</td></tr>
<tr><td>Name: Styles<br/>ID: esri_mapping_StylesTab<br/>Condition: esri_StylesContainer</td></tr>
<tr><td>Name: Appearance<br/>ID: esri_mapping_subtypeGroupLayerAppearanceTab<br/>Condition: esri_mapping_onlySubtypeGroupLayersSelectedCondition</td></tr>
<tr><td>Name: Data<br/>ID: esri_mapping_subtypeGroupLayerDataTab<br/>Condition: esri_mapping_onlySubtypeGroupLayersSelectedCondition</td></tr>
<tr><td>Name: View<br/>ID: esri_mapping_tableTab<br/>Condition: esri_editing_tableOpenCondition</td></tr>
<tr><td>Name: Time<br/>ID: esri_mapping_timeTab<br/>Condition: esri_mapping_timeEnabledCondition</td></tr>
<tr><td>Name: Appearance<br/>ID: esri_mapping_vectorTileLayerAppearanceTab<br/>Condition: esri_mapping_vectorTileLayersSelectedCondition</td></tr>
<tr><td>Name: Appearance<br/>ID: esri_mapping_voxelLayerAppearanceTab<br/>Condition: esri_mapping_voxelLayersSelectedCondition</td></tr>
<tr><td>Name: Data<br/>ID: esri_mapping_voxelLayerDataTab<br/>Condition: esri_mapping_voxelLayersSelectedCondition</td></tr>
<tr><td>Name: Appearance<br/>ID: esri_mapping_wmsSubLayerAppearanceTab<br/>Condition: esri_mapping_WMSSubLayerSelectedCondition</td></tr>
</table>

<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: elevationSurfaceDrawingToolbar</td></tr>
<tr><td>ID: elevationSurfaceRibbonToolbar</td></tr>
<tr><td>ID: esri_mapping_kmlLabelTextSymbolFontToolbar</td></tr>
<tr><td>ID: esri_mapping_labelClassExpressionToolbar</td></tr>
<tr><td>ID: esri_mapping_labelClassNameToolbar</td></tr>
<tr><td>ID: esri_mapping_labelLockPauseToolbar</td></tr>
<tr><td>ID: esri_mapping_labelTextSymbolFontToolbar</td></tr>
<tr><td>ID: esri_mapping_layerExtrusionToolbar</td></tr>
<tr><td>ID: esri_mapping_layerFlickerToolbar</td></tr>
<tr><td>ID: esri_mapping_layerTransparencyToolbar</td></tr>
<tr><td>ID: esri_mapping_rangeAliasLayerSourceToolbar</td></tr>
<tr><td>ID: esri_mapping_rangeNameToolbar</td></tr>
<tr><td>ID: esri_mapping_voxelLayerVariableToolbar</td></tr>
</table>



Click this link to view [ADMapping.daml](../blob/master/DAML/ADMapping.daml.xml).
