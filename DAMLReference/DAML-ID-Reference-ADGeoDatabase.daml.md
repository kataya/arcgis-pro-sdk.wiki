```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          12/11/2020
ArcGIS Pro:    2.7
Visual Studio: 2017, 2019
```


Click this link to view [ADGeoDatabase.daml](../blob/master/DAML/ADGeoDatabase.daml.xml).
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

<tr><td></td><td>Name: Add Global IDs<br/>ID: esri_AddGlobalIDButton<br/>Condition: esri_projectItem_canAddGlobalIDCondition</td></tr>
<tr><td></td><td>Name: Attribute Rules<br/>ID: esri_AttributeRulesViewButton<br/>Condition: esri_projectItem_openSubtypesCondition</td></tr>
<tr><td><span title="esri_bimCloudItemAddToActiveMapButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td><td>Name: Download and Add To Current Map<br/>ID: esri_bimCloudItemAddToActiveMapButton<br/>Condition: esri_mapping_openProjectState</td></tr>
<tr><td></td><td>Name: Local Scene<br/>ID: esri_bimCloudItemAddToNewLocalSceneButton<br/>Condition: esri_mapping_openProjectState</td></tr>
<tr><td></td><td>Name: Map<br/>ID: esri_bimCloudItemAddToNewMapButton<br/>Condition: esri_mapping_openProjectState</td></tr>
<tr><td></td><td>Name: Scene<br/>ID: esri_bimCloudItemAddToNewSceneButton<br/>Condition: esri_mapping_openProjectState</td></tr>
<tr><td></td><td>Name: Get Status<br/>ID: esri_bimCloudItemGetStatus<br/>Condition: esri_mapping_openProjectState</td></tr>
<tr><td><span title="esri_bimCloudItemSaveManifestButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td><td>Name: Save Manifest to Project Folder<br/>ID: esri_bimCloudItemSaveManifestButton</td></tr>
<tr><td><span title="esri_bimCloudItemSaveToProjectButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td><td>Name: Download to Project Folder<br/>ID: esri_bimCloudItemSaveToProjectButton</td></tr>
<tr><td></td><td>Name: Sign In<br/>ID: esri_bimCloudSignInButton</td></tr>
<tr><td></td><td>Name: Sign Out<br/>ID: esri_bimCloudSignOutButton</td></tr>
<tr><td></td><td>Name: Upgrade to Latest Version<br/>ID: esri_bimFileUpgradeMenuButton</td></tr>
<tr><td><span title="esri_catalog_CreateSceneLayerPackageButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SceneLayerPackage32.png"></span></td><td>Name: Scene Layer Package<br/>ID: esri_catalog_CreateSceneLayerPackageButton</td></tr>
<tr><td></td><td>Name: Compact<br/>ID: esri_CompactFileGdbButton<br/>Condition: esri_projectItem_isValidCondition</td></tr>
<tr><td></td><td>Name: Compress<br/>ID: esri_CompressFileGdbButton<br/>Condition: esri_projectItem_isValidCondition</td></tr>
<tr><td></td><td>Name: Compress<br/>ID: esri_CompressFileGdbItemButton<br/>Condition: esri_projectItem_SelectedItemIsNotCompressedCondition</td></tr>
<tr><td></td><td>Name: Contingent Values<br/>ID: esri_ContingentValueButton<br/>Condition: esri_projectItem_openSubtypesCondition</td></tr>
<tr><td><span title="esri_CreateNewLocatorButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocator16.png"></span></td><td>Name: Locator<br/>ID: esri_CreateNewLocatorButton</td></tr>
<tr><td></td><td>Name: Create Replica<br/>ID: esri_CreateReplicaButton<br/>Condition: esri_projectItem_openWorkspaceReplicaCondition</td></tr>
<tr><td></td><td>Name: Suitability Models<br/>ID: esri_CreateSAModelButton</td></tr>
<tr><td><span title="esri_DatabasePropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_DatabasePropertiesButton<br/>Condition: esri_projectItem_isValidAndOpenProjectCondition</td></tr>
<tr><td><span title="esri_DeleteItem"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Delete<br/>ID: esri_DeleteItem</td></tr>
<tr><td></td><td>Name: Disable Archiving<br/>ID: esri_DisableArchivingButton<br/>Condition: esri_projectItem_SelectedItemIsArchiveEnabledCondition</td></tr>
<tr><td></td><td>Name: Disable Attachments<br/>ID: esri_DisableAttachementsButton<br/>Condition: esri_projectItem_SelectedItemAttachmentsCondition</td></tr>
<tr><td></td><td>Name: Disable Editor Tracking<br/>ID: esri_DisableEditorTrackingButton<br/>Condition: esri_projectItem_SelectedItemIsEditorTrackingEnabledCondition</td></tr>
<tr><td><span title="esri_DomainsViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainsView16.png"></span></td><td>Name: Domains<br/>ID: esri_DomainsViewButton<br/>Condition: esri_projectItem_openDomainsCondition</td></tr>
<tr><td><span title="esri_EGDBRemoveButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Delete<br/>ID: esri_EGDBRemoveButton<br/>Condition: esri_projectItem_DefaultGDBSelectedCondition</td></tr>
<tr><td></td><td>Name: Table(s) To dBASE...<br/>ID: esri_EGDBTablesExportTodBASEButton<br/>Condition: esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition</td></tr>
<tr><td></td><td>Name: Table(s) To Geodatabase...<br/>ID: esri_EGDBTablesExportToGeodatabaseButton<br/>Condition: esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition</td></tr>
<tr><td></td><td>Name: Table(s) To Geodatabase...<br/>ID: esri_EGDBTablesExportToGeodatabaseButton<br/>Condition: esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition</td></tr>
<tr><td></td><td>Name: Enable Archiving<br/>ID: esri_EnableArchivingButton<br/>Condition: esri_projectItem_SelectedItemIsNotArchiveEnabledCondition</td></tr>
<tr><td></td><td>Name: Enable Attachments<br/>ID: esri_EnableAttachmentsButton<br/>Condition: esri_projectItem_SelectedItemAttachmentsCondition</td></tr>
<tr><td></td><td>Name: Enable Editor Tracking<br/>ID: esri_EnableEditorTrackingButton<br/>Condition: esri_projectItem_SelectedItemIsNotEditorTrackingEnabledCondition</td></tr>
<tr><td><span title="esri_EnableGeodatabaseButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseProperties16.png"></span></td><td>Name: Enable Enterprise Geodatabase<br/>ID: esri_EnableGeodatabaseButton<br/>Condition: esri_projectItem_databaseConnectionAndStandardLicenseCondition</td></tr>
<tr><td></td><td>Name: Add To New Projects<br/>ID: esri_favoriteItemAddToNewProjectsButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_favoriteItemAddToProjectButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td><td>Name: Add To Project<br/>ID: esri_favoriteItemAddToProjectButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: Add To New Projects<br/>ID: esri_favoriteItemRemoveFromNewProjectButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_FieldsViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView16.png"></span></td><td>Name: Fields<br/>ID: esri_FieldsViewButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_FileGDBPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_FileGDBPropertiesButton<br/>Condition: esri_projectItem_isValidAndOpenProjectCondition</td></tr>
<tr><td><span title="esri_folderConnectionAddButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FolderConnectionAdd32.png"></span></td><td>Name: Add Folder Connection<br/>ID: esri_folderConnectionAddButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_folderConnectionAddExistingButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FolderConnectionAdd32.png"></span></td><td>Name: Create Folder Connection<br/>ID: esri_folderConnectionAddExistingButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_folderConnectionMakeDefaultButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericHome_B_32.png"></span></td><td>Name: Make Default<br/>ID: esri_folderConnectionMakeDefaultButton<br/>Condition: esri_projectItem_DefaultFolderSelectedCondition</td></tr>
<tr><td><span title="esri_folderConnectionRemoveButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td><td>Name: Remove<br/>ID: esri_folderConnectionRemoveButton<br/>Condition: esri_projectItem_DefaultFolderSelectedCondition</td></tr>
<tr><td></td><td>Name: Add Notebook<br/>ID: esri_GDBAddExistingPythonNotebookButton</td></tr>
<tr><td><span title="esri_GDBAddParcelTypeButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td><td>Name: Add Parcel Type<br/>ID: esri_GDBAddParcelTypeButton<br/>Condition: esri_license_HasStandardLicenseCondition</td></tr>
<tr><td><span title="esri_GDBAlterDiagramTemplate"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Alter Diagram Template<br/>ID: esri_GDBAlterDiagramTemplate</td></tr>
<tr><td><span title="esri_GDBBuildNetworkDatasetButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/NetworkAnalystNetworkBuildWrench32.png"></span></td><td>Name: Build<br/>ID: esri_GDBBuildNetworkDatasetButton<br/>Condition: esri_project_isNetworkLicenseCondition</td></tr>
<tr><td><span title="esri_GDBCreateAddressLocatorButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericNewSparkleLarge16.png"></span></td><td>Name: Locator<br/>ID: esri_GDBCreateAddressLocatorButton<br/>Condition: esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition</td></tr>
<tr><td><span title="esri_GDBCreateCompositeAddressLocatorButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericNewSparkleLarge16.png"></span></td><td>Name: Composite Locator<br/>ID: esri_GDBCreateCompositeAddressLocatorButton<br/>Condition: esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition</td></tr>
<tr><td><span title="esri_GDBCreateDatabaseViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseFeatureClassEmpty16.png"></span></td><td>Name: View<br/>ID: esri_GDBCreateDatabaseViewButton<br/>Condition: esri_license_HasStandardLicenseCondition</td></tr>
<tr><td><span title="esri_GDBCreateFeatureClassButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseFeatureClassPolygon16.png"></span></td><td>Name: Feature Class<br/>ID: esri_GDBCreateFeatureClassButton<br/>Condition: esri_projectItem_IsOnlyLocalGDBorEnterpriseGDBWithStandardLicenseCondition</td></tr>
<tr><td><span title="esri_GDBCreateFeatureDatasetButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseFeatureDataset16.png"></span></td><td>Name: Feature Dataset<br/>ID: esri_GDBCreateFeatureDatasetButton<br/>Condition: esri_projectItem_IsOnlyLocalGDBorEnterpriseGDBWithStandardNotGDBConnectionLicenseCondition</td></tr>
<tr><td><span title="esri_GDBCreateMosaicDatasetButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseMosaicDataset16.png"></span></td><td>Name: Mosaic Dataset<br/>ID: esri_GDBCreateMosaicDatasetButton<br/>Condition: esri_license_HasStandardLicenseAndNotNonGDBItemCondition</td></tr>
<tr><td><span title="esri_GDBCreateNetworkDatasetButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseNetworkDataset32.png"></span></td><td>Name: Network Dataset<br/>ID: esri_GDBCreateNetworkDatasetButton<br/>Condition: esri_project_isNetworkLicenseCondition</td></tr>
<tr><td><span title="esri_GDBCreateNewFileGeodatabaseButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseNew32.png"></span></td><td>Name: File Geodatabase<br/>ID: esri_GDBCreateNewFileGeodatabaseButton</td></tr>
<tr><td><span title="esri_GDBCreateNewGeoPackageButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseNew32.png"></span></td><td>Name: GeoPackage<br/>ID: esri_GDBCreateNewGeoPackageButton</td></tr>
<tr><td></td><td>Name: LAS Dataset<br/>ID: esri_GDBCreateNewLasDatasetButton<br/>Condition: esri_project_canCreateAnalyst3DDatasetWithValidLicenseCondition</td></tr>
<tr><td><span title="esri_GDBCreateNewMobileGeodatabaseButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseNew32.png"></span></td><td>Name: Mobile Geodatabase<br/>ID: esri_GDBCreateNewMobileGeodatabaseButton</td></tr>
<tr><td></td><td>Name: New Notebook<br/>ID: esri_GDBCreateNewPythonNotebookButton</td></tr>
<tr><td></td><td>Name: Notebook<br/>ID: esri_GDBCreateNewPythonNotebookButtonInFolder</td></tr>
<tr><td><span title="esri_GDBCreateNewPythonToolboxButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolboxPythonNew16.png"></span></td><td>Name: Python Toolbox<br/>ID: esri_GDBCreateNewPythonToolboxButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_GDBCreateNewPythonToolboxButtonInFolder"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolboxPythonNew16.png"></span></td><td>Name: Python Toolbox<br/>ID: esri_GDBCreateNewPythonToolboxButtonInFolder</td></tr>
<tr><td><span title="esri_GDBCreateNewToolboxButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolboxNew32.png"></span></td><td>Name: Toolbox<br/>ID: esri_GDBCreateNewToolboxButton<br/>Condition: esri_projectItem_IsOnlyLocalGDBorEnterpriseGDBWithStandardLicenseCondition</td></tr>
<tr><td><span title="esri_GDBCreateNewToolboxButtonInFolder"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolboxNew32.png"></span></td><td>Name: Toolbox<br/>ID: esri_GDBCreateNewToolboxButtonInFolder<br/>Condition: esri_projectItem_IsOnlyLocalGDBorEnterpriseOrInFolderGDBWithStandardLicenseCondition</td></tr>
<tr><td></td><td>Name: Parcel Fabric<br/>ID: esri_GDBCreateParcelFabricButton<br/>Condition: esri_license_HasStandardLicenseAndNotNonGDBItemCondition</td></tr>
<tr><td><span title="esri_GDBCreateRasterDatasetButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseRasterGrid16.png"></span></td><td>Name: Raster Dataset<br/>ID: esri_GDBCreateRasterDatasetButton<br/>Condition: esri_projectItem_IsOnlyLocalGDBorEnterpriseGDBWithStandardNotGDBConnectionLicenseCondition</td></tr>
<tr><td><span title="esri_GDBCreateRelationshipClassButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseRelationship16.png"></span></td><td>Name: Relationship Class<br/>ID: esri_GDBCreateRelationshipClassButton<br/>Condition: esri_license_HasStandardLicenseAndNotNonGDBItemCondition</td></tr>
<tr><td><span title="esri_GDBCreateTableButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseTable16.png"></span></td><td>Name: Table<br/>ID: esri_GDBCreateTableButton<br/>Condition: esri_projectItem_IsOnlyLocalGDBorEnterpriseGDBWithStandardLicenseCondition</td></tr>
<tr><td><span title="esri_GDBCreateTopologyButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseTopology16.png"></span></td><td>Name: Topology<br/>ID: esri_GDBCreateTopologyButton<br/>Condition: esri_license_HasStandardLicenseAndNotNonGDBItemCondition</td></tr>
<tr><td><span title="esri_GDBDatabaseConnectionPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Connection Properties<br/>ID: esri_GDBDatabaseConnectionPropertiesButton</td></tr>
<tr><td><span title="esri_GDBDeleteDiagramTemplate"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Delete Diagram Template<br/>ID: esri_GDBDeleteDiagramTemplate</td></tr>
<tr><td></td><td>Name: Disable Parcel Topology<br/>ID: esri_GDBDisableParcelTopologyButton<br/>Condition: esri_projectItem_SelectedItemIsParcelTopologyEnabledCondition</td></tr>
<tr><td></td><td>Name: Enable Parcel Topology<br/>ID: esri_GDBEnableParcelTopologyButton<br/>Condition: esri_projectItem_SelectedItemIsParcelTopologyDisabledCondition</td></tr>
<tr><td></td><td>Name: Load Data<br/>ID: esri_GDBFeatureClassAndTableLoadDataButton</td></tr>
<tr><td></td><td>Name: Feature Class(es) To CAD...<br/>ID: esri_GDBFeatureClassesExportToCADButton<br/>Condition: esri_license_HasStandardLicenseAndNotNonGDBItemCondition</td></tr>
<tr><td></td><td>Name: Feature Class(es) To Geodatabase...<br/>ID: esri_GDBFeatureClassesExportToGeodatabaseButton<br/>Condition: esri_projectItem_isValidCondition</td></tr>
<tr><td></td><td>Name: Feature Class(es) To Shapefile(s)...<br/>ID: esri_GDBFeatureClassesExportToShapefileButton<br/>Condition: esri_projectItem_isValidCondition</td></tr>
<tr><td></td><td>Name: Feature Class(es) To XML Workspace Document...<br/>ID: esri_GDBFeatureClassesExportToXMLWorkspaceDocumentsButton<br/>Condition: esri_license_HasStandardLicenseAndNotNonGDBItemCondition</td></tr>
<tr><td></td><td>Name: Feature Class To Feature Class...<br/>ID: esri_GDBFeatureClassExportToFeatureClassButton<br/>Condition: esri_projectItem_isValidCondition</td></tr>
<tr><td></td><td>Name: Feature Class To Shapefile...<br/>ID: esri_GDBFeatureClassExportToShapefileButton<br/>Condition: esri_projectItem_isValidCondition</td></tr>
<tr><td><span title="esri_GDBGeoDatabaseConnectionPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseProperties16.png"></span></td><td>Name: Geodatabase Connection Properties<br/>ID: esri_GDBGeoDatabaseConnectionPropertiesButton<br/>Condition: esri_projectItem_geoDatabaseConnectionCondition</td></tr>
<tr><td></td><td>Name: Geodatabase To XML Workspace Document...<br/>ID: esri_GDBGeodatabaseExportToXMLWorkspaceDocumentsButton<br/>Condition: esri_license_HasStandardLicenseAndNotNonGDBItemCondition</td></tr>
<tr><td></td><td>Name: Feature Class<br/>ID: esri_GDBImportFeatureClassButton<br/>Condition: esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition</td></tr>
<tr><td></td><td>Name: Feature Class(es)<br/>ID: esri_GDBImportFeatureClassesButton<br/>Condition: esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition</td></tr>
<tr><td></td><td>Name: Table<br/>ID: esri_GDBImportTableButton<br/>Condition: esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition</td></tr>
<tr><td></td><td>Name: Table(s)<br/>ID: esri_GDBImportTablesButton<br/>Condition: esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition</td></tr>
<tr><td></td><td>Name: XML Workspace Document<br/>ID: esri_GDBImportXMLWorkspaceDocumentsButton<br/>Condition: esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition</td></tr>
<tr><td><span title="esri_GDBMakeDefaultButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericHome_B_32.png"></span></td><td>Name: Make Default<br/>ID: esri_GDBMakeDefaultButton<br/>Condition: esri_projectItem_geoDatabaseMakeDefaultCondition</td></tr>
<tr><td><span title="esri_GDBNewDiagramTemplate"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td><td>Name: Add Diagram Template<br/>ID: esri_GDBNewDiagramTemplate</td></tr>
<tr><td><span title="esri_GDBPasteSpecialToDatabase"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td><td>Name: Paste Special<br/>ID: esri_GDBPasteSpecialToDatabase</td></tr>
<tr><td><span title="esri_GDBPasteSpecialToFeatureDataset"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td><td>Name: Paste Special<br/>ID: esri_GDBPasteSpecialToFeatureDataset</td></tr>
<tr><td><span title="esri_GDBPasteSpecialToWorkspace"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td><td>Name: Paste Special<br/>ID: esri_GDBPasteSpecialToWorkspace</td></tr>
<tr><td><span title="esri_GDBPasteToDatabase"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td><td>Name: Paste<br/>ID: esri_GDBPasteToDatabase</td></tr>
<tr><td><span title="esri_GDBPasteToFeatureDataset"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td><td>Name: Paste<br/>ID: esri_GDBPasteToFeatureDataset</td></tr>
<tr><td><span title="esri_GDBPasteToFolder"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td><td>Name: Paste<br/>ID: esri_GDBPasteToFolder</td></tr>
<tr><td><span title="esri_GDBPasteToWorkspace"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td><td>Name: Paste<br/>ID: esri_GDBPasteToWorkspace</td></tr>
<tr><td></td><td>Name: Raster To XML Workspace Document...<br/>ID: esri_GDBRasterDatasetExportToXMLWorkspaceDocumentsButton</td></tr>
<tr><td><span title="esri_GDBRemoveButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td><td>Name: Remove<br/>ID: esri_GDBRemoveButton<br/>Condition: esri_projectItem_DefaultGDBIsNotSelectedCondition</td></tr>
<tr><td><span title="esri_GDBRemoveParcelTypeButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Remove Parcel Type<br/>ID: esri_GDBRemoveParcelTypeButton<br/>Condition: esri_license_HasStandardLicenseCondition</td></tr>
<tr><td></td><td>Name: Shapefile(s) To CAD...<br/>ID: esri_GDBShapeExportToCADButton</td></tr>
<tr><td><span title="esri_GDBShapeFileButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ShapefileEmpty32.png"></span></td><td>Name: Shapefile<br/>ID: esri_GDBShapeFileButton</td></tr>
<tr><td></td><td>Name: Table To dBASE...<br/>ID: esri_GDBTableExportTodBASEButton</td></tr>
<tr><td></td><td>Name: Table To Ellipse Feature Class...<br/>ID: esri_GDBTableExportToEllipseFeatureClassButton</td></tr>
<tr><td></td><td>Name: Table To Line Feature Class...<br/>ID: esri_GDBTableExportToLineFeatureClassButton</td></tr>
<tr><td></td><td>Name: Table To Point Feature Class...<br/>ID: esri_GDBTableExportToPointFeatureClassButton</td></tr>
<tr><td></td><td>Name: Table To Table...<br/>ID: esri_GDBTableExportToTableButton</td></tr>
<tr><td></td><td>Name: Table To XML Workspace Document...<br/>ID: esri_GDBTableExportToXMLWorkspaceDocumentsButton<br/>Condition: esri_projectItem_StandardLicenseAndTableRegisteredCondition</td></tr>
<tr><td></td><td>Name: Table(s) To dBASE...<br/>ID: esri_GDBTablesExportTodBASEButton<br/>Condition: esri_projectItem_isValidCondition</td></tr>
<tr><td></td><td>Name: Table(s) To Geodatabase...<br/>ID: esri_GDBTablesExportToGeodatabaseButton<br/>Condition: esri_projectItem_isValidCondition</td></tr>
<tr><td></td><td>Name: Table(s) To Geodatabase...<br/>ID: esri_GDBTablesExportToGeodatabaseButton<br/>Condition: esri_projectItem_isValidCondition</td></tr>
<tr><td><span title="esri_geodatabase_addFolderConnectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FolderConnectionAdd32.png"></span></td><td>Name: Add Folder<br/>ID: esri_geodatabase_addFolderConnectionButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_geodatabase_addFolderConnectionToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FolderConnectionAddFavorites32.png"></span></td><td>Name: Add Folder<br/>ID: esri_geodatabase_addFolderConnectionToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_geodatabase_addLocatorButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocatorAdd32.png"></span></td><td>Name: Add Locator<br/>ID: esri_geodatabase_addLocatorButton<br/>Condition: esri_mapping_locateProvidersReadyToUseNoMap</td></tr>
<tr><td><span title="esri_geodatabase_addStyleToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FilesFavoriteStylXFile32.png"></span></td><td>Name: Add Style<br/>ID: esri_geodatabase_addStyleToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: Add Toolbox<br/>ID: esri_geodatabase_addToolboxToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_geodatabase_databaseConnectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseConnectionNew32.png"></span></td><td>Name: New Database Connection<br/>ID: esri_geodatabase_databaseConnectionButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_geodatabase_databaseConnectionButton_contextMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseConnectionNew32.png"></span></td><td>Name: New Database Connection<br/>ID: esri_geodatabase_databaseConnectionButton_contextMenu<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_geodatabase_databaseConnectionToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseConnectionNew32.png"></span></td><td>Name: New Database Connection<br/>ID: esri_geodatabase_databaseConnectionToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_geodatabase_existingGeoDatabaseButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseAdd32.png"></span></td><td>Name: Add Database<br/>ID: esri_geodatabase_existingGeoDatabaseButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_geodatabase_existingGeoDatabaseToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseAddFavorites32.png"></span></td><td>Name: Add Database<br/>ID: esri_geodatabase_existingGeoDatabaseToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_geodatabase_newGeoDatabaseButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseNew32.png"></span></td><td>Name: New File Geodatabase<br/>ID: esri_geodatabase_newGeoDatabaseButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_geodatabase_newGeoDatabaseButton_contextMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseNew32.png"></span></td><td>Name: New File Geodatabase<br/>ID: esri_geodatabase_newGeoDatabaseButton_contextMenu<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_geodatabase_newGeoDatabaseToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseNew32.png"></span></td><td>Name: New File Geodatabase<br/>ID: esri_geodatabase_newGeoDatabaseToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_geodatabase_newGeoPackageButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseNew32.png"></span></td><td>Name: New GeoPackage<br/>ID: esri_geodatabase_newGeoPackageButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_geodatabase_newMobileGeoDatabaseButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseNew32.png"></span></td><td>Name: New Mobile Geodatabase<br/>ID: esri_geodatabase_newMobileGeoDatabaseButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_geodatabase_newMobileGeoDatabaseButton_contextMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseNew32.png"></span></td><td>Name: New Mobile Geodatabase<br/>ID: esri_geodatabase_newMobileGeoDatabaseButton_contextMenu<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_geodatabase_newOLEDBConnectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseConnectionNew32.png"></span></td><td>Name: New OLE DB Connection<br/>ID: esri_geodatabase_newOLEDBConnectionButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_geodatabase_newOLEDBConnectionToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseConnectionNew32.png"></span></td><td>Name: New OLE DB Connection<br/>ID: esri_geodatabase_newOLEDBConnectionToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_geodatabase_newStyleToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylxFileNew32.png"></span></td><td>Name: New Style<br/>ID: esri_geodatabase_newStyleToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_geodatabase_newToolboxToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolboxNew32.png"></span></td><td>Name: New Toolbox<br/>ID: esri_geodatabase_newToolboxToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_geodatabase_refreshLocatorsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRefresh16.png"></span></td><td>Name: Refresh Locators<br/>ID: esri_geodatabase_refreshLocatorsButton<br/>Condition: esri_mapping_locateProvidersReadyToUseNoMap</td></tr>
<tr><td></td><td>Name: Manage Replicas<br/>ID: esri_geodatabase_ReplicasViewButton<br/>Condition: esri_projectItem_openWorkspaceReplicaCondition</td></tr>
<tr><td></td><td>Name: Add To Project<br/>ID: esri_geoprocessing_addPortalPackageToProject</td></tr>
<tr><td></td><td>Name: Open tool<br/>ID: esri_geoprocessing_openSubTool</td></tr>
<tr><td><span title="esri_itemInfoAddPackageToProjectButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td><td>Name: Add To Project<br/>ID: esri_itemInfoAddPackageToProjectButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_itemInfoAddToProjectButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td><td>Name: Add To Project<br/>ID: esri_itemInfoAddToProjectButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_layoutItemPAGXImportOpenButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td><td>Name: Add And Open<br/>ID: esri_layoutItemPAGXImportOpenButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: New Notebook<br/>ID: esri_layouts_AddNotebook</td></tr>
<tr><td><span title="esri_locatorsConnectionRemoveButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td><td>Name: Remove<br/>ID: esri_locatorsConnectionRemoveButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_mapItemMAPXImportOpenButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td><td>Name: Add And Open<br/>ID: esri_mapItemMAPXImportOpenButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_mapItemMxdImportOpenButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td><td>Name: Import And Open<br/>ID: esri_mapItemMxdImportOpenButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_mapping_AddExistingServerConnectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerGenericAdd32.png"></span></td><td>Name: Add Server<br/>ID: esri_mapping_AddExistingServerConnectionButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: Add Server<br/>ID: esri_mapping_AddExistingServerConnectionToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: Add Statistical Data Collection<br/>ID: esri_mapping_AddExistingStatisticalDataCollectionToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_mapping_AddOnlineStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td><td>Name: Add To Project<br/>ID: esri_mapping_AddOnlineStyleButton</td></tr>
<tr><td><span title="esri_mapping_AGSConnectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerArcGISNew32.png"></span></td><td>Name: New ArcGIS Server<br/>ID: esri_mapping_AGSConnectionButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_mapping_AGSConnectionToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerArcGISNew32.png"></span></td><td>Name: New ArcGIS Server<br/>ID: esri_mapping_AGSConnectionToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_mapping_annotationFeatureClassProperties"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnnotationFeatureClassProperties16.png"></span></td><td>Name: Annotation Feature Class Properties<br/>ID: esri_mapping_annotationFeatureClassProperties<br/>Condition: esri_project_annotationFeatureClassSelectedCondition</td></tr>
<tr><td></td><td>Name: Locator Properties<br/>ID: esri_mapping_compositeLocatorProperties</td></tr>
<tr><td></td><td>Name: Dimension Feature Class Properties<br/>ID: esri_mapping_dimensionFeatureClassProperties<br/>Condition: esri_project_dimensionFeatureClassSelectedCondition</td></tr>
<tr><td></td><td>Name: Locator Properties<br/>ID: esri_mapping_LocatorEagleProperties</td></tr>
<tr><td></td><td>Name: Locator Properties<br/>ID: esri_mapping_locatorFileLocatorProperties</td></tr>
<tr><td></td><td>Name: Locator Properties<br/>ID: esri_mapping_LocatorProperties</td></tr>
<tr><td></td><td>Name: New OGC API Server<br/>ID: esri_mapping_OGCAPIConnectionButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: New OGC API Server<br/>ID: esri_mapping_OGCAPIConnectionToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: Locator Properties<br/>ID: esri_mapping_portalLocatorProperties<br/>Condition: esri_geodatabase_dummyConditionWhichIsAlwaysFalse</td></tr>
<tr><td></td><td>Name: Locator Properties<br/>ID: esri_mapping_serverLocatorProperties<br/>Condition: esri_geodatabase_dummyConditionWhichIsAlwaysFalse</td></tr>
<tr><td><span title="esri_mapping_WCSConnectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWCSNew32.png"></span></td><td>Name: New WCS Server<br/>ID: esri_mapping_WCSConnectionButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_mapping_WCSConnectionToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWCSNew32.png"></span></td><td>Name: New WCS Server<br/>ID: esri_mapping_WCSConnectionToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_mapping_WFSConnectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWFSNew32.png"></span></td><td>Name: New WFS Server<br/>ID: esri_mapping_WFSConnectionButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_mapping_WFSConnectionToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWFSNew32.png"></span></td><td>Name: New WFS Server<br/>ID: esri_mapping_WFSConnectionToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_mapping_WMSConnectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWMSNew32.png"></span></td><td>Name: New WMS Server<br/>ID: esri_mapping_WMSConnectionButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_mapping_WMSConnectionToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWMSNew32.png"></span></td><td>Name: New WMS Server<br/>ID: esri_mapping_WMSConnectionToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_mapping_WMTSConnectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWMTSNew32.png"></span></td><td>Name: New WMTS Server<br/>ID: esri_mapping_WMTSConnectionButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_mapping_WMTSConnectionToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWMTSNew32.png"></span></td><td>Name: New WMTS Server<br/>ID: esri_mapping_WMTSConnectionToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: Locator Properties<br/>ID: esri_mapping_xyLocatorProperties<br/>Condition: esri_geodatabase_dummyConditionWhichIsAlwaysFalse</td></tr>
<tr><td><span title="esri_notebookDownloadButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDownloadOpen16.png"></span></td><td>Name: Download<br/>ID: esri_notebookDownloadButton</td></tr>
<tr><td></td><td>Name: Open Notebook<br/>ID: esri_notebookOpenButton</td></tr>
<tr><td><span title="esri_OLEDBDatabaseConnectionPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Connection Properties<br/>ID: esri_OLEDBDatabaseConnectionPropertiesButton</td></tr>
<tr><td><span title="esri_packageItemUnpackOpenButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td><td>Name: Add And Open<br/>ID: esri_packageItemUnpackOpenButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: Privileges...<br/>ID: esri_PrivilegesButton<br/>Condition: esri_projectItem_StandardLicenseAndTableRegisteredCondition</td></tr>
<tr><td><span title="esri_projectAddParcelType"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td><td>Name: Add Parcel Type<br/>ID: esri_projectAddParcelType<br/>Condition: esri_mapping_openProjectState</td></tr>
<tr><td><span title="esri_projectItemAddAGSConnection"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerArcGISNew16.png"></span></td><td>Name: New ArcGIS Server Connection<br/>ID: esri_projectItemAddAGSConnection<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_projectItemAddAGSConnectionToFavorites"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerArcGISNew16.png"></span></td><td>Name: New ArcGIS Server Connection<br/>ID: esri_projectItemAddAGSConnectionToFavorites<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: Add Cloud Storage Connection<br/>ID: esri_projectItemAddExistingACSConnection<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_projectItemAddExistingServerConnection"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerGenericAdd16.png"></span></td><td>Name: Add Server<br/>ID: esri_projectItemAddExistingServerConnection<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_projectItemAddExistingServerConnectionToFavorites"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerGenericAdd16.png"></span></td><td>Name: Add Server<br/>ID: esri_projectItemAddExistingServerConnectionToFavorites<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: Add Statistical Data Collection<br/>ID: esri_projectItemAddExistingStatisticalDataCollection<br/>Condition: esri_license_hasBusinessAnalystLicenseAndOpenMapProjectCondition</td></tr>
<tr><td></td><td>Name: New Cloud Storage Connection<br/>ID: esri_projectItemAddNewACSConnection<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: New BIM Cloud Connection<br/>ID: esri_projectItemAddNewBIMConnection<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: New OGC API Server Connection<br/>ID: esri_projectItemAddOGCAPIConnection<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_projectItemAddToProjectButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td><td>Name: Add To Project<br/>ID: esri_projectItemAddToProjectButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_projectItemAddWCSConnection"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWCSNew16.png"></span></td><td>Name: New WCS Server Connection<br/>ID: esri_projectItemAddWCSConnection<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_projectItemAddWFSConnection"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWFSNew16.png"></span></td><td>Name: New WFS Server Connection<br/>ID: esri_projectItemAddWFSConnection<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_projectItemAddWMSConnection"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWMSNew16.png"></span></td><td>Name: New WMS Server Connection<br/>ID: esri_projectItemAddWMSConnection<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_projectItemAddWMTSConnection"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWMTSNew16.png"></span></td><td>Name: New WMTS Server Connection<br/>ID: esri_projectItemAddWMTSConnection<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: New Statistical Data Collection<br/>ID: esri_projectItemCreateStatisticalDataCollectionButton<br/>Condition: esri_license_hasBusinessAnalystLicenseAndOpenMapProjectCondition</td></tr>
<tr><td><span title="esri_projectItemEditMetadata"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericPencil32.png"></span></td><td>Name: Edit Metadata<br/>ID: esri_projectItemEditMetadata</td></tr>
<tr><td><span title="esri_projectItemHuffModelItemRemove"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td><td>Name: Remove<br/>ID: esri_projectItemHuffModelItemRemove<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_projectItemPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_projectItemPropertiesButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_projectItemSDCXItemRemove"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td><td>Name: Remove<br/>ID: esri_projectItemSDCXItemRemove<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_projectItemSegmentationProfileItemRemove"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td><td>Name: Remove<br/>ID: esri_projectItemSegmentationProfileItemRemove<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_projectItemSegmentationTargetGroupItemRemove"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td><td>Name: Remove<br/>ID: esri_projectItemSegmentationTargetGroupItemRemove<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_projectItemServerConnectionRemove"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td><td>Name: Remove<br/>ID: esri_projectItemServerConnectionRemove<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_projectItemStatisticalDataCollectionRemove"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td><td>Name: Remove<br/>ID: esri_projectItemStatisticalDataCollectionRemove<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_projectItemViewMetadata"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MetadataDocument32.png"></span></td><td>Name: View Metadata<br/>ID: esri_projectItemViewMetadata</td></tr>
<tr><td></td><td>Name: Register As Versioned...<br/>ID: esri_RegisterAsVersionedButton<br/>Condition: esri_projectItem_SelectedItemIsNotVersionedCondition</td></tr>
<tr><td></td><td>Name: Register with Geodatabase<br/>ID: esri_RegisterWithGdbButton<br/>Condition: esri_projectItem_isNotRegisteredWithGDBCondition</td></tr>
<tr><td><span title="esri_removeFavoriteButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FavoriteStarRemove16.png"></span></td><td>Name: Remove<br/>ID: esri_removeFavoriteButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_RenameItem"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericPencil32.png"></span></td><td>Name: Rename<br/>ID: esri_RenameItem<br/>Condition: esri_button_RenameCondition</td></tr>
<tr><td></td><td>Name: Manage Replicas<br/>ID: esri_ReplicasViewButton<br/>Condition: esri_projectItem_openWorkspaceReplicaCondition</td></tr>
<tr><td><span title="esri_reportItemRPTXImportOpenButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td><td>Name: Add And Open<br/>ID: esri_reportItemRPTXImportOpenButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: LRS Hierarchy<br/>ID: esri_showLRSHierarchyButton</td></tr>
<tr><td><span title="esri_SqlitePropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_SqlitePropertiesButton<br/>Condition: esri_projectItem_DefaultGDBSelectedCondition</td></tr>
<tr><td><span title="esri_SubtypesViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSubtypesView16.png"></span></td><td>Name: Subtypes<br/>ID: esri_SubtypesViewButton<br/>Condition: esri_projectItem_openSubtypesCondition</td></tr>
<tr><td></td><td>Name: Synchronize Changes<br/>ID: esri_SynchronizeReplicasButton<br/>Condition: esri_projectItem_openWorkspaceReplicaCondition</td></tr>
<tr><td><span title="esri_taskItemTaskImportOpenButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td><td>Name: Add And Open<br/>ID: esri_taskItemTaskImportOpenButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: Uncompress<br/>ID: esri_UncompressFileGdbButton<br/>Condition: esri_projectItem_isValidCondition</td></tr>
<tr><td></td><td>Name: Uncompress<br/>ID: esri_UncompressFileGdbItemButton<br/>Condition: esri_projectItem_SelectedItemIsCompressedCondition</td></tr>
<tr><td></td><td>Name: Unregister As Versioned<br/>ID: esri_UnregisterAsVersionedButton<br/>Condition: esri_projectItem_SelectedItemIsVersionedCondition</td></tr>
<tr><td></td><td>Name: Validate<br/>ID: esri_ValidateTopologyButton</td></tr>
<tr><td><span title="esri_VersionsViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/VersionManager16.png"></span></td><td>Name: Versions<br/>ID: esri_VersionsViewButton<br/>Condition: esri_projectItem_openVersionsCondition</td></tr>
<tr><td><span title="esri_webMapItemAddToProjectButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td><td>Name: Add And Open<br/>ID: esri_webMapItemAddToProjectButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_WorkspaceDomainsViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainsView32.png"></span></td><td>Name: Domains<br/>ID: esri_WorkspaceDomainsViewButton<br/>Condition: esri_projectItem_openWorkspaceDomainsCondition</td></tr>
</table>

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No comboBox declared.</p>
<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No checkBox declared.</p>
<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No customControl declared.</p>
<h3><a id="dynamicmenu">dynamicMenu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Synchronize<br/>ID: esri_bimCloud_syncDataMenu</td></tr>
<tr><td>Name: Add or Remove New Projects<br/>ID: esri_favoritesGeodatabasePropertyMenu</td></tr>
<tr><td>Name: Add or Remove New Projects<br/>ID: esri_favoritesItemPersistDynamicMenu</td></tr>
<tr><td>Name: Delete<br/>ID: esri_projectItemDeleteDynamicMenu</td></tr>
<tr><td>Name: Locators Menu<br/>ID: esri_projectItemLocatorsMenu</td></tr>
<tr><td>Name: Attribute Rules View<br/>ID: esri_projectItemOpenDesignViewAttributeRulesMenu</td></tr>
<tr><td>Name: Contingent Values View<br/>ID: esri_projectItemOpenDesignViewContingentValueMenu</td></tr>
<tr><td>Name: Domains View<br/>ID: esri_projectItemOpenDesignViewDomainsMenu</td></tr>
<tr><td>Name: Fields View<br/>ID: esri_projectItemOpenDesignViewFieldsMenu</td></tr>
<tr><td>Name: Design Views<br/>ID: esri_projectItemOpenDesignViewMenu</td></tr>
<tr><td>Name: Subtypes View<br/>ID: esri_projectItemOpenDesignViewSubtypesMenu</td></tr>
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
<p>No categories declared.</p>
<h2><a id="conditions">conditions</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_button_RenameCondition</td></tr>
<tr><td>ID: esri_Databases</td></tr>
<tr><td>ID: esri_favoriteItem_isAddedToNewProjectsCondition</td></tr>
<tr><td>ID: esri_Folders</td></tr>
<tr><td>ID: esri_geodatabase_dummyConditionWhichIsAlwaysFalse</td></tr>
<tr><td>Name: License level is standard or higher and the item is not a non-GDB<br/>ID: esri_license_HasStandardLicenseAndNotNonGDBItemCondition</td></tr>
<tr><td>Name: License level is standard or higher<br/>ID: esri_license_HasStandardLicenseCondition</td></tr>
<tr><td>ID: esri_parcel_SelectedSupportParcelTopologyRulesCondition</td></tr>
<tr><td>ID: esri_project_canCreateAnalyst3DDatasetWithValidLicenseCondition</td></tr>
<tr><td>ID: esri_project_canPasteFileGDBCondition</td></tr>
<tr><td>ID: esri_project_canPasteToDatabaseCondition</td></tr>
<tr><td>ID: esri_project_canPasteToFeatureDatasetCondition</td></tr>
<tr><td>ID: esri_project_canPasteToFolderCondition</td></tr>
<tr><td>ID: esri_project_databaseConnectionCondition</td></tr>
<tr><td>ID: esri_project_featureClassSelectedCondition</td></tr>
<tr><td>ID: esri_project_isNetworkLicenseCondition</td></tr>
<tr><td>ID: esri_project_mapSelectedCondition</td></tr>
<tr><td>ID: esri_project_rasterSelectedCondition</td></tr>
<tr><td>Name: Coming soon<br/>ID: esri_project_setButtonCondition</td></tr>
<tr><td>ID: esri_projectItem_canAddGlobalIDCondition</td></tr>
<tr><td>ID: esri_projectItem_databaseConnectionAndStandardLicenseCondition</td></tr>
<tr><td>ID: esri_projectItem_databaseConnectionCondition</td></tr>
<tr><td>ID: esri_projectItem_DatabaseViewSelectedCondition</td></tr>
<tr><td>ID: esri_projectItem_DefaultFolderSelectedCondition</td></tr>
<tr><td>ID: esri_projectItem_DefaultGDBIsNotSelectedCondition</td></tr>
<tr><td>ID: esri_projectItem_DefaultGDBSelectedCondition</td></tr>
<tr><td>ID: esri_projectItem_EnterpriseGeodatabaseAndStandardLicenseCondition</td></tr>
<tr><td>ID: esri_projectItem_EnterpriseGeodatabaseCondition</td></tr>
<tr><td>ID: esri_projectItem_gdbMosaicDatasetCondition</td></tr>
<tr><td>ID: esri_projectItem_geoDatabaseCondition</td></tr>
<tr><td>ID: esri_projectItem_geoDatabaseConnectionCondition</td></tr>
<tr><td>ID: esri_projectItem_geoDatabaseMakeDefaultCondition</td></tr>
<tr><td>Name: Project item is a local geodatabase or, if the license level is standard or higher, an enterprise geodatabase<br/>ID: esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition</td></tr>
<tr><td>Name: Project item is a local geodatabase or, if the license level is standard or higher, an enterprise geodatabase<br/>ID: esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition</td></tr>
<tr><td>ID: esri_projectItem_isNotRegisteredWithGDBCondition</td></tr>
<tr><td>Name: Project item is a local geodatabase or, if the license level is standard or higher, an enterprise geodatabase<br/>ID: esri_projectItem_IsOnlyLocalGDBorEnterpriseGDBWithStandardLicenseCondition</td></tr>
<tr><td>Name: Project item is a local geodatabase or, if the license level is standard or higher, an enterprise geodatabase<br/>ID: esri_projectItem_IsOnlyLocalGDBorEnterpriseGDBWithStandardNotGDBConnectionLicenseCondition</td></tr>
<tr><td>Name: Project item is a local geodatabase or, if the license level is standard or higher, an enterprise geodatabase<br/>ID: esri_projectItem_IsOnlyLocalGDBorEnterpriseOrInFolderGDBWithStandardLicenseCondition</td></tr>
<tr><td>ID: esri_projectItem_isValidAndOpenProjectCondition</td></tr>
<tr><td>Name: Project item is valid<br/>ID: esri_projectItem_isValidCondition</td></tr>
<tr><td>ID: esri_projectItem_managedMosaicDatasetCondition</td></tr>
<tr><td>ID: esri_projectItem_mosaicDatasetHasColorBalancingCondition</td></tr>
<tr><td>ID: esri_projectItem_mosaicDatasetHasLogCondition</td></tr>
<tr><td>ID: esri_projectItem_mosaicDatasetHasSeamLineCondition</td></tr>
<tr><td>ID: esri_projectItem_mosaicDatasetHasStereoModelCondition</td></tr>
<tr><td>ID: esri_projectItem_openDomainsCondition</td></tr>
<tr><td>ID: esri_projectItem_openSubtypesCondition</td></tr>
<tr><td>ID: esri_projectItem_openVersionsCondition</td></tr>
<tr><td>ID: esri_projectItem_openWorkspaceDomainsCondition</td></tr>
<tr><td>ID: esri_projectItem_openWorkspaceReplicaCondition</td></tr>
<tr><td>ID: esri_projectItem_SelectedDoesNotAllowEditorTrackingCondition</td></tr>
<tr><td>ID: esri_projectItem_SelectedIsAttributedRelationshipCondition</td></tr>
<tr><td>ID: esri_projectItem_SelectedItemAttachmentsCondition</td></tr>
<tr><td>ID: esri_projectItem_SelectedItemIsArchiveEnabledCondition</td></tr>
<tr><td>ID: esri_projectItem_SelectedItemIsCompressedCondition</td></tr>
<tr><td>ID: esri_projectItem_SelectedItemIsEditorTrackingEnabledCondition</td></tr>
<tr><td>ID: esri_projectItem_SelectedItemIsLasDatasetCondition</td></tr>
<tr><td>ID: esri_projectItem_SelectedItemIsNotArchiveEnabledCondition</td></tr>
<tr><td>ID: esri_projectItem_SelectedItemIsNotCompressedCondition</td></tr>
<tr><td>ID: esri_projectItem_SelectedItemIsNotEditorTrackingEnabledCondition</td></tr>
<tr><td>ID: esri_projectItem_SelectedItemIsNotVersionedCondition</td></tr>
<tr><td>ID: esri_projectItem_SelectedItemIsNotVersionedOrArchivedCondition</td></tr>
<tr><td>ID: esri_projectItem_SelectedItemIsParcelTopologyDisabledCondition</td></tr>
<tr><td>ID: esri_projectItem_SelectedItemIsParcelTopologyEnabledCondition</td></tr>
<tr><td>ID: esri_projectItem_SelectedItemIsVersionedCondition</td></tr>
<tr><td>ID: esri_projectItem_StandardLicenseAndTableRegisteredCondition</td></tr>
<tr><td>ID: esri_replica_SelectedIsNotCheckoutCondition</td></tr>
</table>

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Create Feature Class<br/>ID: esri_geodatabase_createFeatureClassDockPane</td></tr>
<tr><td>Name: Create Table<br/>ID: esri_geodatabase_createTableDockPane</td></tr>
<tr><td>Name: Manage Replicas<br/>ID: esri_geodatabase_ManageReplicasDockPane</td></tr>
</table>

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_layerTemplateGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_LPK_File_Schema32.png"></span></td><td>Name: Gallery<br/>ID: esri_layerTemplateGallery<br/>Condition: esri_mapping_mapPane</td></tr>
</table>

