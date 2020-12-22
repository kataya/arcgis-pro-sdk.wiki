```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          12/11/2020
ArcGIS Pro:    2.7
Visual Studio: 2017, 2019
```


Click this link to view [ADCore.daml](../blob/master/DAML/ADCore.daml.xml).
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

<tr><td><span title="esri_addFavoriteButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FavoriteStar16.png"></span></td><td>Name: Add To Favorites<br/>ID: esri_addFavoriteButton<br/>Condition: esri_projectItem_isValidAndOpenProjectCondition</td></tr>
<tr><td><span title="esri_addProjectItemToNewProjectsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FavoriteStar16.png"></span></td><td>Name: Add To New Projects<br/>ID: esri_addProjectItemToNewProjectsButton<br/>Condition: esri_projectItem_isValidAndOpenProjectCondition</td></tr>
<tr><td><span title="esri_core_addToProject"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td><td>Name: Add To Project<br/>ID: esri_core_addToProject</td></tr>
<tr><td></td><td>Name: Device Location Options<br/>ID: esri_core_deviceLocation_openBackstageOptionsButton</td></tr>
<tr><td><span title="esri_core_editCopyButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy32.png"></span></td><td>Name: Copy<br/>ID: esri_core_editCopyButton</td></tr>
<tr><td></td><td>Name: Copy Path<br/>ID: esri_core_editCopyPaths</td></tr>
<tr><td><span title="esri_core_editCutButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut32.png"></span></td><td>Name: Cut<br/>ID: esri_core_editCutButton</td></tr>
<tr><td><span title="esri_core_editDeleteButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete<br/>ID: esri_core_editDeleteButton</td></tr>
<tr><td><span title="esri_core_editPasteButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td><td>Name: Paste<br/>ID: esri_core_editPasteButton</td></tr>
<tr><td><span title="esri_core_editPasteSpecialButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td><td>Name: Paste Special<br/>ID: esri_core_editPasteSpecialButton</td></tr>
<tr><td><span title="esri_core_exitApplicationButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Close16.png"></span></td><td>Name: Exit<br/>ID: esri_core_exitApplicationButton</td></tr>
<tr><td></td><td>Name: Hide Pop-ups<br/>ID: esri_core_HideItemTooltips</td></tr>
<tr><td><span title="esri_core_newFolderButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FolderNew32.png"></span></td><td>Name: Folder<br/>ID: esri_core_newFolderButton</td></tr>
<tr><td><span title="esri_core_newProjectButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectNew16.png"></span></td><td>Name: New<br/>ID: esri_core_newProjectButton</td></tr>
<tr><td></td><td>Name: Open<br/>ID: esri_core_openButton</td></tr>
<tr><td><span title="esri_core_openProjectButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectOpenState32.png"></span></td><td>Name: Open<br/>ID: esri_core_openProjectButton</td></tr>
<tr><td><span title="esri_core_previewCaptureThumbnail"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ItemThumbnailCreate32.png"></span></td><td>Name: Create Thumbnail<br/>ID: esri_core_previewCaptureThumbnail<br/>Condition: esri_core_previewCaptureThumbnail_condition</td></tr>
<tr><td><span title="esri_core_previewFixedZoomInButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomIn_B_16.png"></span></td><td>Name: Fixed Zoom In<br/>ID: esri_core_previewFixedZoomInButton</td></tr>
<tr><td><span title="esri_core_previewFixedZoomOutButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomOut_B_16.png"></span></td><td>Name: Fixed Zoom Out<br/>ID: esri_core_previewFixedZoomOutButton</td></tr>
<tr><td><span title="esri_core_previewNextExtentButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueRightArrowLongTail16.png"></span></td><td>Name: Next Extent<br/>ID: esri_core_previewNextExtentButton</td></tr>
<tr><td><span title="esri_core_previewPrevExtentButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueLeftArrowLongTail16.png"></span></td><td>Name: Previous Extent<br/>ID: esri_core_previewPrevExtentButton</td></tr>
<tr><td><span title="esri_core_previewZoomFullButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFullExtent16.png"></span></td><td>Name: Zoom Full Extent<br/>ID: esri_core_previewZoomFullButton</td></tr>
<tr><td><span title="esri_core_previewZoomToSelectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionZoomToSelected16.png"></span></td><td>Name: Zoom To Selection<br/>ID: esri_core_previewZoomToSelectionButton<br/>Condition: esri_core_previewZoomToSelectionButton</td></tr>
<tr><td></td><td>Name: Columns<br/>ID: esri_core_projectDetailsView<br/>Condition: esri_core_resourcesPane</td></tr>
<tr><td><span title="esri_core_projectTilesView"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ViewGallery32.png"></span></td><td>Name: Tiles<br/>ID: esri_core_projectTilesView<br/>Condition: esri_core_resourcesPane</td></tr>
<tr><td><span title="esri_core_projectViewClearSort"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td><td>Name: Default Sort<br/>ID: esri_core_projectViewClearSort<br/>Condition: esri_core_resourcesPane</td></tr>
<tr><td></td><td>Name: Details Panel<br/>ID: esri_core_projectViewLayoutCheckBoxOpen<br/>Condition: esri_core_resourcesPane</td></tr>
<tr><td><span title="esri_core_redoButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditRedo_B_32.png"></span></td><td>Name: Redo<br/>ID: esri_core_redoButton</td></tr>
<tr><td><span title="esri_core_refresh"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRefresh32.png"></span></td><td>Name: Refresh<br/>ID: esri_core_refresh</td></tr>
<tr><td><span title="esri_core_Remove"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td><td>Name: Remove<br/>ID: esri_core_Remove</td></tr>
<tr><td><span title="esri_core_rename"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericPencil32.png"></span></td><td>Name: Rename<br/>ID: esri_core_rename</td></tr>
<tr><td></td><td>Name: Repair<br/>ID: esri_core_repairProjectItem</td></tr>
<tr><td><span title="esri_core_saveProjectAsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectSaveAs32.png"></span></td><td>Name: Save As<br/>ID: esri_core_saveProjectAsButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_core_saveProjectButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectSave32.png"></span></td><td>Name: Save<br/>ID: esri_core_saveProjectButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_core_showContentsDockPane"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ContentsWindowShow32.png"></span></td><td>Name: Contents<br/>ID: esri_core_showContentsDockPane</td></tr>
<tr><td></td><td>Name: Show Detailed Pop-ups<br/>ID: esri_core_ShowDetailedItemTooltips</td></tr>
<tr><td></td><td>Name: Help<br/>ID: esri_core_showHelpButton</td></tr>
<tr><td></td><td>Name: Show Pop-ups<br/>ID: esri_core_ShowItemTooltips</td></tr>
<tr><td><span title="esri_core_showOptionsSheetButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions32.png"></span></td><td>Name: Options<br/>ID: esri_core_showOptionsSheetButton</td></tr>
<tr><td><span title="esri_core_showProjectDockPane"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectWindow32.png"></span></td><td>Name: Catalog Pane<br/>ID: esri_core_showProjectDockPane<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_core_showProjectView"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProject32.png"></span></td><td>Name: Catalog View<br/>ID: esri_core_showProjectView<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_core_sortCategory"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td><td>Name: Category<br/>ID: esri_core_sortCategory</td></tr>
<tr><td><span title="esri_core_sortClear"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td><td>Name: Clear<br/>ID: esri_core_sortClear</td></tr>
<tr><td><span title="esri_core_sortDate"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td><td>Name: Date<br/>ID: esri_core_sortDate</td></tr>
<tr><td><span title="esri_core_sortKey"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td><td>Name: Key<br/>ID: esri_core_sortKey</td></tr>
<tr><td><span title="esri_core_sortName"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td><td>Name: Name<br/>ID: esri_core_sortName</td></tr>
<tr><td><span title="esri_core_sortType"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td><td>Name: Type<br/>ID: esri_core_sortType</td></tr>
<tr><td><span title="esri_core_syncPortalItemButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOnlineSync16.png"></span></td><td>Name: Update<br/>ID: esri_core_syncPortalItemButton</td></tr>
<tr><td><span title="esri_core_undoButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditUndo_B_32.png"></span></td><td>Name: Undo<br/>ID: esri_core_undoButton</td></tr>
<tr><td><span title="esri_core_unlinkPortalItemButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOverlayLinked16.png"></span></td><td>Name: Unlink<br/>ID: esri_core_unlinkPortalItemButton</td></tr>
<tr><td><span title="esri_itemInfoRefreshButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRefresh16.png"></span></td><td>Name: Refresh<br/>ID: esri_itemInfoRefreshButton</td></tr>
</table>

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No comboBox declared.</p>
<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Show Basemap<br/>ID: esri_core_previewShowBasemap<br/>Condition: esri_core_previewShowBasemapCondition</td></tr>
</table>

