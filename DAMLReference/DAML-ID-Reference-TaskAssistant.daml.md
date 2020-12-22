```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          12/11/2020
ArcGIS Pro:    2.7
Visual Studio: 2017, 2019
```


Click this link to view [TaskAssistant.daml](../blob/master/DAML/TaskAssistant.daml.xml).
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

<tr><td></td><td>Name: Editable<br/>ID: esri_tasks_ContentsEditable</td></tr>
<tr><td></td><td>Name: Labelled<br/>ID: esri_tasks_ContentsLabelled</td></tr>
<tr><td></td><td>Name: Selectable<br/>ID: esri_tasks_ContentsSelectable</td></tr>
<tr><td></td><td>Name: Selected<br/>ID: esri_tasks_ContentsSelected</td></tr>
<tr><td></td><td>Name: Snappable<br/>ID: esri_tasks_ContentsSnappable</td></tr>
<tr><td></td><td>Name: Visible<br/>ID: esri_tasks_ContentsVisible</td></tr>
<tr><td><span title="esri_tasks_Copy"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td><td>Name: Copy<br/>ID: esri_tasks_Copy</td></tr>
<tr><td><span title="esri_tasks_Cut"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut16.png"></span></td><td>Name: Cut<br/>ID: esri_tasks_Cut</td></tr>
<tr><td><span title="esri_tasks_Delete"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Delete<br/>ID: esri_tasks_Delete</td></tr>
<tr><td><span title="esri_tasks_Designer"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditTaskItemInDesigner16.png"></span></td><td>Name: Edit In Designer<br/>ID: esri_tasks_Designer<br/>Condition: esri_tasks_IsTaskFileLoadedCondition</td></tr>
<tr><td><span title="esri_tasks_EditProjectTaskItem"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditTaskItemInDesigner16.png"></span></td><td>Name: Edit In Designer<br/>ID: esri_tasks_EditProjectTaskItem<br/>Condition: esri_tasks_openProjectCondition</td></tr>
<tr><td></td><td>Name: Exit Designer<br/>ID: esri_tasks_ExitDesigner<br/>Condition: esri_tasks_openProjectCondition</td></tr>
<tr><td><span title="esri_tasks_ImportOpenTaskFile"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport16.png"></span></td><td>Name: Import And Open<br/>ID: esri_tasks_ImportOpenTaskFile<br/>Condition: esri_tasks_openProjectCondition</td></tr>
<tr><td><span title="esri_tasks_ImportTaskFile"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport16.png"></span></td><td>Name: Import And Open Task<br/>ID: esri_tasks_ImportTaskFile<br/>Condition: esri_tasks_openProjectCondition</td></tr>
<tr><td><span title="esri_tasks_ImportTaskFileBrowse"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FolderOpenState16.png"></span></td><td>Name: Browse...<br/>ID: esri_tasks_ImportTaskFileBrowse<br/>Condition: esri_tasks_openProjectCondition</td></tr>
<tr><td></td><td>Name: Move to Next Step<br/>ID: esri_tasks_MoveToNextStep</td></tr>
<tr><td><span title="esri_tasks_NewPalette"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TaskNewPalette16.png"></span></td><td>Name: Create Palette<br/>ID: esri_tasks_NewPalette</td></tr>
<tr><td><span title="esri_tasks_NewPaletteStep"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TaskNewStepInPalette16.png"></span></td><td>Name: Step in Palette<br/>ID: esri_tasks_NewPaletteStep</td></tr>
<tr><td><span title="esri_tasks_NewProjectTaskItem"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TaskItemNew16.png"></span></td><td>Name: New Task Item<br/>ID: esri_tasks_NewProjectTaskItem<br/>Condition: esri_tasks_openProjectCondition</td></tr>
<tr><td><span title="esri_tasks_NewStep"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TaskNewStep16.png"></span></td><td>Name: Step<br/>ID: esri_tasks_NewStep</td></tr>
<tr><td><span title="esri_tasks_NewTask"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TaskNewTask16.png"></span></td><td>Name: Task<br/>ID: esri_tasks_NewTask</td></tr>
<tr><td><span title="esri_tasks_NewTaskGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TaskGroupNew16.png"></span></td><td>Name: Task Group<br/>ID: esri_tasks_NewTaskGroup</td></tr>
<tr><td></td><td>Name: Open<br/>ID: esri_tasks_OpenItem</td></tr>
<tr><td><span title="esri_tasks_OpenProjectTaskItem"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TaskItem16.png"></span></td><td>Name: Open<br/>ID: esri_tasks_OpenProjectTaskItem<br/>Condition: esri_tasks_openProjectCondition</td></tr>
<tr><td><span title="esri_tasks_Paste"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td><td>Name: Paste<br/>ID: esri_tasks_Paste</td></tr>
<tr><td><span title="esri_tasks_ProjectTaskFileProperties"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_tasks_ProjectTaskFileProperties<br/>Condition: esri_tasks_openProjectCondition</td></tr>
<tr><td><span title="esri_tasks_ProjectTaskItemProperties"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_tasks_ProjectTaskItemProperties<br/>Condition: esri_tasks_ExecuteOnlyCondition</td></tr>
<tr><td><span title="esri_tasks_RemoveProjectTaskItem"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Delete<br/>ID: esri_tasks_RemoveProjectTaskItem<br/>Condition: esri_tasks_ExecuteOnlyCondition</td></tr>
<tr><td></td><td>Name: Rename<br/>ID: esri_tasks_Rename</td></tr>
<tr><td></td><td>Name: Run Step<br/>ID: esri_tasks_RunStep</td></tr>
<tr><td><span title="esri_tasks_SaveAsTaskFile"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TaskFile32.png"></span></td><td>Name: Task File<br/>ID: esri_tasks_SaveAsTaskFile<br/>Condition: esri_tasks_IsTaskFileLoadedExecuteOnlyCondition</td></tr>
<tr><td></td><td>Name: Save As...<br/>ID: esri_tasks_SendProjectTaskItemToFile<br/>Condition: esri_tasks_ExecuteOnlyCondition</td></tr>
<tr><td></td><td>Name: Email<br/>ID: esri_tasks_SendProjectTaskItemToMail<br/>Condition: esri_tasks_ExecuteOnlyCondition</td></tr>
<tr><td><span title="esri_tasks_ShowTasks"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TaskAssistant32.png"></span></td><td>Name: Tasks<br/>ID: esri_tasks_ShowTasks</td></tr>
<tr><td></td><td>Name: Skip Step<br/>ID: esri_tasks_SkipStep</td></tr>
<tr><td></td><td>Name: Check For Updates<br/>ID: esri_tasks_UpdateProjectTaskItem<br/>Condition: esri_tasks_disabledCondition</td></tr>
</table>

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No comboBox declared.</p>
<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No checkBox declared.</p>
<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No customControl declared.</p>
<h3><a id="dynamicmenu">dynamicMenu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Import<br/>ID: esri_tasks_ImportMenu</td></tr>
</table>