<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Create<br/>ID: esri_core_Folders_Group</td></tr>
<tr><td></td><td>Name: Project<br/>ID: esri_core_Folders_Project</td></tr>
<tr><td></td><td>Name: Create<br/>ID: esri_database_Create_Group</td></tr>
<tr><td></td><td>Name: Project<br/>ID: esri_database_New</td></tr>
<tr><td></td><td>Name: Replica<br/>ID: esri_database_Replica_Group</td></tr>
<tr><td><span title="esri_project_layerTemplate"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_LPK_File_Schema16.png"></span></td><td>Name: Layer Templates<br/>ID: esri_project_layerTemplate<br/>Condition: esri_mapping_mapOrDesignViewOrAviationOrDRPanes</td></tr>
</table>

<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: General<br/>ID: esri_catalog_agsConnection_general_propertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_catalog_databasePropertiesPropertyPage</td></tr>
<tr><td>Name: Definition<br/>ID: esri_catalog_featureClassDefinitionPropertyPage<br/>Condition: esri_projectItem_DatabaseViewSelectedCondition</td></tr>
<tr><td>Name: Definition<br/>ID: esri_catalog_featureClassDefinitionPropertyPage<br/>Condition: esri_projectItem_DatabaseViewSelectedCondition</td></tr>
<tr><td>Name: Definition<br/>ID: esri_catalog_featureClassDefinitionPropertyPage<br/>Condition: esri_projectItem_DatabaseViewSelectedCondition</td></tr>
<tr><td>Name: Editor Tracking<br/>ID: esri_catalog_featureClassEditorTrackingPropertyPage<br/>Condition: esri_projectItem_SelectedTableIsRegisteredWithGDB</td></tr>
<tr><td>Name: Editor Tracking<br/>ID: esri_catalog_featureClassEditorTrackingPropertyPage<br/>Condition: esri_projectItem_SelectedDoesNotAllowEditorTrackingCondition</td></tr>
<tr><td>Name: Indexes<br/>ID: esri_catalog_featureClassIndexPropertyPage</td></tr>
<tr><td>Name: Indexes<br/>ID: esri_catalog_featureClassIndexPropertyPage</td></tr>
<tr><td>Name: Relationships<br/>ID: esri_catalog_featureClassRelationshipsPropertyPage<br/>Condition: esri_projectItem_SelectedTableIsRegisteredWithGDB</td></tr>
<tr><td>Name: Source<br/>ID: esri_catalog_featureClassSourcePropertyPage</td></tr>
<tr><td>Name: Source<br/>ID: esri_catalog_featureClassSourcePropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_catalog_featureDatasetGeneralPropertyPage</td></tr>
<tr><td>Name: Directions<br/>ID: esri_catalog_networkDatasetDirectionsSettingsPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_catalog_networkDatasetGeneralPropertyPage</td></tr>
<tr><td>Name: Source Settings<br/>ID: esri_catalog_networkDatasetSourceSettingsPropertyPage</td></tr>
<tr><td>Name: Traffic<br/>ID: esri_catalog_networkDatasetTrafficSettingsPropertyPage</td></tr>
<tr><td>Name: Travel Attributes<br/>ID: esri_catalog_networkDatasetTravelAttributesPropertyPage</td></tr>
<tr><td>Name: Network Diagrams<br/>ID: esri_catalog_NetworkDiagramsPropertyPage</td></tr>
<tr><td>Name: Network Diagrams<br/>ID: esri_catalog_NetworkDiagramsPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_catalog_ogcConnection_general_propertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_catalog_parcelDatasetGeneralPropertyPage</td></tr>
<tr><td>Name: Feature Class<br/>ID: esri_catalog_parcelFeatureClassesPropertyPage</td></tr>
<tr><td>Name: Parcel Rules<br/>ID: esri_catalog_parcelRulesPropertyPage<br/>Condition: esri_parcel_SelectedSupportParcelTopologyRulesCondition</td></tr>
<tr><td>Name: Editor Tracking<br/>ID: esri_catalog_relationshipClassEditorTrackingPropertyPage<br/>Condition: esri_projectItem_SelectedIsAttributedRelationshipCondition</td></tr>
<tr><td>Name: General<br/>ID: esri_catalog_relationshipClassGeneralPropertyPage</td></tr>
<tr><td>Name: Rules<br/>ID: esri_catalog_relationshipClassRulesPropertyPage</td></tr>
<tr><td>Name: Advanced<br/>ID: esri_catalog_ReplicaAdvancedPropertyPage<br/>Condition: esri_replica_SelectedIsNotCheckoutCondition</td></tr>
<tr><td>Name: Description<br/>ID: esri_catalog_ReplicaDescriptionPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_catalog_ReplicaGeneralPropertyPage</td></tr>
<tr><td>Name: Replica Log<br/>ID: esri_catalog_ReplicaLogPropertyPage<br/>Condition: esri_replica_SelectedIsNotCheckoutCondition</td></tr>
<tr><td>Name: Indexes<br/>ID: esri_catalog_tableIndexPropertyPage</td></tr>
<tr><td>Name: Indexes<br/>ID: esri_catalog_tableIndexPropertyPage</td></tr>
<tr><td>Name: Relationships<br/>ID: esri_catalog_tableRelationshipsPropertyPage</td></tr>
<tr><td>Name: Relationships<br/>ID: esri_catalog_tableRelationshipsPropertyPage</td></tr>
<tr><td>Name: Source<br/>ID: esri_catalog_tableSourcePropertyPage</td></tr>
<tr><td>Name: Source<br/>ID: esri_catalog_tableSourcePropertyPage</td></tr>
<tr><td>Name: Errors<br/>ID: esri_catalog_topologyErrorsPropertyPage</td></tr>
<tr><td>Name: Feature Class<br/>ID: esri_catalog_topologyFeatureClassesPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_catalog_topologyGeneralPropertyPage</td></tr>
<tr><td>Name: Rules<br/>ID: esri_catalog_topologyRulesPropertyPage</td></tr>
<tr><td>Name: Network Attributes<br/>ID: esri_catalog_traceNetworkAttributesPropertyPage</td></tr>
<tr><td>Name: Trace Network<br/>ID: esri_catalog_traceNetworkPropertyPage</td></tr>
<tr><td>Name: Network Topology<br/>ID: esri_catalog_traceNetworkTopologyPropertyPage</td></tr>
<tr><td>Name: Network Properties<br/>ID: esri_catalog_utilityNetworkPropertyPage</td></tr>
</table>

