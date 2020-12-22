```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          12/11/2020
ArcGIS Pro:    2.7
Visual Studio: 2017, 2019
```


Click this link to view [DataReviewer.daml](../blob/master/DAML/DataReviewer.daml.xml).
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

<tr><td><span title="esri_dataReviewer_ActivateUpdateResultsPane"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerUpdateResults16.png"></span></td><td>Name: Update Results<br/>ID: esri_dataReviewer_ActivateUpdateResultsPane</td></tr>
<tr><td><span title="esri_dataReviewer_addBatchJobsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerBatchChecksAdd32.png"></span></td><td>Name: Add Reviewer Batch Jobs<br/>ID: esri_dataReviewer_addBatchJobsButton</td></tr>
<tr><td><span title="esri_dataReviewer_addReviewerConnectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerResourcesAdd32.png"></span></td><td>Name: Add Reviewer Results<br/>ID: esri_dataReviewer_addReviewerConnectionButton<br/>Condition: esri_datareviewer_reviewerWorkspaceCondition</td></tr>
<tr><td><span title="esri_dataReviewer_batchJob_currentMapExtent"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerExecuteBatchChecksActivMap16.png"></span></td><td>Name: Active Map Extent<br/>ID: esri_dataReviewer_batchJob_currentMapExtent<br/>Condition: esri_dataReviewer_executeBatchJobCondition</td></tr>
<tr><td><span title="esri_dataReviewer_batchJob_fullDatabase"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerExecuteBatchChecksFullDatabase32.png"></span></td><td>Name: Full Database<br/>ID: esri_dataReviewer_batchJob_fullDatabase<br/>Condition: esri_dataReviewer_executeBatchJobCondition</td></tr>
<tr><td><span title="esri_dataReviewer_BatchJob_Remove"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Remove<br/>ID: esri_dataReviewer_BatchJob_Remove</td></tr>
<tr><td><span title="esri_dataReviewer_batchJobAddToProjectButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td><td>Name: Add To Project<br/>ID: esri_dataReviewer_batchJobAddToProjectButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_dataReviewer_CloseManageQuality"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Close32.png"></span></td><td>Name: Close Manage Quality<br/>ID: esri_dataReviewer_CloseManageQuality</td></tr>
<tr><td><span title="esri_dataReviewer_DeleteReviewerRules"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete<br/>ID: esri_dataReviewer_DeleteReviewerRules<br/>Condition: esri_dataReviewer_deleteRuleCondition</td></tr>
<tr><td><span title="esri_dataReviewer_evalFeaturesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EvaluateFeatures32.png"></span></td><td>Name: Browse Features<br/>ID: esri_dataReviewer_evalFeaturesButton</td></tr>
<tr><td><span title="esri_dataReviewer_EvalFeaturesFlash"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericFlash16.png"></span></td><td>Name: Flash<br/>ID: esri_dataReviewer_EvalFeaturesFlash</td></tr>
<tr><td><span title="esri_dataReviewer_EvalFeaturesPanTo"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PanToSelectedItems16.png"></span></td><td>Name: Pan To<br/>ID: esri_dataReviewer_EvalFeaturesPanTo</td></tr>
<tr><td><span title="esri_dataReviewer_EvalFeaturesZoomTo"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomToSelectedItems16.png"></span></td><td>Name: Zoom To<br/>ID: esri_dataReviewer_EvalFeaturesZoomTo</td></tr>
<tr><td><span title="esri_dataReviewer_ImportRules"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerImportRules32.png"></span></td><td>Name: Import...<br/>ID: esri_dataReviewer_ImportRules</td></tr>
<tr><td><span title="esri_dataReviewer_ManageQuality"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerLifecycleVerified32.png"></span></td><td>Name: Manage Quality<br/>ID: esri_dataReviewer_ManageQuality<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_dataReviewer_OpenMetadataSelectedItems"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MetadataDocument32.png"></span></td><td>Name: Open<br/>ID: esri_dataReviewer_OpenMetadataSelectedItems</td></tr>
<tr><td><span title="esri_dataReviewer_OpenRulesViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerReviewerRule32.png"></span></td><td>Name: Reviewer Rules<br/>ID: esri_dataReviewer_OpenRulesViewButton<br/>Condition: esri_dataReviewer_RelevantLayersCondition</td></tr>
<tr><td><span title="esri_dataReviewer_PanToSelectedItems"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PanToSelectedItems16.png"></span></td><td>Name: Pan To Results<br/>ID: esri_dataReviewer_PanToSelectedItems</td></tr>
<tr><td><span title="esri_dataReviewer_ReviewResults_AddSession"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td><td>Name: Add Session<br/>ID: esri_dataReviewer_ReviewResults_AddSession</td></tr>
<tr><td><span title="esri_dataReviewer_ReviewResults_NewSession"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerSessionNew32.png"></span></td><td>Name: New Session<br/>ID: esri_dataReviewer_ReviewResults_NewSession</td></tr>
<tr><td><span title="esri_dataReviewer_ReviewResults_RemoveConnection"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Remove Results Connection<br/>ID: esri_dataReviewer_ReviewResults_RemoveConnection</td></tr>
<tr><td><span title="esri_dataReviewer_ReviewResults_UpdateConnection"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerConnection16.png"></span></td><td>Name: Update Results Connection...<br/>ID: esri_dataReviewer_ReviewResults_UpdateConnection</td></tr>
<tr><td><span title="esri_dataReviewer_Session_DeleteSession"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete...<br/>ID: esri_dataReviewer_Session_DeleteSession</td></tr>
<tr><td><span title="esri_dataReviewer_Session_MakeDefault"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericHome_B_16.png"></span></td><td>Name: Make Default<br/>ID: esri_dataReviewer_Session_MakeDefault</td></tr>
<tr><td><span title="esri_dataReviewer_Session_OpenResults"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerResultsShow16.png"></span></td><td>Name: Open<br/>ID: esri_dataReviewer_Session_OpenResults</td></tr>
<tr><td><span title="esri_dataReviewer_Session_RemoveSession"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Remove<br/>ID: esri_dataReviewer_Session_RemoveSession<br/>Condition: esri_dataReviewer_RemoveSessionCondition</td></tr>
<tr><td><span title="esri_dataReviewer_ZoomToSelectedItems"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomToSelectedItems16.png"></span></td><td>Name: Zoom To Results<br/>ID: esri_dataReviewer_ZoomToSelectedItems</td></tr>
</table>

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No comboBox declared.</p>
<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No checkBox declared.</p>
<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Flag Missing Features<br/>ID: esri_dataReviewer_FlagMissingFeatures<br/>Condition: esri_dataReviewer_FlagMissingFeaturesCondition</td></tr>
<tr><td></td><td>Name: Run Reviewer Rules<br/>ID: esri_dataReviewer_RunRules<br/>Condition: esri_dataReviewer_MapOrTableViewCondition</td></tr>
<tr><td></td><td>Name: Symbolize<br/>ID: esri_dataReviewer_Symbolize<br/>Condition: esri_dataReviewer_SymbolizationCondition</td></tr>
<tr><td><span title="esri_dataReviewer_ValidationResultsHistory"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Geodatabase32.png"></span></td><td>Name: History<br/>ID: esri_dataReviewer_ValidationResultsHistory</td></tr>
</table>