<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_core_CommandSearchControl"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/User16.png"></span></td><td>Name: CommandSearch<br/>ID: esri_core_CommandSearchControl</td></tr>
<tr><td><span title="esri_core_notificationControl"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/User16.png"></span></td><td>Name: test<br/>ID: esri_core_notificationControl</td></tr>
<tr><td><span title="esri_core_redoHistory"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditRedo_B_16.png"></span></td><td>Name: Redo<br/>ID: esri_core_redoHistory</td></tr>
<tr><td><span title="esri_core_signOnControl"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/User16.png"></span></td><td>Name: Not Signed In<br/>ID: esri_core_signOnControl</td></tr>
<tr><td><span title="esri_core_undoHistory"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditUndo_B_16.png"></span></td><td>Name: Undo<br/>ID: esri_core_undoHistory</td></tr>
</table>

<h3><a id="dynamicmenu">dynamicMenu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_core_addItemsDynamicMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td><td>Name: Add<br/>ID: esri_core_addItemsDynamicMenu</td></tr>
<tr><td><span title="esri_core_importItemsDynamicMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport32.png"></span></td><td>Name: Import<br/>ID: esri_core_importItemsDynamicMenu</td></tr>
<tr><td><span title="esri_core_newItemsDynamicMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericNewSparkleLarge32.png"></span></td><td>Name: New<br/>ID: esri_core_newItemsDynamicMenu</td></tr>
<tr><td><span title="esri_core_sortColumns"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td><td>Name: Sort<br/>ID: esri_core_sortColumns</td></tr>
<tr><td></td><td>Name: Reset Panes<br/>ID: esri_dockPaneSetDynamicMenu</td></tr>
</table>