<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: ArcGIS Server Connection File<br/>ID: agsServerConnectionFileTypeMenu</td></tr>
<tr><td></td><td>Name: Cloud Storage Folder<br/>ID: arcgisCloudStorageFolderMenu</td></tr>
<tr><td></td><td>Name: Table<br/>ID: bigDataFileItemMenu</td></tr>
<tr><td></td><td>Name: Table<br/>ID: bigDataItemMenu</td></tr>
<tr><td></td><td>Name: Default<br/>ID: bimCloud_connectionMenu</td></tr>
<tr><td></td><td>Name: Default<br/>ID: bimCloud_connectionProjectMenu</td></tr>
<tr><td></td><td>Name: Default<br/>ID: bimCloud_containerMenu</td></tr>
<tr><td></td><td>Name: Default<br/>ID: bimCloud_folderMenu</td></tr>
<tr><td></td><td>Name: BIM Cloud Item<br/>ID: bimCloud_itemMenu</td></tr>
<tr><td></td><td>Name: Default<br/>ID: bimCloud_projectMenu</td></tr>
<tr><td></td><td>Name: BIMFile<br/>ID: bimFileDatasetItemTypeMenu</td></tr>
<tr><td></td><td>Name: BIMFile<br/>ID: bimFileFeatureClassItemTypeMenu</td></tr>
<tr><td></td><td>Name: BIMFile<br/>ID: bimFileWorkspaceItemTypeMenu</td></tr>
<tr><td><span title="BusinessAnalystContainerAddSubMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td><td>Name: Add<br/>ID: BusinessAnalystContainerAddSubMenu</td></tr>
<tr><td></td><td>Name: Project Business Analyst Container<br/>ID: BusinessAnalystContainerMenu</td></tr>
<tr><td><span title="BusinessAnalystContainerNewSubMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericNewSparkleLarge16.png"></span></td><td>Name: New<br/>ID: BusinessAnalystContainerNewSubMenu</td></tr>
<tr><td></td><td>Name: Cad Dataset<br/>ID: cadDatasetItemMenu</td></tr>
<tr><td></td><td>Name: Cad<br/>ID: cadfileItemMenu</td></tr>
<tr><td></td><td>Name: Project Cloud Storage Connections Container<br/>ID: CloudStorageConnectionContainerMenu</td></tr>
<tr><td></td><td>Name: Cloud Storage Connection File<br/>ID: CloudStorageConnectionFileTypeMenu</td></tr>
<tr><td></td><td>Name: Cloud Storage Connection<br/>ID: CloudStorageConnectionItemMenu</td></tr>
<tr><td></td><td>Name: Deep learning Package<br/>ID: deepLearningPackageMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Feature Class<br/>ID: egdbAnnotationItemFeatureClassTypeMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Feature Class<br/>ID: egdbDimensionItemFeatureClassTypeMenu</td></tr>
<tr><td></td><td>Name: Distributed Geodatabase<br/>ID: EGDBDistributedGeodatabaseMenu</td></tr>
<tr><td></td><td>Name: Export<br/>ID: EGDBGeneralItemFeatureClassTypeExportItemMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Feature Class<br/>ID: egdbGeneralItemFeatureClassTypeMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Utility Network Dataset<br/>ID: egdbItemFacilityNetworkTypeMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Feature Class<br/>ID: egdbItemFeatureClassTypeMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Feature Dataset<br/>ID: egdbItemFeatureDatasetTypeMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Network Dataset<br/>ID: egdbItemNetworkDatasetTypeMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Relationship<br/>ID: egdbItemRelationshipTypeMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Table<br/>ID: egdbItemTableTypeMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Trace Network Dataset<br/>ID: egdbItemTraceNetworkTypeMenu</td></tr>
<tr><td></td><td>Name: Enterprise Geodatabase Connection<br/>ID: EGDBProjectItemDatabaseMenu</td></tr>
<tr><td></td><td>Name: Enterprise Geodatabase Connection<br/>ID: EGDBProjectItemDefaultMenu</td></tr>
<tr><td></td><td>Name: Enterprise Geodatabase Connection<br/>ID: EGDBProjectItemGeoDatabaseMenu</td></tr>
<tr><td></td><td>Name: Export<br/>ID: EGDBProjectItemMenuExportMenu</td></tr>
<tr><td></td><td>Name: Export<br/>ID: EGDBRasterDatasetExportItemMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Feature Class<br/>ID: egdbTerrainItemFeatureClassTypeMenu</td></tr>
<tr><td><span title="esri_bimCloud_addDataMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td><td>Name: Download and Add To New<br/>ID: esri_bimCloud_addDataMenu</td></tr>
<tr><td></td><td>Name: Portal Item Collection<br/>ID: esri_browsePlaces_Online_Menu</td></tr>
<tr><td></td><td>Name: Default<br/>ID: esri_core_portalFolderMenu</td></tr>
<tr><td></td><td>Name: Default<br/>ID: esri_core_projectItemTypeMenu</td></tr>
<tr><td></td><td>Name: Item<br/>ID: esri_geodatabase_DeleteContextMenu</td></tr>
<tr><td><span title="esri_geodatabase_insertMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseAdd32.png"></span></td><td>Name: Connections<br/>ID: esri_geodatabase_insertMenu</td></tr>
<tr><td></td><td>Name: Item<br/>ID: esri_geodatabase_ProjectMultiselectContextMenu</td></tr>
<tr><td></td><td>Name: Portal Tool<br/>ID: esri_geoprocessing_subToolMenu</td></tr>
<tr><td></td><td>Name: Industry Foundation Classes Item<br/>ID: esri_ifcItemMenu</td></tr>
<tr><td><span title="esri_insertToFavoritesMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FavoriteStarAdd32.png"></span></td><td>Name: Add Item<br/>ID: esri_insertToFavoritesMenu</td></tr>
<tr><td></td><td>Name: Manage<br/>ID: esri_manageParcelFabricItemMenu</td></tr>
<tr><td></td><td>Name: Excel Sheet<br/>ID: excelItemTableTypeMenu</td></tr>
<tr><td></td><td>Name: Feature Service Item<br/>ID: featureServiceItemMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Feature Class<br/>ID: fgdbAnnotationItemFeatureClassTypeMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Feature Class<br/>ID: fgdbDimensionItemFeatureClassTypeMenu</td></tr>
<tr><td></td><td>Name: Distributed Geodatabase<br/>ID: FGDBDistributedGeodatabaseMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Utility Network Dataset<br/>ID: fgdbItemFacilityNetworkTypeMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Feature Class<br/>ID: fgdbItemFeatureClassTypeMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Feature Dataset<br/>ID: fgdbItemFeatureDatasetTypeMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Network Dataset<br/>ID: fgdbItemNetworkDatasetTypeMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Relationship Class<br/>ID: fgdbItemRelationshipClassTypeMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Table<br/>ID: fgdbItemTableTypeMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Trace Network Dataset<br/>ID: fgdbItemTraceNetworkTypeMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Feature Class<br/>ID: fgdbTerrainItemFeatureClassTypeMenu</td></tr>
<tr><td></td><td>Name: Export<br/>ID: FileGDBAndEGDBFeatureClassExportItemMenu</td></tr>
<tr><td></td><td>Name: Export<br/>ID: FileGDBAndEGDBFeatureDatasetExportItemMenu</td></tr>
<tr><td></td><td>Name: Export<br/>ID: FileGDBAndEGDBItemTableTypeExportItemMenu</td></tr>
<tr><td></td><td>Name: Export<br/>ID: FileGDBFromFolderConnectionOrEGDBExportItemMenu</td></tr>
<tr><td></td><td>Name: Project Folders Container<br/>ID: folderConnectionContainerMenu</td></tr>
<tr><td></td><td>Name: Folder Connection<br/>ID: folderConnectionItemMenu</td></tr>
<tr><td></td><td>Name: Folder Connection<br/>ID: folderConnectionItemMenu_BrowseDialog_Gallery</td></tr>
<tr><td></td><td>Name: Folder Connection<br/>ID: folderConnectionItemMenu_BrowseDialog_List</td></tr>
<tr><td><span title="FolderConnectionProjectNewItemMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericNewSparkleLarge32.png"></span></td><td>Name: New<br/>ID: FolderConnectionProjectNewItemMenu</td></tr>
<tr><td></td><td>Name: New<br/>ID: FolderConnectionProjectNewItemMenu2</td></tr>
<tr><td></td><td>Name: Folder General Item<br/>ID: folderGeneralItemMenu</td></tr>
<tr><td></td><td>Name: Project Databases Container<br/>ID: GDBContainerMenu</td></tr>
<tr><td></td><td>Name: Import<br/>ID: GDBFeatureDatasetImportItemMenu</td></tr>
<tr><td></td><td>Name: New<br/>ID: GDBFeatureDatasetNewItemMenu</td></tr>
<tr><td></td><td>Name: Design<br/>ID: gdbItemDesignDiagramDatasetMenu</td></tr>
<tr><td></td><td>Name: Design<br/>ID: gdbItemDesignViewMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Diagram Dataset<br/>ID: gdbItemDiagramDatasetTypeMenu</td></tr>
<tr><td></td><td>Name: Excel<br/>ID: gdbItemExcelTypeMenu</td></tr>
<tr><td></td><td>Name: File Geodatabase<br/>ID: gdbItemFgdbTypeMenu</td></tr>
<tr><td></td><td>Name: GDB Location Referencing Dataset<br/>ID: gdbItemLocationReferencingDatasetItemMenu</td></tr>
<tr><td></td><td>Name: Mobile Geodatabase<br/>ID: gdbItemMgdbTypeMenu</td></tr>
<tr><td></td><td>Name: Mosaic Dataset<br/>ID: gdbItemMosaicDatasetTypeMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Network Diagram<br/>ID: gdbItemNetworkDiagramTypeMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Network Dataset<br/>ID: gdbItemNetworkGeneralTypeMenu</td></tr>
<tr><td></td><td>Name: OLE DB<br/>ID: gdbItemOLEDBTypeMenu</td></tr>
<tr><td></td><td>Name: GDB Parcel Fabric<br/>ID: gdbItemParcelDatasetItemMenu</td></tr>
<tr><td></td><td>Name: GDB Parcel Fabric<br/>ID: gdbItemParcelFabricItemMenu</td></tr>
<tr><td></td><td>Name: GDB Raster<br/>ID: gdbItemRasterItemMenu</td></tr>
<tr><td></td><td>Name: Enterprise Geodatabase Connection File<br/>ID: gdbItemSdeConnectionFileDatabaseTypeMenu</td></tr>
<tr><td></td><td>Name: Enterprise Geodatabase Connection File<br/>ID: gdbItemSdeConnectionFileGeoDatabaseTypeMenu</td></tr>
<tr><td></td><td>Name: Enterprise Geodatabase Connection File<br/>ID: gdbItemSdeConnectionFileTypeDefaultMenu</td></tr>
<tr><td></td><td>Name: SQLite Database<br/>ID: gdbItemSqliteTypeMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Table<br/>ID: gdbItemTopologyTypeMenu</td></tr>
<tr><td></td><td>Name: File Geodatabase Connection<br/>ID: GDBProjectItemMenu</td></tr>
<tr><td><span title="GDBProjectNewItemDatabaseMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericNewSparkleLarge32.png"></span></td><td>Name: New<br/>ID: GDBProjectNewItemDatabaseMenu</td></tr>
<tr><td><span title="GDBProjectNewItemFileGDBMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericNewSparkleLarge32.png"></span></td><td>Name: New<br/>ID: GDBProjectNewItemFileGDBMenu</td></tr>
<tr><td><span title="GDBProjectNewItemMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericNewSparkleLarge32.png"></span></td><td>Name: New<br/>ID: GDBProjectNewItemMenu</td></tr>
<tr><td></td><td>Name: Import<br/>ID: GDBWorkspaceImportItemMenu</td></tr>
<tr><td></td><td>Name: Export<br/>ID: GeneralItemTableTypeExportItemMenu</td></tr>
<tr><td></td><td>Name: Google Earth File<br/>ID: googleEarthItemMenu</td></tr>
<tr><td></td><td>Name: Project Huff Model  Container<br/>ID: HuffModelContainerMenu</td></tr>
<tr><td></td><td>Name: HuffModel<br/>ID: HuffModelFileItemMenu</td></tr>
<tr><td></td><td>Name: HuffModel<br/>ID: HuffModelItemMenu</td></tr>
<tr><td></td><td>Name: Image Service<br/>ID: imageServiceItemMenu</td></tr>
<tr><td></td><td>Name: Image Service Item<br/>ID: imageServiceSubItemMenu</td></tr>
<tr><td></td><td>Name: Generic Item<br/>ID: itemInfoGenericMenu</td></tr>
<tr><td></td><td>Name: LAS Dataset<br/>ID: lasDatasetItemMenu</td></tr>
<tr><td></td><td>Name: Layer<br/>ID: layerItemMenu</td></tr>
<tr><td></td><td>Name: Package<br/>ID: layerPackageItemMenu</td></tr>
<tr><td></td><td>Name: Locator File Item<br/>ID: locatorItemMenu</td></tr>
<tr><td></td><td>Name: Locator Package Item<br/>ID: locatorPackageItemMenu</td></tr>
<tr><td></td><td>Name: Composite Locator Item<br/>ID: LocatorsConnectionCompositeItemMenu</td></tr>
<tr><td></td><td>Name: Locators Container<br/>ID: locatorsConnectionContainerMenu</td></tr>
<tr><td></td><td>Name: Locator Item<br/>ID: LocatorsConnectionEagleItemMenu</td></tr>
<tr><td></td><td>Name: Locator Item<br/>ID: LocatorsConnectionItemMenu</td></tr>
<tr><td></td><td>Name: Portal Locator Item<br/>ID: LocatorsConnectionPortalItemLocatorMenu</td></tr>
<tr><td></td><td>Name: Locator Item<br/>ID: LocatorsConnectionPortalItemMenu</td></tr>
<tr><td></td><td>Name: Locator Item<br/>ID: LocatorsConnectionServerItemMenu</td></tr>
<tr><td></td><td>Name: Locator Item<br/>ID: LocatorsConnectionXYItemMenu</td></tr>
<tr><td></td><td>Name: Manage<br/>ID: manageFGDBItemMenu</td></tr>
<tr><td></td><td>Name: Manage<br/>ID: manageFGDBMenu</td></tr>
<tr><td></td><td>Name: Manage<br/>ID: ManageGDBItemMenu</td></tr>
<tr><td></td><td>Name: Manage<br/>ID: manageGDBRelationshipClassMenu</td></tr>
<tr><td></td><td>Name: Manage<br/>ID: manageMGDBItemMenu</td></tr>
<tr><td></td><td>Name: ArcGIS for Desktop Documents<br/>ID: mapItemMxdTypeMenu</td></tr>
<tr><td></td><td>Name: Package<br/>ID: mapPackageItemMenu</td></tr>
<tr><td></td><td>Name: ArcGIS Pro Map File<br/>ID: mapxItemMAPXTypeMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Feature Class<br/>ID: mgdbAnnotationFeatureClassTypeMenu</td></tr>
<tr><td></td><td>Name: New<br/>ID: MGDBFeatureDatasetNewItemMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Feature Class<br/>ID: mgdbItemFeatureClassTypeMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Feature Dataset<br/>ID: mgdbItemFeatureDatasetTypeMenu</td></tr>
<tr><td></td><td>Name: Mobile Geodatabase Relationship Class<br/>ID: mgdbItemRelationshipClassTypeMenu</td></tr>
<tr><td></td><td>Name: Mobile Geodatabase Table<br/>ID: mgdbItemTableTypeMenu</td></tr>
<tr><td></td><td>Name: Mobile Geodatabase Connection<br/>ID: MGDBProjectItemMenu</td></tr>
<tr><td><span title="MGDBProjectNewItemMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericNewSparkleLarge32.png"></span></td><td>Name: New<br/>ID: MGDBProjectNewItemMenu</td></tr>
<tr><td><span title="NewDatabaseConnectionItemMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseConnectionNew32.png"></span></td><td>Name: New Database Connection<br/>ID: NewDatabaseConnectionItemMenu</td></tr>
<tr><td><span title="NewGeodatabaseItemMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseNew32.png"></span></td><td>Name: New Geodatabase<br/>ID: NewGeodatabaseItemMenu</td></tr>
<tr><td></td><td>Name: Project Notebook Container<br/>ID: NotebookContainerMenu</td></tr>
<tr><td></td><td>Name: Notebook<br/>ID: notebookItemMenu</td></tr>
<tr><td></td><td>Name: Notebook<br/>ID: notebookProjectItemMenu</td></tr>
<tr><td></td><td>Name: OGC API Server Connection File<br/>ID: ogcapiServerConnectionFileTypeMenu</td></tr>
<tr><td></td><td>Name: OLE Database Table<br/>ID: oledbItemTableTypeMenu</td></tr>
<tr><td></td><td>Name: OLE Database Geodatabase Connection<br/>ID: OLEDBProjectItemMenu</td></tr>
<tr><td></td><td>Name: Generic<br/>ID: onlineGenericItemMenu</td></tr>
<tr><td></td><td>Name: Package<br/>ID: onlineGeoprocessingPackageItemMenu</td></tr>
<tr><td></td><td>Name: Online Item<br/>ID: onlineItemMenu</td></tr>
<tr><td></td><td>Name: Package<br/>ID: onlineMapPackageItemMenu</td></tr>
<tr><td></td><td>Name: ArcGIS Pro Map<br/>ID: onlineMapXItemMenu</td></tr>
<tr><td></td><td>Name: ArcGIS Pro Layout<br/>ID: onlinePageXItemMenu</td></tr>
<tr><td></td><td>Name: Style<br/>ID: onlineStyleItemMenu</td></tr>
<tr><td></td><td>Name: Online SubLayer Item<br/>ID: onlineSubLayerItemMenu</td></tr>
<tr><td></td><td>Name: ArcGIS Task File<br/>ID: onlineTaskItemMenu</td></tr>
<tr><td></td><td>Name: ArcGIS Pro Layout File<br/>ID: pagxItemPAGXTypeMenu</td></tr>
<tr><td></td><td>Name: Deep Learning Package<br/>ID: portalDLPKPackageItemMenu</td></tr>
<tr><td></td><td>Name: Pro Report<br/>ID: portalItemRPTXTypeMenu</td></tr>
<tr><td></td><td>Name: Notebook<br/>ID: portalNotebookItemMenu</td></tr>
<tr><td></td><td>Name: Raster Function Template<br/>ID: portalRFTItemMenu</td></tr>
<tr><td></td><td>Name: Raster<br/>ID: rasterItemMenu</td></tr>
<tr><td></td><td>Name: Raster Product<br/>ID: rasterProductItemMenu</td></tr>
<tr><td></td><td>Name: ArcGIS Pro Report File<br/>ID: rptxItemRPTXTypeMenu</td></tr>
<tr><td></td><td>Name: Segmentation Profile<br/>ID: SegmentationProfileFileItemMenu</td></tr>
<tr><td></td><td>Name: Segmentation Profile<br/>ID: SegmentationProfileItemMenu</td></tr>
<tr><td></td><td>Name: Segmentation Target Group<br/>ID: SegmentationTargetGroupFileItemMenu</td></tr>
<tr><td></td><td>Name: Segmentation Target Group<br/>ID: SegmentationTargetGroupItemMenu</td></tr>
<tr><td></td><td>Name: Project Servers Container<br/>ID: ServerConnectionContainerMenu</td></tr>
<tr><td></td><td>Name: Server Connection<br/>ID: ServerConnectionItemMenu</td></tr>
<tr><td></td><td>Name: Service Content<br/>ID: serviceContentItemMenu</td></tr>
<tr><td></td><td>Name: Service<br/>ID: serviceItemMenu</td></tr>
<tr><td></td><td>Name: Shapefile<br/>ID: shapefileItemMenu</td></tr>
<tr><td></td><td>Name: Export<br/>ID: ShapefileItemMenuExportItemMenu</td></tr>
<tr><td></td><td>Name: Shapefile Network Dataset<br/>ID: shapefileItemNetworkDatasetTypeMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Feature Class<br/>ID: sqliteItemFeatureClassTypeMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Table<br/>ID: sqliteItemTableTypeMenu</td></tr>
<tr><td></td><td>Name: SQLite Database Connection<br/>ID: SqliteProjectItemMenu</td></tr>
<tr><td></td><td>Name: New<br/>ID: SQLiteProjectNewItemMenu</td></tr>
<tr><td></td><td>Name: Project Statistica Data Collections Container<br/>ID: StatisticalDataCollectionContainerMenu</td></tr>
<tr><td></td><td>Name: Statistical Data Collection<br/>ID: StatisticalDataCollectionFileItemMenu</td></tr>
<tr><td></td><td>Name: Statistical Data Collection<br/>ID: StatisticalDataCollectionItemMenu</td></tr>
<tr><td></td><td>Name: Table<br/>ID: tableItemMenu</td></tr>
<tr><td></td><td>Name: Project Target Marketing  Container<br/>ID: TargetMarketingContainerMenu</td></tr>
<tr><td></td><td>Name: TIN Dataset<br/>ID: tinItemMenu</td></tr>
<tr><td></td><td>Name: Project Huff Model  Container<br/>ID: VariableListContainerMenu</td></tr>
<tr><td></td><td>Name: VariableList<br/>ID: VariableListFileItemMenu</td></tr>
<tr><td></td><td>Name: VariableList<br/>ID: VariableListItemMenu</td></tr>
<tr><td></td><td>Name: Video File<br/>ID: videoFileItemMenu</td></tr>
<tr><td></td><td>Name: WCS Server Connection File<br/>ID: wcsServerConnectionFileTypeMenu</td></tr>
<tr><td></td><td>Name: Web Map<br/>ID: webMapProjectItemMenu</td></tr>
<tr><td></td><td>Name: WFS Server Connection File<br/>ID: wfsServerConnectionFileTypeMenu</td></tr>
<tr><td></td><td>Name: WMS Server Connection File<br/>ID: wmsServerConnectionFileTypeMenu</td></tr>
<tr><td></td><td>Name: WMTS Server Connection File<br/>ID: wmtsServerConnectionFileTypeMenu</td></tr>
</table>

