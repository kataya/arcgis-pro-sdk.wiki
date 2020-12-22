```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          12/11/2020
ArcGIS Pro:    2.7
Visual Studio: 2017, 2019
```


Click this link to view [ADWorkflow.daml](../blob/master/DAML/ADWorkflow.daml.xml).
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

<tr><td></td><td>Name: Workflow Manager (Classic)<br/>ID: esri_workflow_addTaskFileContextMenuButton<br/>Condition: esri_workflow_canAddTaskFileCondition</td></tr>
<tr><td><span title="esri_workflow_assignToCurrentUser"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/UserArrow32.png"></span></td><td>Name: Current User<br/>ID: esri_workflow_assignToCurrentUser<br/>Condition: esri_workflow_assignJobToSelfCondition</td></tr>
<tr><td><span title="esri_workflow_bringJobOnlineButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobBringOnline32.png"></span></td><td>Name: Bring Online<br/>ID: esri_workflow_bringJobOnlineButton</td></tr>
<tr><td><span title="esri_workflow_bringJobsOnlineButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobBringOnline32.png"></span></td><td>Name: Bring Online<br/>ID: esri_workflow_bringJobsOnlineButton<br/>Condition: esri_workflow_onlineCondition</td></tr>
<tr><td><span title="esri_workflow_canvas_fitToWindowButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderFullExtent32.png"></span></td><td>Name: Fit To Window<br/>ID: esri_workflow_canvas_fitToWindowButton<br/>Condition: esri_workflow_inWorkflowTabCondition</td></tr>
<tr><td><span title="esri_workflow_canvas_panButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PanTool_B_16.png"></span></td><td>Name: Pan<br/>ID: esri_workflow_canvas_panButton<br/>Condition: esri_workflow_inWorkflowTabCondition</td></tr>
<tr><td><span title="esri_workflow_canvas_zoomInButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomIn_B_16.png"></span></td><td>Name: Zoom in<br/>ID: esri_workflow_canvas_zoomInButton<br/>Condition: esri_workflow_inWorkflowTabCondition</td></tr>
<tr><td><span title="esri_workflow_canvas_zoomOutButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomOut_B_16.png"></span></td><td>Name: Zoom out<br/>ID: esri_workflow_canvas_zoomOutButton<br/>Condition: esri_workflow_inWorkflowTabCondition</td></tr>
<tr><td><span title="esri_workflow_canvas_zoomToCurStepButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Zoom-to-current-step-32.png"></span></td><td>Name: Zoom to Current Step<br/>ID: esri_workflow_canvas_zoomToCurStepButton<br/>Condition: esri_workflow_inWorkflowTabCondition</td></tr>
<tr><td><span title="esri_workflow_clearAOI"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionClearSelected32.png"></span></td><td>Name: Clear LOI<br/>ID: esri_workflow_clearAOI</td></tr>
<tr><td></td><td>Name: Clone Job<br/>ID: esri_workflow_cloneJobButton<br/>Condition: esri_workflow_workflowCreateJobUserPrivilegeCondition</td></tr>
<tr><td><span title="esri_workflow_closeJobButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobClose32.png"></span></td><td>Name: Close<br/>ID: esri_workflow_closeJobButton<br/>Condition: esri_workflow_CloseJobEnabledCondition</td></tr>
<tr><td><span title="esri_workflow_createAttachment"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PaperClipNew32.png"></span></td><td>Name: New Attachment...<br/>ID: esri_workflow_createAttachment</td></tr>
<tr><td><span title="esri_workflow_createJobContextMenuFavorite"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FavoriteStarAdd32.png"></span></td><td>Name: Add to Favorites<br/>ID: esri_workflow_createJobContextMenuFavorite</td></tr>
<tr><td><span title="esri_workflow_createJobContextMenuUnfavorite"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FavoriteStarRemove32.png"></span></td><td>Name: Remove from Favorites<br/>ID: esri_workflow_createJobContextMenuUnfavorite</td></tr>
<tr><td></td><td>Name: Advanced...<br/>ID: esri_workflow_createJobsGP</td></tr>
<tr><td><span title="esri_workflow_defineAOIClose"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCancel32.png"></span></td><td>Name: Close<br/>ID: esri_workflow_defineAOIClose</td></tr>
<tr><td><span title="esri_workflow_defineAOISaveAndClose"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericApply32.png"></span></td><td>Name: Save and Close<br/>ID: esri_workflow_defineAOISaveAndClose</td></tr>
<tr><td><span title="esri_workflow_deleteJobsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DeleteJob32.png"></span></td><td>Name: Delete Jobs<br/>ID: esri_workflow_deleteJobsButton<br/>Condition: esri_workflow_DeleteJobsEnabledCondition</td></tr>
<tr><td><span title="esri_workflow_deleteMapsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DeleteJobMap32.png"></span></td><td>Name: Delete Map<br/>ID: esri_workflow_deleteMapsButton<br/>Condition: esri_workflow_workflowDeleteMXDUserPrivilegeCondition</td></tr>
<tr><td><span title="esri_workflow_deleteVersionsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DeleteJobVersion32.png"></span></td><td>Name: Delete Version<br/>ID: esri_workflow_deleteVersionsButton<br/>Condition: esri_workflow_DeleteVersionEnabledCondition</td></tr>
<tr><td><span title="esri_workflow_executionExecute"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRun32.png"></span></td><td>Name: Execute Step<br/>ID: esri_workflow_executionExecute</td></tr>
<tr><td><span title="esri_workflow_executionMarkAsComplete"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark32.png"></span></td><td>Name: Mark Step Complete<br/>ID: esri_workflow_executionMarkAsComplete</td></tr>
<tr><td><span title="esri_workflow_exportCSVButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobExport32.png"></span></td><td>Name: Export to CSV<br/>ID: esri_workflow_exportCSVButton<br/>Condition: esri_workflow_ExportCSVEnabledCondition</td></tr>
<tr><td><span title="esri_workflow_exportJobButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobExport32.png"></span></td><td>Name: Export Job<br/>ID: esri_workflow_exportJobButton<br/>Condition: esri_workflow_unimplementedCondition</td></tr>
<tr><td><span title="esri_workflow_exportMap"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ExportWorkflowMap32.png"></span></td><td>Name: Map<br/>ID: esri_workflow_exportMap<br/>Condition: esri_workflow_ExportMapCondition</td></tr>
<tr><td><span title="esri_workflow_exportQueryResultsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobExport32.png"></span></td><td>Name: Export Query<br/>ID: esri_workflow_exportQueryResultsButton<br/>Condition: esri_workflow_unimplementedCondition</td></tr>
<tr><td><span title="esri_workflow_exportReportButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobExport32.png"></span></td><td>Name: Export Report<br/>ID: esri_workflow_exportReportButton<br/>Condition: esri_workflow_unimplementedCondition</td></tr>
<tr><td><span title="esri_workflow_jobDependentOnRelationshipButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobRelated32.png"></span></td><td>Name: Dependent On<br/>ID: esri_workflow_jobDependentOnRelationshipButton<br/>Condition: esri_workflow_unimplementedCondition</td></tr>
<tr><td><span title="esri_workflow_jobDependentToRelationshipButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobRelated32.png"></span></td><td>Name: Dependent To<br/>ID: esri_workflow_jobDependentToRelationshipButton<br/>Condition: esri_workflow_unimplementedCondition</td></tr>
<tr><td><span title="esri_workflow_jobParentChildRelationshipButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobRelated32.png"></span></td><td>Name: Parent Child Relationship<br/>ID: esri_workflow_jobParentChildRelationshipButton<br/>Condition: esri_workflow_unimplementedCondition</td></tr>
<tr><td><span title="esri_workflow_jobRefresh"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRefresh32.png"></span></td><td>Name: Refresh<br/>ID: esri_workflow_jobRefresh</td></tr>
<tr><td><span title="esri_workflow_manageAttachments"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PaperClip32.png"></span></td><td>Name: Manage Attachments<br/>ID: esri_workflow_manageAttachments</td></tr>
<tr><td><span title="esri_workflow_openJobPropertiesDockPaneButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Job32.png"></span></td><td>Name: Job Properties<br/>ID: esri_workflow_openJobPropertiesDockPaneButton<br/>Condition: esri_workflow_workflowPane</td></tr>
<tr><td><span title="esri_workflow_openWorkerDockPaneButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/WorkflowPane32.png"></span></td><td>Name: Workflow Pane (Classic)<br/>ID: esri_workflow_openWorkerDockPaneButton<br/>Condition: esri_workflow_workflowConnectionExistsState</td></tr>
<tr><td></td><td>Name: Reopen<br/>ID: esri_workflow_reopenJobButton<br/>Condition: esri_workflow_ReopenJobEnabledCondition</td></tr>
<tr><td><span title="esri_workflow_subscribeToNotificationsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EmailUser32.png"></span></td><td>Name: Subscribe<br/>ID: esri_workflow_subscribeToNotificationsButton<br/>Condition: esri_workflow_unimplementedCondition</td></tr>
<tr><td><span title="esri_workflow_takeJobOfflineButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobTakeOffline32.png"></span></td><td>Name: Take Offline<br/>ID: esri_workflow_takeJobOfflineButton</td></tr>
<tr><td><span title="esri_workflow_takeJobsOfflineButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobTakeOffline32.png"></span></td><td>Name: Take Offline<br/>ID: esri_workflow_takeJobsOfflineButton<br/>Condition: esri_workflow_onlineCondition</td></tr>
<tr><td></td><td>Name: New Workflow (Classic) Connection<br/>ID: esri_workflow_workflowConnectionButton<br/>Condition: esri_workflow_canAddWorkflowConnectionCondition</td></tr>
<tr><td><span title="esri_workflow_workflowConnectionContextMenuAddUserToGroupButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/User16.png"></span></td><td>Name: Update Users and Groups<br/>ID: esri_workflow_workflowConnectionContextMenuAddUserToGroupButton<br/>Condition: esri_workflow_workflowConnectionOnlineAndAdminUserCondition</td></tr>
<tr><td><span title="esri_workflow_workflowConnectionContextMenuButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/WorkflowConnectionAdd32.png"></span></td><td>Name: Add Workflow (Classic) Connection<br/>ID: esri_workflow_workflowConnectionContextMenuButton<br/>Condition: esri_workflow_canAddWorkflowConnectionCondition</td></tr>
<tr><td><span title="esri_workflow_workflowConnectionContextMenuDataWorkspaceLoginButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseConnection16.png"></span></td><td>Name: Update Data Workspace Login<br/>ID: esri_workflow_workflowConnectionContextMenuDataWorkspaceLoginButton<br/>Condition: esri_workflow_workflowIndividualDataWorkspaceCondition</td></tr>
<tr><td><span title="esri_workflow_workflowConnectionContextMenuOpenButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/WorkflowConnection16.png"></span></td><td>Name: Open Workflow Connection<br/>ID: esri_workflow_workflowConnectionContextMenuOpenButton</td></tr>
<tr><td></td><td>Name: Workflow Administrator<br/>ID: esri_workflow_workflowConnectionContextMenuOpenInAdminButton<br/>Condition: esri_workflow_workflowConnectionOpenAdminCondition</td></tr>
<tr><td><span title="esri_workflow_workflowConnectionContextMenuRemoveButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Remove<br/>ID: esri_workflow_workflowConnectionContextMenuRemoveButton<br/>Condition: esri_worklflow_jobNotExecutingCondition</td></tr>
<tr><td><span title="esri_workflow_workflowDiagramContextMenuCheckButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark16.png"></span></td><td>Name: Mark Step Complete<br/>ID: esri_workflow_workflowDiagramContextMenuCheckButton</td></tr>
<tr><td><span title="esri_workflow_workflowDiagramContextMenuOpenStepHelp"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/HelpSystemBlue16.png"></span></td><td>Name: Open Step Help<br/>ID: esri_workflow_workflowDiagramContextMenuOpenStepHelp</td></tr>
<tr><td><span title="esri_workflow_workflowDiagramContextMenuRunButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRun16.png"></span></td><td>Name: Execute Step<br/>ID: esri_workflow_workflowDiagramContextMenuRunButton</td></tr>
<tr><td></td><td>Name: Set as Current Step<br/>ID: esri_workflow_workflowDiagramContextMenuSetCurrentButton</td></tr>
<tr><td><span title="esri_workflow_workflowView"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/WorkFlowConnection32.png"></span></td><td>Name: Workflow View (Classic)<br/>ID: esri_workflow_workflowView<br/>Condition: esri_workflow_isNotServerConnection</td></tr>
</table>

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Buffer Units<br/>ID: esri_workflow_bufferUnitsComboBox<br/>Condition: esri_workflow_defineAOIBufferState</td></tr>
</table>