<h3><a id="dynamicmenu">dynamicMenu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No dynamicMenu declared.</p>
<h3><a id="editbox">editBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No editBox declared.</p>
<h3><a id="labelcontrol">labelControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No labelControl declared.</p>
<h3><a id="spinner">spinner</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No spinner declared.</p>
<h3><a id="tool">tool</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_dataReviewer_evalfeaturesmapcoord</td></tr>
</table>

<h2><a id="categories">categories</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No categories declared.</p>
<h2><a id="conditions">conditions</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: no rules selected<br/>ID: esri_dataReviewer_deleteRuleCondition</td></tr>
<tr><td>Name: cannot execute batch job<br/>ID: esri_dataReviewer_executeBatchJobCondition</td></tr>
<tr><td>ID: esri_dataReviewer_FeatureLayersOrTableSelectedCondition</td></tr>
<tr><td>Name: ...<br/>ID: esri_dataReviewer_FlagMissingFeaturesCondition</td></tr>
<tr><td>ID: esri_dataReviewer_HasSelectedItemsCondition</td></tr>
<tr><td>Name: ...<br/>ID: esri_dataReviewer_ManageQualityCondition</td></tr>
<tr><td>Name: ...<br/>ID: esri_dataReviewer_MapOrTableViewCondition</td></tr>
<tr><td>Name: ...<br/>ID: esri_dataReviewer_RelevantLayersCondition</td></tr>
<tr><td>Name: ...<br/>ID: esri_dataReviewer_RemoveSessionCondition</td></tr>
<tr><td>Name: no review result<br/>ID: esri_datareviewer_reviewerWorkspaceCondition</td></tr>
<tr><td>ID: esri_dataReviewer_SelectedOnlyFeatureItemsCondition</td></tr>
<tr><td>Name: ...<br/>ID: esri_dataReviewer_SymbolizationCondition</td></tr>
</table>

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Browse Features<br/>ID: esri_dataReviewer_evaluateFeaturesPane</td></tr>
<tr><td>Name: Update Results<br/>ID: esri_dataReviewer_ResultsPaneAttributeEditor</td></tr>
<tr><td>Name: Reviewer Results<br/>ID: esri_dataReviewer_reviewerResultsDockPane</td></tr>
</table>

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_dataReviewer_newRulesGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerBatchChecksAdd32.png"></span></td><td>Name: New Rule<br/>ID: esri_dataReviewer_newRulesGallery</td></tr>
</table>