<h3><a id="editbox">editBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No editBox declared.</p>
<h3><a id="labelcontrol">labelControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No labelControl declared.</p>
<h3><a id="spinner">spinner</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No spinner declared.</p>
<h3><a id="tool">tool</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No tool declared.</p>
<h2><a id="categories">categories</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_tasks_paneCleanupList</td></tr>
<tr><td>ID: esri_tasks_recordingCommandSkipList</td></tr>
</table>

<h2><a id="conditions">conditions</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Task pane is in Design mode<br/>ID: esri_tasks_DesignerEnabledCondition</td></tr>
<tr><td>Name: Disabled condition<br/>ID: esri_tasks_disabledCondition</td></tr>
<tr><td>Name: Task pane is in Execute mode<br/>ID: esri_tasks_ExecuteOnlyCondition</td></tr>
<tr><td>Name: Are there task items associated with the current project<br/>ID: esri_tasks_HasProjectTasksCondition</td></tr>
<tr><td>Name: Is there a task item currently loaded<br/>ID: esri_tasks_IsTaskFileLoadedCondition</td></tr>
<tr><td>Name: Is there a task item currently loaded (and not in Design mode)<br/>ID: esri_tasks_IsTaskFileLoadedExecuteOnlyCondition</td></tr>
<tr><td>Name: Is there an open project<br/>ID: esri_tasks_openProjectCondition</td></tr>
</table>

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Tasks<br/>ID: esri_taskassistant_TaskAssistantDockPane</td></tr>
<tr><td>Name: Task Designer<br/>ID: esri_taskassistant_TaskDesignerDockPane</td></tr>
</table>

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No galleries declared.</p>
<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No groups declared.</p>
<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: General<br/>ID: esri_tasks_generalTaskFileProperties</td></tr>
</table>

<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_task_insertMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TaskItem32.png"></span></td><td>Name: Task<br/>ID: esri_task_insertMenu</td></tr>
<tr><td></td><td>Name: Task Options<br/>ID: esri_taskassistant_BurgerMenu</td></tr>
<tr><td></td><td>Name: Options<br/>ID: esri_taskassistant_ContextMenu</td></tr>
<tr><td></td><td>Name: Task Designer Options<br/>ID: esri_taskassistant_DesignerBurgerMenu</td></tr>
<tr><td></td><td>Name: Contents<br/>ID: esri_taskassistant_DesignerContentsContextMenu</td></tr>
<tr><td></td><td>Name: Designer Options<br/>ID: esri_taskassistant_DesignerContextMenu</td></tr>
<tr><td></td><td>Name: Only make this<br/>ID: esri_tasks_ContentsContextMenu</td></tr>
<tr><td><span title="esri_tasks_ImportTaskFileMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport32.png"></span></td><td>Name: Import and Open Task File<br/>ID: esri_tasks_ImportTaskFileMenu</td></tr>
<tr><td></td><td>Name: New<br/>ID: esri_tasks_NewContextMenu</td></tr>
<tr><td><span title="esri_tasks_ShareProjectItemContextMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericExport32.png"></span></td><td>Name: Export To File<br/>ID: esri_tasks_ShareProjectItemContextMenu</td></tr>
<tr><td></td><td>Name: Tasks Container<br/>ID: TaskAssistantFileContainerContextMenu</td></tr>
<tr><td></td><td>Name: Task File<br/>ID: TaskAssistantFileItemContextMenu</td></tr>
<tr><td></td><td>Name: Task Item<br/>ID: TaskAssistantProjectItemContextMenu</td></tr>
</table>

<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No miniToolbars declared.</p>
<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Tasks<br/>ID: esri_taskassistant_TaskAssistantModule</td></tr>
</table>

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No palettes declared.</p>
<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No panes declared.</p>
<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Task Item Properties<br/>ID: esri_tasks_propertySheet</td></tr>
</table>

<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No splitButtons declared.</p>
<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No subgroups declared.</p>
<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No tabGroups declared.</p>
<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No tabs declared.</p>
<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No toolbars declared.</p>


Click this link to view [TaskAssistant.daml](../blob/master/DAML/TaskAssistant.daml.xml).