<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Buffer Points/Lines<br/>ID: esri_workflow_bufferCheckBox</td></tr>
<tr><td>Name: Merge Features<br/>ID: esri_workflow_mergeCheckBox</td></tr>
</table>

<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No customControl declared.</p>
<h3><a id="dynamicmenu">dynamicMenu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No dynamicMenu declared.</p>
<h3><a id="editbox">editBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Buffer Distance<br/>ID: esri_workflow_bufferDistanceEditBox<br/>Condition: esri_workflow_defineAOIBufferState</td></tr>
</table>

<h3><a id="labelcontrol">labelControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No labelControl declared.</p>
<h3><a id="spinner">spinner</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No spinner declared.</p>
<h3><a id="tool">tool</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No tool declared.</p>
<h2><a id="categories">categories</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_workflow_userConfigurationViews</td></tr>
</table>

<h2><a id="conditions">conditions</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: The user can assign the job to themself<br/>ID: esri_workflow_assignJobToSelfCondition</td></tr>
<tr><td>Name: A Task item can be added to the Workflow (Classic) Repository<br/>ID: esri_workflow_canAddTaskFileCondition</td></tr>
<tr><td>Name: A Workflow (Classic) Connection can be added<br/>ID: esri_workflow_canAddWorkflowConnectionCondition</td></tr>
<tr><td>ID: esri_workflow_CloseJobEnabledCondition</td></tr>
<tr><td>Name: A Workflow user is buffering points/lines while defining an LOI<br/>ID: esri_workflow_defineAOIBufferCondition</td></tr>
<tr><td>Name: A Workflow user is defining an LOI<br/>ID: esri_workflow_defineAOICondition</td></tr>
<tr><td>Name: A Worflow job can be deleted<br/>ID: esri_workflow_DeleteJobsEnabledCondition</td></tr>
<tr><td>Name: A Worflow job version can be deleted<br/>ID: esri_workflow_DeleteVersionEnabledCondition</td></tr>
<tr><td>ID: esri_workflow_ExportCSVEnabledCondition</td></tr>
<tr><td>Name: Map not open by step<br/>ID: esri_workflow_ExportMapCondition</td></tr>
<tr><td>Name: The user can use workflow diagram navigation tool<br/>ID: esri_workflow_inWorkflowTabCondition</td></tr>
<tr><td>Name: Pro is connected to server<br/>ID: esri_workflow_isNotServerConnection</td></tr>
<tr><td>Name: In a map pane<br/>ID: esri_workflow_mapPaneCondition</td></tr>
<tr><td>Name: Connected to an online workflow repository<br/>ID: esri_workflow_onlineCondition</td></tr>
<tr><td>ID: esri_workflow_ReopenJobEnabledCondition</td></tr>
<tr><td>Name: Connected to an online workflow repository and user can take jobs offline<br/>ID: esri_workflow_takeOfflineCondition</td></tr>
<tr><td>Name: Unimplemented functionality that should always be disabled<br/>ID: esri_workflow_unimplementedCondition</td></tr>
<tr><td>Name: A Workflow user can update job properties<br/>ID: esri_workflow_updateJobPropertiesCondition</td></tr>
<tr><td>Name: User has administrator privileges<br/>ID: esri_workflow_workflowAdministratorUserPrivilegeCondition</td></tr>
<tr><td>Name: A Worflow job can be assigned<br/>ID: esri_workflow_workflowAssignAnyJobUserPrivilegeCondition</td></tr>
<tr><td>Name: A Worflow user can subscribe to notifications<br/>ID: esri_workflow_workflowCanSubscribeToNotificationsUserPrivilegeCondition</td></tr>
<tr><td>Name: A Worflow job can be closed<br/>ID: esri_workflow_workflowCloseJobUserPrivilegeCondition</td></tr>
<tr><td>Name: A Workflow (Classic) Connection exists<br/>ID: esri_workflow_workflowConnectionExistsState</td></tr>
<tr><td>Name: A Workflow (Classic) Connection is online and the user is an administrator<br/>ID: esri_workflow_workflowConnectionOnlineAndAdminUserCondition</td></tr>
<tr><td>Name: The user is able to open the Pro Admin<br/>ID: esri_workflow_workflowConnectionOpenAdminCondition</td></tr>
<tr><td>Name: A Worflow job can be created<br/>ID: esri_workflow_workflowCreateJobUserPrivilegeCondition</td></tr>
<tr><td>Name: A Worflow job map can be deleted<br/>ID: esri_workflow_workflowDeleteMXDUserPrivilegeCondition</td></tr>
<tr><td>Name: A Worflow job can be exported<br/>ID: esri_workflow_workflowExportJobsUserPrivilegeCondition</td></tr>
<tr><td>Name: Configuration has an individual data workspace<br/>ID: esri_workflow_workflowIndividualDataWorkspaceCondition</td></tr>
<tr><td>Name: A Workflow user can update the LOI<br/>ID: esri_workflow_workflowManageAOICondition</td></tr>
<tr><td>Name: A Worflow job can be reopened<br/>ID: esri_workflow_workflowReopenJobUserPrivilegeCondition</td></tr>
<tr><td>Name: A job is executing<br/>ID: esri_worklflow_jobNotExecutingCondition</td></tr>
</table>

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Job Attachments<br/>ID: esri_workflow_attachmentsDockPane<br/>Condition: esri_workflow_jobView</td></tr>
<tr><td>Name: Job Properties<br/>ID: esri_workflow_jobPropertiesDockPane<br/>Condition: esri_workflow_workflowPane</td></tr>
<tr><td>Name: Update Users and Groups<br/>ID: esri_workflow_userConfigurationDockPane<br/>Condition: esri_workflow_workflowConnectionOnlineAndAdminUserCondition</td></tr>
<tr><td>Name: Workflow<br/>ID: esri_workflow_workerDockPane</td></tr>
</table>

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_workflow_createJobGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobCreate32.png"></span></td><td>Name: New Job<br/>ID: esri_workflow_createJobGallery<br/>Condition: esri_workflow_workflowCreateJobUserPrivilegeCondition</td></tr>
<tr><td><span title="esri_workflow_jobModifyAttachments"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PaperClip32.png"></span></td><td>Name: Attachments<br/>ID: esri_workflow_jobModifyAttachments</td></tr>
</table>