<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Automated Review<br/>ID: esri_dataReviewer_AutomatedReviewGroup</td></tr>
<tr><td>Name: Close<br/>ID: esri_dataReviewer_CloseGroup</td></tr>
<tr><td>Name: Data Reviewer<br/>ID: esri_dataReviewer_DataReviewerGroup</td></tr>
<tr><td>Name: New Rule<br/>ID: esri_dataReviewer_NewRulesGroup</td></tr>
<tr><td>Name: Results<br/>ID: esri_dataReviewer_Results</td></tr>
<tr><td>Name: Clipboard<br/>ID: esri_dataReviewer_RulesClipboardGroup</td></tr>
<tr><td>Name: Selection<br/>ID: esri_dataReviewer_Selection</td></tr>
<tr><td>Name: Semi-Automated Review<br/>ID: esri_dataReviewer_VisualReviewGroup</td></tr>
</table>

<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No insertSheet declared.</p>
<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Batch Job Menu<br/>ID: esri_dataReviewer_batchJobFolderConnectionMenu</td></tr>
<tr><td>Name: Batch Jobs Menu<br/>ID: esri_dataReviewer_BatchJobsContextMenu</td></tr>
<tr><td>Name: Common Context Menu for All Results Type<br/>ID: esri_dataReviewer_CommonContextMenu</td></tr>
<tr><td>Name: Reviewer Batch Jobs<br/>ID: esri_dataReviewer_DataReviewerBatchJobContainerMenu</td></tr>
<tr><td>Name: Reviewer Results<br/>ID: esri_dataReviewer_DataReviewerResourcesContainerMenu</td></tr>
<tr><td>Name: Evaluate Features Context Menu<br/>ID: esri_dataReviewer_EvaluateFeaturesContextMenu</td></tr>
<tr><td>Name: Execute<br/>ID: esri_dataReviewer_ExecuteBatchJobMenu</td></tr>
<tr><td>Name: Selected Metadata Results Context Menu<br/>ID: esri_dataReviewer_MetadataResultsContextMenu</td></tr>
<tr><td>Name: Reviewer Results Pane Menu<br/>ID: esri_dataReviewer_ResultsPaneBurgerButtonContextMenu</td></tr>
<tr><td>Name: Reviewer Results<br/>ID: esri_dataReviewer_ReviewResultsContextMenu</td></tr>
<tr><td>Name: Selected Results Context Menu<br/>ID: esri_dataReviewer_SelectedResultsContextMenu</td></tr>
<tr><td>Name: Selected Rules Context Menu<br/>ID: esri_dataReviewer_SelectedRulesContextMenu</td></tr>
<tr><td>Name: Reviewer Session<br/>ID: esri_dataReviewer_SessionContextMenu</td></tr>
</table>

<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No miniToolbars declared.</p>
<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: ArcGIS Data Reviewer<br/>ID: esri_dataReviewer_dataReviewerModule</td></tr>
</table>

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No palettes declared.</p>
<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_dataReviewer_reviewerRulesPane"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerReviewerRule16.png"></span></td><td>Name: Reviewer Rules: <br/>ID: esri_dataReviewer_reviewerRulesPane</td></tr>
</table>

<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No propertySheets declared.</p>
<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No splitButtons declared.</p>
<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No subgroups declared.</p>
<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No tabGroups declared.</p>
<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Manage Quality<br/>ID: esri_dataReviewer_ManageQualityTab<br/>Condition: esri_dataReviewer_ManageQualityCondition</td></tr>
<tr><td>Name: Reviewer Rules<br/>ID: esri_dataReviewer_validationTab<br/>Condition: esri_dataReviewer_reviewerRulesPane</td></tr>
</table>

<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No toolbars declared.</p>


Click this link to view [DataReviewer.daml](../blob/master/DAML/DataReviewer.daml.xml).