<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No miniToolbars declared.</p>
<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: BimModule<br/>ID: esri_bim_module</td></tr>
<tr><td>Name: DatabaseModule<br/>ID: esri_database_module</td></tr>
<tr><td>Name: GeoDatabaseModule<br/>ID: esri_geodatabase_module</td></tr>
<tr><td>Name: PropertyPageModule<br/>ID: esri_propertyPage_module</td></tr>
<tr><td>Name: CreateTopologyWizardModule<br/>ID: esri_topology_wizard_module</td></tr>
</table>

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No palettes declared.</p>
<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No panes declared.</p>
<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Properties<br/>ID: esri_catalog_agsConnectionPropertySheet</td></tr>
<tr><td>Name: Database Properties<br/>ID: esri_catalog_databasePropertySheet</td></tr>
<tr><td>Name: Properties<br/>ID: esri_catalog_featureClassPropertySheet</td></tr>
<tr><td>Name: Properties<br/>ID: esri_catalog_featureDatasetPropertySheet</td></tr>
<tr><td>Name: Properties<br/>ID: esri_catalog_networkDatasetPropertySheet</td></tr>
<tr><td>Name: Properties<br/>ID: esri_catalog_ogcConnectionPropertySheet</td></tr>
<tr><td>Name: Properties<br/>ID: esri_catalog_parcelDatasetPropertySheet</td></tr>
<tr><td>Name: Properties<br/>ID: esri_catalog_relationshipClassPropertySheet</td></tr>
<tr><td>Name: Properties<br/>ID: esri_catalog_ReplicaPropertySheet</td></tr>
<tr><td>Name: Properties<br/>ID: esri_catalog_shapeFilePropertySheet</td></tr>
<tr><td>Name: Properties<br/>ID: esri_catalog_tablePropertySheet</td></tr>
<tr><td>Name: Properties<br/>ID: esri_catalog_terrainDatasetPropertySheet</td></tr>
<tr><td>Name: Properties<br/>ID: esri_catalog_tinDatasetPropertySheet</td></tr>
<tr><td>Name: Properties<br/>ID: esri_catalog_topologyPropertySheet</td></tr>
<tr><td>Name: Properties<br/>ID: esri_catalog_traceNetworkPropertySheet</td></tr>
<tr><td>Name: Properties<br/>ID: esri_catalog_unregisteredTablePropertySheet</td></tr>
<tr><td>Name: Properties<br/>ID: esri_catalog_utilityNetworkPropertySheet</td></tr>
</table>

<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: New Notebook<br/>ID: esri_geodatabase_AddNewOrExistingNotebookSplitButton</td></tr>
</table>

<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_database_NewSubgroup</td></tr>
<tr><td>ID: esri_database_subgroup1</td></tr>
<tr><td>ID: esri_database_subgroup3</td></tr>
<tr><td>ID: esri_database_subgroup4</td></tr>
<tr><td>ID: esri_folder_createSubgroup1</td></tr>
<tr><td>ID: esri_folder_createSubgroup2</td></tr>
</table>

<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Manage<br/>ID: esri_Databases_TabGroup</td></tr>
<tr><td>Name: Manage<br/>ID: esri_Folders_TabGroup</td></tr>
</table>

<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Folders<br/>ID: esri_Catalog_Folders_Tab<br/>Condition: esri_Folders</td></tr>
<tr><td>Name: Databases<br/>ID: esri_Catalog_GDB_Tab<br/>Condition: esri_Databases</td></tr>
</table>

<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No toolbars declared.</p>


Click this link to view [ADGeoDatabase.daml](../blob/master/DAML/ADGeoDatabase.daml.xml).