<h3><a id="editbox">editBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No editBox declared.</p>
<h3><a id="labelcontrol">labelControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name:  <br/>ID: esri_emptyLabel1</td></tr>
</table>

<h3><a id="spinner">spinner</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No spinner declared.</p>
<h3><a id="tool">tool</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No tool declared.</p>
<h2><a id="categories">categories</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_browseDialogFilters</td></tr>
<tr><td>ID: esri_browseFilters</td></tr>
<tr><td>ID: esri_browsePlaces</td></tr>
<tr><td>ID: esri_cef_customSchemes</td></tr>
<tr><td>ID: esri_commandSearchCategory</td></tr>
<tr><td>ID: esri_core_dataTemplates</td></tr>
<tr><td>ID: esri_core_itemCategories</td></tr>
<tr><td>ID: esri_core_multiSelectRecognizer</td></tr>
<tr><td>ID: esri_core_projectContainers</td></tr>
<tr><td>ID: esri_core_projectViewProviders</td></tr>
<tr><td>ID: esri_customItems</td></tr>
<tr><td>ID: esri_customizedCommandsCategory</td></tr>
<tr><td>ID: esri_embeddableControls</td></tr>
<tr><td>ID: esri_item</td></tr>
<tr><td>ID: esri_itemInfoType</td></tr>
<tr><td>ID: esri_project_historyControls</td></tr>
<tr><td>ID: esri_sharingCategory</td></tr>
<tr><td>ID: esri_tasks_embeddableControls</td></tr>
<tr><td>ID: portalSharingFilter</td></tr>
<tr><td>ID: portalStatusFilter</td></tr>
<tr><td>ID: portalTypesFilter</td></tr>
</table>

<h2><a id="conditions">conditions</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Browse Places Online<br/>ID: esri_browsePlaces_Online_Condition</td></tr>
<tr><td>ID: esri_core_noCustomize</td></tr>
<tr><td>Name: No panes active<br/>ID: esri_core_noPanesCondition</td></tr>
<tr><td>ID: esri_core_previewActiveCondition</td></tr>
<tr><td>ID: esri_core_previewShowBasemapCondition</td></tr>
<tr><td>ID: esri_core_projectItem_resourcesOnlyPane</td></tr>
<tr><td>ID: esri_core_projectItem_resourcesPane</td></tr>
<tr><td>Name: Search tab<br/>ID: esri_core_search</td></tr>
<tr><td>ID: esri_core_search_orgOnlyCondition</td></tr>
<tr><td>ID: esri_core_showInsertTab</td></tr>
<tr><td>ID: esri_core_showViewTab</td></tr>
<tr><td>ID: esri_show_analysisTab</td></tr>
</table>

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Contents<br/>ID: esri_core_contentsDockPane</td></tr>
<tr><td>Name: Notifications<br/>ID: esri_core_notificationDockPane</td></tr>
<tr><td>Name: Catalog<br/>ID: esri_core_projectDockPane</td></tr>
<tr><td>Name: History<br/>ID: esri_core_projectHistoryDockPane</td></tr>
</table>

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No galleries declared.</p>
<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_core_clipboardGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td><td>Name: Clipboard<br/>ID: esri_core_clipboardGroup</td></tr>
<tr><td><span title="esri_core_create"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td><td>Name: Create<br/>ID: esri_core_create</td></tr>
<tr><td><span title="esri_core_dockWindows"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectWindow16.png"></span></td><td>Name: Windows<br/>ID: esri_core_dockWindows</td></tr>
<tr><td><span title="esri_core_favoritesData"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FavoriteStar16.png"></span></td><td>Name: Favorites<br/>ID: esri_core_favoritesData</td></tr>
<tr><td><span title="esri_core_organize"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td><td>Name: Organize<br/>ID: esri_core_organize</td></tr>
<tr><td></td><td>Name: Navigate<br/>ID: esri_core_previewNavigateGroup</td></tr>
<tr><td></td><td>Name: Preview<br/>ID: esri_core_previewPreviewGroup</td></tr>
<tr><td><span title="esri_core_projectData"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProject16.png"></span></td><td>Name: Project<br/>ID: esri_core_projectData</td></tr>
<tr><td><span title="esri_core_projectViewOptionsGroup"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions16.png"></span></td><td>Name: Options<br/>ID: esri_core_projectViewOptionsGroup<br/>Condition: esri_core_projectItem_resourcesPane</td></tr>
<tr><td><span title="esri_core_update"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td><td>Name: Update<br/>ID: esri_core_update</td></tr>
</table>