<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_workflow_actionsGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Job16.png"></span></td><td>Name: Actions<br/>ID: esri_workflow_actionsGroup</td></tr>
<tr><td><span title="esri_workflow_aoiSelectionGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectTool16.png"></span></td><td>Name: Selection<br/>ID: esri_workflow_aoiSelectionGroup</td></tr>
<tr><td><span title="esri_workflow_createJobGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobCreate16.png"></span></td><td>Name: Create Jobs<br/>ID: esri_workflow_createJobGroup</td></tr>
<tr><td><span title="esri_workflow_defineAOICloseGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericApply16.png"></span></td><td>Name: Close<br/>ID: esri_workflow_defineAOICloseGroup</td></tr>
<tr><td><span title="esri_workflow_defineAOIDrawGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCreateFeaturesWindowShow16.png"></span></td><td>Name: Draw LOI<br/>ID: esri_workflow_defineAOIDrawGroup</td></tr>
<tr><td></td><td>Name: Define Job Location<br/>ID: esri_workflow_defineJobLocation</td></tr>
<tr><td></td><td>Name: Export<br/>ID: esri_workflow_exportGroup</td></tr>
<tr><td><span title="esri_workflow_job_selectionGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectTool16.png"></span></td><td>Name: Selection<br/>ID: esri_workflow_job_selectionGroup</td></tr>
<tr><td><span title="esri_workflow_jobAssignGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/UserArrow16.png"></span></td><td>Name: Assign<br/>ID: esri_workflow_jobAssignGroup</td></tr>
<tr><td><span title="esri_workflow_jobGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobTakeOffline16.png"></span></td><td>Name: Job<br/>ID: esri_workflow_jobGroup</td></tr>
<tr><td><span title="esri_workflow_jobManageGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PaperClip16.png"></span></td><td>Name: Manage<br/>ID: esri_workflow_jobManageGroup</td></tr>
<tr><td><span title="esri_workflow_jobWorkflowExecutionGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRun16.png"></span></td><td>Name: Workflow<br/>ID: esri_workflow_jobWorkflowExecutionGroup</td></tr>
<tr><td><span title="esri_workflow_jobWorkflowViewGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Zoom-to-current-step-16.png"></span></td><td>Name: View<br/>ID: esri_workflow_jobWorkflowViewGroup</td></tr>
<tr><td></td><td>Name: Navigate<br/>ID: esri_workflow_navigateGroup</td></tr>
<tr><td><span title="esri_workflow_offlineGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobTakeOffline16.png"></span></td><td>Name: Offline<br/>ID: esri_workflow_offlineGroup</td></tr>
<tr><td><span title="esri_workflow_selectionGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectTool16.png"></span></td><td>Name: Selection<br/>ID: esri_workflow_selectionGroup</td></tr>
<tr><td></td><td>Name: DB Connection<br/>ID: esri_workflow_workflowDBConnectionGroup</td></tr>
</table>