<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: General<br/>ID: esri_core_ApplicationOptionsPropertyPage</td></tr>
<tr><td>Name: Language<br/>ID: esri_core_LanguagePropertyPage</td></tr>
<tr><td>Name: Device Location<br/>ID: esri_core_locationSourcesPage</td></tr>
<tr><td>Name: Current Settings<br/>ID: esri_core_ProjectOptionsPropertyPage</td></tr>
<tr><td>Name: Proofing<br/>ID: esri_core_Proofing</td></tr>
<tr><td>Name: User Interface<br/>ID: esri_core_userInterfacePropertyPage</td></tr>
<tr><td>Name: Customize the Ribbon<br/>ID: esri_mapping_customizePropertyPage<br/>Condition: esri_core_noCustomize</td></tr>
<tr><td>Name: Quick Access Toolbar<br/>ID: esri_mapping_customizeQATPropertyPage<br/>Condition: esri_core_noCustomize</td></tr>
<tr><td>Name: Share and Download<br/>ID: esri_sharing_SharingPropertyPage</td></tr>
</table>

<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Folder General Item<br/>ID: esri_BrowseDialog_FolderGeneral</td></tr>
<tr><td>Name: Browse Dialog Single Rename Item<br/>ID: esri_BrowseDialog_SingleItem</td></tr>
<tr><td>Name: -<br/>ID: esri_favoritesItemDefaultContextMenu</td></tr>
<tr><td>Name: -<br/>ID: esri_projectDefaultContextMenu</td></tr>
<tr><td>Name: -<br/>ID: esri_projectDefaultContextMenu_withKnowledgeGraph</td></tr>
</table>

<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No miniToolbars declared.</p>
<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Project Module<br/>ID: esri_core_module</td></tr>
</table>

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="buttonpalette">buttonPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Item Pop-ups<br/>ID: esri_core_popupTooltipPalette</td></tr>
<tr><td>Name: Display Type<br/>ID: esri_core_projectViewDisplayType</td></tr>
</table>

<h3><a id="toolpalette">toolPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No toolPalette declared.</p>
<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_core_resourcesPane"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProject16.png"></span></td><td>Name: Catalog<br/>ID: esri_core_resourcesPane</td></tr>
<tr><td><span title="esri_core_startPage"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StartPage16.png"></span></td><td>Name: Start Page<br/>ID: esri_core_startPage</td></tr>
</table>

<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Options<br/>ID: esri_core_optionsPropertySheet</td></tr>
</table>

<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_core_editPasteSplitButton</td></tr>
<tr><td>ID: esri_core_redoSplitButton</td></tr>
<tr><td>ID: esri_core_undoSplitButton</td></tr>
</table>

<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_core_editBtns</td></tr>
<tr><td>ID: esri_core_newItems</td></tr>
<tr><td>ID: esri_core_organizeItems1</td></tr>
<tr><td>ID: esri_core_organizeItems2</td></tr>
<tr><td>ID: esri_core_organizeItems3</td></tr>
</table>

<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Catalog View<br/>ID: esri_core_previewTabGroup</td></tr>
</table>

<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Analysis<br/>ID: esri_core_analysisTab</td></tr>
<tr><td>Name: Catalog<br/>ID: esri_core_homeTab<br/>Condition: esri_core_resourcesPane</td></tr>
<tr><td>Name: Insert<br/>ID: esri_core_insertTab</td></tr>
<tr><td>Name: Preview<br/>ID: esri_core_previewTab<br/>Condition: esri_core_previewActiveCondition</td></tr>
<tr><td>Name: View<br/>ID: esri_core_viewTab</td></tr>
</table>

<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No toolbars declared.</p>


Click this link to view [ADCore.daml](../blob/master/DAML/ADCore.daml.xml).