<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No insertSheet declared.</p>
<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: CreateJob<br/>ID: esri_workflow_createJobContextMenu</td></tr>
<tr><td></td><td>Name: CreateJobFavorite<br/>ID: esri_workflow_createJobFavContextMenu</td></tr>
<tr><td><span title="esri_workflow_exportMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobExport32.png"></span></td><td>Name: Export<br/>ID: esri_workflow_exportMenu</td></tr>
<tr><td></td><td>Name: WorkflowConnection<br/>ID: esri_workflow_workflowConnectionContextMenu</td></tr>
<tr><td></td><td>Name: WorkflowStepAction<br/>ID: esri_workflow_workflowDiagramContextMenu</td></tr>
<tr><td></td><td>Name: WorkflowConnections<br/>ID: esri_workflow_workflowFolderContextMenu</td></tr>
</table>

<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No miniToolbars declared.</p>
<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Workflow Manager<br/>ID: workflow_module</td></tr>
</table>

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="buttonpalette">buttonPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No buttonPalette declared.</p>
<h3><a id="toolpalette">toolPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Delete<br/>ID: esri_workflow_deleteJobsPalette</td></tr>
</table>

<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_workflow_jobView"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Job16.png"></span></td><td>Name:  <br/>ID: esri_workflow_jobView</td></tr>
<tr><td><span title="esri_workflow_workflowPane"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/WorkflowConnection16.png"></span></td><td>Name:  <br/>ID: esri_workflow_workflowPane</td></tr>
</table>

<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No propertySheets declared.</p>
<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No splitButtons declared.</p>
<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No subgroups declared.</p>
<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Workflow<br/>ID: esri_workflow_workflowTabGroup</td></tr>
</table>

<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Define LOI<br/>ID: esri_workflow_defineAOITab<br/>Condition: esri_workflow_defineAOICondition</td></tr>
<tr><td>Name: Workflow<br/>ID: esri_workflow_homeTab<br/>Condition: esri_workflow_workflowPane</td></tr>
<tr><td>Name: Job<br/>ID: esri_workflow_jobHomeTab<br/>Condition: esri_workflow_jobView</td></tr>
<tr><td>Name: Workflow<br/>ID: esri_workflow_mapPaneTab<br/>Condition: esri_workflow_mapPaneCondition</td></tr>
</table>

<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_workflow_bufferToolbar</td></tr>
</table>



Click this link to view [ADWorkflow.daml](../blob/master/DAML/ADWorkflow.daml.xml).
