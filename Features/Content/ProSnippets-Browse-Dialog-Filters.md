```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          12/11/2020
ArcGIS Pro:    2.7
Visual Studio: 2017, 2019
```
The code snippet below creates a "BrowseProjectFilter" that can be used in Open and Save item dialogs.  "esri_browseDialogFilters_2dVector_files" is the ID of an existing ArcGIS Pro filter and "2D Vector Files(EMF, SVG)" is its caption. Use the available ArcGIS Pro filter IDs and captions listed in the table below to create your own "Browse Project Filters".

```cs

var bpf = new BrowseProjectFilter("esri_browseDialogFilters_2dVector_files");
bpf.Name = "2D Vector Files (EMF, SVG)";  
var openItemDialog = new OpenItemDialog { BrowseFilter = bpf };

```


<h2><a id="browse project filters">Browse Project Filters</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: 2D Vector Files (EMF, SVG)<br/>ID: esri_browseDialogFilters_2dVector_files</td></tr>
<tr><td>Name: 3D Model Files (3DS, DAE, FLT, OBJ, glTF, GLB)<br/>ID: esri_browseDialogFilters_3dModel_files</td></tr>
<tr><td>Name: 3D Studio File (3DS)<br/>ID: esri_browseDialogFilters_3dsFiles</td></tr>
<tr><td>Name: Cloud Storage Connections<br/>ID: esri_browseDialogFilters_acsFiles</td></tr>
<tr><td>Name: ArcGIS Server Connections<br/>ID: esri_browseDialogFilters_agsFiles</td></tr>
<tr><td>Name: All Types<br/>ID: esri_browseDialogFilters_all</td></tr>
<tr><td>Name: Tables and Raster Catalogs<br/>ID: esri_browseDialogFilters_all_CatalogTables</td></tr>
<tr><td>Name: All supported<br/>ID: esri_browseDialogFilters_All_Supported_CreateSceneLayerPackage</td></tr>
<tr><td>Name: All Server Connections<br/>ID: esri_browseDialogFilters_allServerConnectionFiles</td></tr>
<tr><td>Name: Annotation Datasets<br/>ID: esri_browseDialogFilters_annotation</td></tr>
<tr><td>Name: Any<br/>ID: esri_browseDialogFilters_any_addToMap</td></tr>
<tr><td>Name: Windows Batch Files (BAT)<br/>ID: esri_browseDialogFilters_bat_file</td></tr>
<tr><td>Name: Files<br/>ID: esri_browseDialogFilters_browseFiles</td></tr>
<tr><td>Name: CAD Data (All Types)<br/>ID: esri_browseDialogFilters_cad</td></tr>
<tr><td>Name: CAD Annotation Feature Classes<br/>ID: esri_browseDialogFilters_cad_annotationFeatureClasses</td></tr>
<tr><td>Name: CAD DGN Files<br/>ID: esri_browseDialogFilters_cad_dgn</td></tr>
<tr><td>Name: CAD DWG Files<br/>ID: esri_browseDialogFilters_cad_dwg</td></tr>
<tr><td>Name: CAD DXF Files<br/>ID: esri_browseDialogFilters_cad_dxf</td></tr>
<tr><td>Name: CAD Line Feature Classes<br/>ID: esri_browseDialogFilters_cad_lineFeatureClasses</td></tr>
<tr><td>Name: CAD Multi Patch Feature Classes<br/>ID: esri_browseDialogFilters_cad_multiPatchFeatureClasses</td></tr>
<tr><td>Name: CAD Point Feature Classes<br/>ID: esri_browseDialogFilters_cad_pointFeatureClasses</td></tr>
<tr><td>Name: CAD Polygon Feature Classes<br/>ID: esri_browseDialogFilters_cad_polygonFeatureClasses</td></tr>
<tr><td>Name: World Files (WLD)<br/>ID: esri_browseDialogFilters_cad_worldFiles</td></tr>
<tr><td>Name: Calculate Field Expression (CAL)<br/>ID: esri_browseDialogFilters_cal_file</td></tr>
<tr><td>Name: UAV/UAS Camera Files (CAM)<br/>ID: esri_browseDialogFilters_cam_file</td></tr>
<tr><td>Name: Graphics Files (SVG, PNG, JPG)<br/>ID: esri_browseDialogFilters_chartGraphics</td></tr>
<tr><td>Name: Esri Classifier Definition files (ECD)<br/>ID: esri_browseDialogFilters_classifierDefinition</td></tr>
<tr><td>Name: All filters<br/>ID: esri_browseDialogFilters_clippingGeometry</td></tr>
<tr><td>Name: Colormap Files (CLR)<br/>ID: esri_browseDialogFilters_clr_file</td></tr>
<tr><td>Name: Windows Command Script (CMD)<br/>ID: esri_browseDialogFilters_cmd_file</td></tr>
<tr><td>Name: MS-DOS Command Files (COM)<br/>ID: esri_browseDialogFilters_com_file</td></tr>
<tr><td>ID: esri_browseDialogFilters_composite_addToMap</td></tr>
<tr><td>ID: esri_browseDialogFilters_composite_addToStereoMap</td></tr>
<tr><td>ID: esri_browseDialogFilters_composite_createSceneLayerPackage</td></tr>
<tr><td>ID: esri_browseDialogFilters_composite_elevationSource</td></tr>
<tr><td>ID: esri_browseDialogFilters_composite_geodatabases_add</td></tr>
<tr><td>ID: esri_browseDialogFilters_composite_huffmodel</td></tr>
<tr><td>ID: esri_browseDialogFilters_composite_layouts_import</td></tr>
<tr><td>ID: esri_browseDialogFilters_composite_maps_import</td></tr>
<tr><td>ID: esri_browseDialogFilters_composite_rasters</td></tr>
<tr><td>ID: esri_browseDialogFilters_composite_rasters_imageServices</td></tr>
<tr><td>ID: esri_browseDialogFilters_composite_reportSources</td></tr>
<tr><td>ID: esri_browseDialogFilters_composite_sdcx</td></tr>
<tr><td>ID: esri_browseDialogFilters_composite_serverConnections</td></tr>
<tr><td>ID: esri_browseDialogFilters_composite_sgprofile</td></tr>
<tr><td>ID: esri_browseDialogFilters_composite_sgtargetgroup</td></tr>
<tr><td>ID: esri_browseDialogFilters_composite_spatialRefImport</td></tr>
<tr><td>ID: esri_browseDialogFilters_composite_tableBasedItemsForFCWizard</td></tr>
<tr><td>ID: esri_browseDialogFilters_composite_toolboxes</td></tr>
<tr><td>ID: esri_browseDialogFilters_composite_variablelist</td></tr>
<tr><td>ID: esri_browseDialogFilters_composite_workspaces</td></tr>
<tr><td>Name: Collada File (DAE)<br/>ID: esri_browseDialogFilters_daeFiles</td></tr>
<tr><td>Name: Databases<br/>ID: esri_browseDialogFilters_databases</td></tr>
<tr><td>Name: Databases<br/>ID: esri_browseDialogFilters_databases_add</td></tr>
<tr><td>Name: Default<br/>ID: esri_browseDialogFilters_default_addToMap</td></tr>
<tr><td>Name: Default<br/>ID: esri_browseDialogFilters_default_addToStereoMap</td></tr>
<tr><td>Name: Default<br/>ID: esri_browseDialogFilters_default_import</td></tr>
<tr><td>Name: Default<br/>ID: esri_browseDialogFilters_default_import_layout</td></tr>
<tr><td>Name: Default<br/>ID: esri_browseDialogFilters_default_importSpRef</td></tr>
<tr><td>Name: Dictionary Files (DIC)<br/>ID: esri_browseDialogFilters_dic_file</td></tr>
<tr><td>Name: Dimension Datasets<br/>ID: esri_browseDialogFilters_dimensions</td></tr>
<tr><td>Name: Deep Learning Model files (dlpk, emd)<br/>ID: esri_browseDialogFilters_dlModelFiles_Local</td></tr>
<tr><td>Name: Deep Learning Model files (dlpk, emd)<br/>ID: esri_browseDialogFilters_dlModelFiles_Remote</td></tr>
<tr><td>Name: Exploratory Analysis Tools (EAT)<br/>ID: esri_browseDialogFilters_eat_file</td></tr>
<tr><td>Name: Enhanced MetaFile Files (EMF)<br/>ID: esri_browseDialogFilters_emf_file</td></tr>
<tr><td>Name: Excel Worksheets (XLS, XLSX)<br/>ID: esri_browseDialogFilters_excel_files</td></tr>
<tr><td>Name: Executable Files (EXE)<br/>ID: esri_browseDialogFilters_exe_file</td></tr>
<tr><td>Name: FDP Files (FDP)<br/>ID: esri_browseDialogFilters_fdp_file</td></tr>
<tr><td>Name: Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_all</td></tr>
<tr><td>Name: Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_all_withAGS</td></tr>
<tr><td>Name: Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_all_withPortal</td></tr>
<tr><td>ID: esri_browseDialogFilters_featureClasses_allPoint</td></tr>
<tr><td>Name: Annotation Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_annotation</td></tr>
<tr><td>Name: Feature Classes and Data Store Items (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_DataStoreCatalogServices_all</td></tr>
<tr><td>Name: Line Feature Classes and Data Store Items (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_DataStoreCatalogServices_line</td></tr>
<tr><td>Name: Point Feature Classes and Data Store Items (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_DataStoreCatalogServices_point</td></tr>
<tr><td>Name: Polygon Feature Classes and Data Store Items (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_DataStoreCatalogServices_polygon</td></tr>
<tr><td>Name: Dimension Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_dimension</td></tr>
<tr><td>Name: Point Feature Classes (local)<br/>ID: esri_browseDialogFilters_featureClasses_gps_logging_point</td></tr>
<tr><td>Name: Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_layerProperties_all</td></tr>
<tr><td>Name: Line Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_layerProperties_line</td></tr>
<tr><td>Name: Multipatch Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_layerProperties_multipatch</td></tr>
<tr><td>Name: Multipoint Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_layerProperties_multipoint</td></tr>
<tr><td>Name: Point Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_layerProperties_point</td></tr>
<tr><td>Name: Point and Multipoint Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_layerProperties_pointmultipoint</td></tr>
<tr><td>Name: Polygon Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_layerProperties_polygon</td></tr>
<tr><td>Name: Line Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_line</td></tr>
<tr><td>Name: Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_localonly</td></tr>
<tr><td>Name: Multipatch Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_multipatch</td></tr>
<tr><td>Name: Multipoint Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_multipoint</td></tr>
<tr><td>Name: Point Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_point</td></tr>
<tr><td>Name: Polygon Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_polygon</td></tr>
<tr><td>Name: Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_portalonly</td></tr>
<tr><td>Name: Feature Datasets (All Types)<br/>ID: esri_browseDialogFilters_featureDatasets_all</td></tr>
<tr><td>Name: Tables (Hosted)<br/>ID: esri_browseDialogFilters_featureservices_hosted_table</td></tr>
<tr><td>Name: Tables (Hosted)<br/>ID: esri_browseDialogFilters_featureservices_hosted_table_admin</td></tr>
<tr><td>Name: Feed Files (FEED)<br/>ID: esri_browseDialogFilters_feed_localAndOnline</td></tr>
<tr><td>Name: Open Flight File (FLT)<br/>ID: esri_browseDialogFilters_fltFiles</td></tr>
<tr><td>Name: FME Workbench Files (FMW)<br/>ID: esri_browseDialogFilters_fmw_files</td></tr>
<tr><td>Name: Folders<br/>ID: esri_browseDialogFilters_folders</td></tr>
<tr><td>Name: Folders<br/>ID: esri_browseDialogFilters_folders_portal</td></tr>
<tr><td>Name: Folders<br/>ID: esri_browseDialogFilters_folders_withCloudStorage</td></tr>
<tr><td>Name: Tables<br/>ID: esri_browseDialogFilters_FrameCamera</td></tr>
<tr><td>ID: esri_browseDialogFilters_FrameCamera_composite</td></tr>
<tr><td>Name: Geodatabase Items<br/>ID: esri_browseDialogFilters_geodatabaseItems_addToMap</td></tr>
<tr><td>Name: Geodatabase Items<br/>ID: esri_browseDialogFilters_geodatabaseItems_addToStereoMap</td></tr>
<tr><td>Name: Geodatabase Items<br/>ID: esri_browseDialogFilters_geodatabaseItems_all</td></tr>
<tr><td>Name: Parcel Fabrics for ArcMap<br/>ID: esri_browseDialogFilters_geodatabaseItems_cadastralFabric</td></tr>
<tr><td>Name: Diagram Dataset<br/>ID: esri_browseDialogFilters_geodatabaseItems_diagramDataset</td></tr>
<tr><td>Name: Utility Networks<br/>ID: esri_browseDialogFilters_geodatabaseItems_facilityNetwork</td></tr>
<tr><td>Name: Geodatabase Feature Classes<br/>ID: esri_browseDialogFilters_geodatabaseItems_featureClasses</td></tr>
<tr><td>Name: Tables and Geodatabase Feature Classes<br/>ID: esri_browseDialogFilters_geodatabaseItems_featureClasses_and_tables</td></tr>
<tr><td>Name: Geodatabase Feature Datasets<br/>ID: esri_browseDialogFilters_geodatabaseItems_featureDataset</td></tr>
<tr><td>Name: Geometric Networks<br/>ID: esri_browseDialogFilters_geodatabaseItems_geometricNetwork</td></tr>
<tr><td>Name: Geodatabase Mosaic Datasets<br/>ID: esri_browseDialogFilters_geodatabaseItems_mosaicDataset</td></tr>
<tr><td>Name: Network Datasets<br/>ID: esri_browseDialogFilters_geodatabaseItems_networkDataset</td></tr>
<tr><td>Name: Network Diagrams<br/>ID: esri_browseDialogFilters_geodatabaseItems_networkdiagram</td></tr>
<tr><td>Name: Parcel Fabrics<br/>ID: esri_browseDialogFilters_geodatabaseItems_parcelDataset</td></tr>
<tr><td>Name: Geodatabase Raster Catalogs<br/>ID: esri_browseDialogFilters_geodatabaseItems_rasterCatalog</td></tr>
<tr><td>Name: Geodatabase Raster Datasets<br/>ID: esri_browseDialogFilters_geodatabaseItems_rasterDataset</td></tr>
<tr><td>Name: Relationships<br/>ID: esri_browseDialogFilters_geodatabaseItems_relationship</td></tr>
<tr><td>Name: Geodatabase Tables<br/>ID: esri_browseDialogFilters_geodatabaseItems_tables</td></tr>
<tr><td>Name: Terrains<br/>ID: esri_browseDialogFilters_geodatabaseItems_terrain</td></tr>
<tr><td>Name: Geodatabase Toolboxes<br/>ID: esri_browseDialogFilters_geodatabaseItems_toolbox</td></tr>
<tr><td>Name: Topologies<br/>ID: esri_browseDialogFilters_geodatabaseItems_topology</td></tr>
<tr><td>Name: Trace Networks<br/>ID: esri_browseDialogFilters_geodatabaseItems_traceNetwork</td></tr>
<tr><td>Name: Geodatabases<br/>ID: esri_browseDialogFilters_geodatabases</td></tr>
<tr><td>Name: Enterprise Geodatabases<br/>ID: esri_browseDialogFilters_geodatabases_egdb</td></tr>
<tr><td>Name: Database Connection Files<br/>ID: esri_browseDialogFilters_geodatabases_egdb_file</td></tr>
<tr><td>Name: Database Connection Files<br/>ID: esri_browseDialogFilters_geodatabases_egdb_file_project</td></tr>
<tr><td>Name: File Geodatabases<br/>ID: esri_browseDialogFilters_geodatabases_file</td></tr>
<tr><td>Name: File Geodatabases<br/>ID: esri_browseDialogFilters_geodatabases_file_add_new</td></tr>
<tr><td>Name: Mobile Geodatabases<br/>ID: esri_browseDialogFilters_geodatabases_mobile</td></tr>
<tr><td>Name: Mobile Geodatabases<br/>ID: esri_browseDialogFilters_geodatabases_mobile_add_new</td></tr>
<tr><td>Name: GeoPackage and SQLite Databases<br/>ID: esri_browseDialogFilters_geodatabases_sqlite</td></tr>
<tr><td>Name: GeoJSON File (GeoJSON)<br/>ID: esri_browseDialogFilters_geojson_file</td></tr>
<tr><td>Name: Tables<br/>ID: esri_browseDialogFilters_glft_tables</td></tr>
<tr><td>Name: All Types<br/>ID: esri_browseDialogFilters_gp_all</td></tr>
<tr><td>Name: Datasets<br/>ID: esri_browseDialogFilters_gp_datasets</td></tr>
<tr><td>Name: GeoDatasets<br/>ID: esri_browseDialogFilters_gp_geoDatasets</td></tr>
<tr><td>Name: Layer Files<br/>ID: esri_browseDialogFilters_gp_layerfiles</td></tr>
<tr><td>Name: Script Tool Files (BAT, COM, EXE, PY, R)<br/>ID: esri_browseDialogFilters_gp_scriptTools</td></tr>
<tr><td>Name: Tables and Attribute Tables (All Types)<br/>ID: esri_browseDialogFilters_gp_tableView</td></tr>
<tr><td>Name: All supported<br/>ID: esri_browseDialogFilters_gpcomposite</td></tr>
<tr><td>Name: GPS Exchange Format File (GPX)<br/>ID: esri_browseDialogFilters_gpx_file</td></tr>
<tr><td>Name: GRIB Tables (TAB, TXT)<br/>ID: esri_browseDialogFilters_GRIB_files</td></tr>
<tr><td>Name: Spatial Analyst Signature File (GSG)<br/>ID: esri_browseDialogFilters_gsg_file</td></tr>
<tr><td>Name: Tables<br/>ID: esri_browseDialogFilters_gt_tables</td></tr>
<tr><td>Name: Hypertext Markup Language File (HTML)<br/>ID: esri_browseDialogFilters_html_file</td></tr>
<tr><td>Name: Huff Model Calibration<br/>ID: esri_browseDialogFilters_huffmodelFiles</td></tr>
<tr><td>Name: Esri Classification Schema (ECS)<br/>ID: esri_browseDialogFilters_ImageClassificationSchema</td></tr>
<tr><td>Name: Image Services<br/>ID: esri_browseDialogFilters_imageServices_portalonly</td></tr>
<tr><td>Name: Notebook (IPYNB)<br/>ID: esri_browseDialogFilters_ipynb_file</td></tr>
<tr><td>Name: Notebook (IPYNB)<br/>ID: esri_browseDialogFilters_ipynb_localAndOnline</td></tr>
<tr><td>Name: JavaScript Object Notation File (JSON)<br/>ID: esri_browseDialogFilters_json_file</td></tr>
<tr><td>Name: Keyhole Markup Language Files (KML, KMZ)<br/>ID: esri_browseDialogFilters_kml_files</td></tr>
<tr><td>Name: Keyhole Markup Language Files (KML)<br/>ID: esri_browseDialogFilters_kml_filesOnly</td></tr>
<tr><td>Name: Keyhole Markup Language Zipped Files (KMZ)<br/>ID: esri_browseDialogFilters_kmz_files</td></tr>
<tr><td>Name: Knowledge Graph<br/>ID: esri_browseDialogFilters_knowledgeGraph</td></tr>
<tr><td>Name: LAS Datasets<br/>ID: esri_browseDialogFilters_las</td></tr>
<tr><td>Name: LAS Files (LAS)<br/>ID: esri_browseDialogFilters_las_file</td></tr>
<tr><td>Name: Layer Files and Packages (All Types)<br/>ID: esri_browseDialogFilters_layers_allFileTypes</td></tr>
<tr><td>Name: Layer Packages (LPK)<br/>ID: esri_browseDialogFilters_layers_lpk</td></tr>
<tr><td>Name: Layer Packages (LPKX)<br/>ID: esri_browseDialogFilters_layers_lpkx</td></tr>
<tr><td>Name: Layer Files (LYR)<br/>ID: esri_browseDialogFilters_layers_lyr</td></tr>
<tr><td>Name: Layer Files (LYRX)<br/>ID: esri_browseDialogFilters_layers_lyrx</td></tr>
<tr><td>Name: Layer Files (LYRX)<br/>ID: esri_browseDialogFilters_layers_lyrx_localAndOnline</td></tr>
<tr><td>Name: Layout Files (PAGX)<br/>ID: esri_browseDialogFilters_layouts_pagx</td></tr>
<tr><td>Name: LAZ Files (LAZ)<br/>ID: esri_browseDialogFilters_laz_file</td></tr>
<tr><td>Name: Layout Files (PAGX)<br/>ID: esri_browseDialogFilters_local_layouts_pagx</td></tr>
<tr><td>Name: Map Files (MAPX)<br/>ID: esri_browseDialogFilters_local_maps_file</td></tr>
<tr><td>Name: Report Files (RPTX)<br/>ID: esri_browseDialogFilters_local_reports_rptx</td></tr>
<tr><td>Name: Locators<br/>ID: esri_browseDialogFilters_locator_online</td></tr>
<tr><td>Name: Locators<br/>ID: esri_browseDialogFilters_locators_allTypes</td></tr>
<tr><td>Name: Locators<br/>ID: esri_browseDialogFilters_locators_local</td></tr>
<tr><td>Name: Locators<br/>ID: esri_browseDialogFilters_locators_local_and_project</td></tr>
<tr><td>Name: Locators<br/>ID: esri_browseDialogFilters_locators_local_and_project_noserver</td></tr>
<tr><td>Name: Label Expression File (LXP)<br/>ID: esri_browseDialogFilters_lxp_file</td></tr>
<tr><td>Name: Web Maps<br/>ID: esri_browseDialogFilters_map_webmap</td></tr>
<tr><td>Name: Web Scenes<br/>ID: esri_browseDialogFilters_map_webscene</td></tr>
<tr><td>Name: Globe Documents (3DD)<br/>ID: esri_browseDialogFilters_maps_3dd</td></tr>
<tr><td>Name: Maps (All Types)<br/>ID: esri_browseDialogFilters_maps_all</td></tr>
<tr><td>Name: ArcMap, ArcGlobe, ArcScene Documents (MXD, 3DD, SXD)<br/>ID: esri_browseDialogFilters_maps_arcmap</td></tr>
<tr><td>Name: Map Files (MAPX)<br/>ID: esri_browseDialogFilters_maps_file</td></tr>
<tr><td>Name: Map Documents (MXD)<br/>ID: esri_browseDialogFilters_maps_mxd</td></tr>
<tr><td>Name: Maps<br/>ID: esri_browseDialogFilters_maps_project</td></tr>
<tr><td>Name: Scene Documents (SXD)<br/>ID: esri_browseDialogFilters_maps_sxd</td></tr>
<tr><td>Name: Tools<br/>ID: esri_browseDialogFilters_modelTools</td></tr>
<tr><td>ID: esri_browseDialogFilters_mosaic_selectable</td></tr>
<tr><td>Name: Mosaic Datasets and Image Services<br/>ID: esri_browseDialogFilters_mosaics_imageServices</td></tr>
<tr><td>Name: NetCDF File (NC)<br/>ID: esri_browseDialogFilters_netcdf</td></tr>
<tr><td>Name: Wavefront Object File (OBJ)<br/>ID: esri_browseDialogFilters_obj_files</td></tr>
<tr><td>Name: Oriented Imagery Catalog<br/>ID: esri_browseDialogFilters_oics</td></tr>
<tr><td>Name: Ortho Mapping Workspaces<br/>ID: esri_browseDialogFilters_OrthoMappingWorkspaces</td></tr>
<tr><td>Name: OpenSceneGraph Binary File (OSGB)<br/>ID: esri_browseDialogFilters_osgb_files</td></tr>
<tr><td>Name: ArcGIS Desktop Packages (All Types)<br/>ID: esri_browseDialogFilters_packages_allTypes</td></tr>
<tr><td>Name: Geoprocessing Packages (GPK, GPKX)<br/>ID: esri_browseDialogFilters_packages_gp</td></tr>
<tr><td>Name: Geoprocessing Packages (GPK)<br/>ID: esri_browseDialogFilters_packages_gp_gpk</td></tr>
<tr><td>Name: Geoprocessing Packages (GPKX)<br/>ID: esri_browseDialogFilters_packages_gp_gpkx</td></tr>
<tr><td>Name: Geoprocessing Packages (GPK, GPKX)<br/>ID: esri_browseDialogFilters_packages_gp_local</td></tr>
<tr><td>Name: Geoprocessing Packages (GPK, GPKX)<br/>ID: esri_browseDialogFilters_packages_gp_online</td></tr>
<tr><td>Name: Map Packages (MPK, MMPK, MPKX, MSPK)<br/>ID: esri_browseDialogFilters_packages_import</td></tr>
<tr><td>Name: Layer Packages (LPKX)<br/>ID: esri_browseDialogFilters_packages_layer_lpkx_local</td></tr>
<tr><td>Name: Layer Packages (LPKX)<br/>ID: esri_browseDialogFilters_packages_layer_lpkx_online</td></tr>
<tr><td>Name: Locator Packages (GCPK)<br/>ID: esri_browseDialogFilters_packages_locator</td></tr>
<tr><td>Name: Mobile Map Packages (MMPK, MSPK)<br/>ID: esri_browseDialogFilters_packages_map_mmpk</td></tr>
<tr><td>Name: Mobile Map Packages (MMPK, MSPK)<br/>ID: esri_browseDialogFilters_packages_map_mmpk_local</td></tr>
<tr><td>Name: Mobile Map Packages (MMPK, MSPK)<br/>ID: esri_browseDialogFilters_packages_map_mmpk_online</td></tr>
<tr><td>Name: Map Packages (MPK)<br/>ID: esri_browseDialogFilters_packages_map_mpk</td></tr>
<tr><td>Name: Map Packages (MPKX)<br/>ID: esri_browseDialogFilters_packages_map_mpkx</td></tr>
<tr><td>Name: Map Packages (MPKX)<br/>ID: esri_browseDialogFilters_packages_map_mpkx_local</td></tr>
<tr><td>Name: Map Packages (MPKX)<br/>ID: esri_browseDialogFilters_packages_map_mpkx_online</td></tr>
<tr><td>Name: Project Packages (PPKX)<br/>ID: esri_browseDialogFilters_packages_project</td></tr>
<tr><td>Name: Project Packages (PPKX)<br/>ID: esri_browseDialogFilters_packages_project_local</td></tr>
<tr><td>Name: Project Packages (PPKX)<br/>ID: esri_browseDialogFilters_packages_project_online</td></tr>
<tr><td>Name: Rule Packages (RPK)<br/>ID: esri_browseDialogFilters_packages_rule</td></tr>
<tr><td>Name: Tile Packages (TPK, TPKX)<br/>ID: esri_browseDialogFilters_packages_tile</td></tr>
<tr><td>Name: Vector Tile Packages (VTPK)<br/>ID: esri_browseDialogFilters_packages_vectorTile</td></tr>
<tr><td>Name: Adobe Portable Document Format Files (PDF)<br/>ID: esri_browseDialogFilters_pdf_files</td></tr>
<tr><td>Name: Coordinate System Files (PRJ)<br/>ID: esri_browseDialogFilters_prjFile</td></tr>
<tr><td>Name: Project Templates (APTX)<br/>ID: esri_browseDialogFilters_project_templates</td></tr>
<tr><td>Name: Project Templates (APTX)<br/>ID: esri_browseDialogFilters_project_templates_allonline</td></tr>
<tr><td>Name: Project Templates (APTX)<br/>ID: esri_browseDialogFilters_project_templates_computerAndOnline</td></tr>
<tr><td>Name: Project Templates (APTX)<br/>ID: esri_browseDialogFilters_project_templates_local</td></tr>
<tr><td>Name: Project Templates (APTX)<br/>ID: esri_browseDialogFilters_project_templates_localAndOnline</td></tr>
<tr><td>Name: Project Templates (APTX)<br/>ID: esri_browseDialogFilters_project_templates_online</td></tr>
<tr><td>Name: Projects (APRX, PPKX)<br/>ID: esri_browseDialogFilters_projects</td></tr>
<tr><td>Name: Projects (APRX)<br/>ID: esri_browseDialogFilters_projects_aprx</td></tr>
<tr><td>Name: Projects (APRX, PPKX)<br/>ID: esri_browseDialogFilters_projects_computerAndOnline</td></tr>
<tr><td>Name: Projects (APRX, PPKX)<br/>ID: esri_browseDialogFilters_projects_localAndOnline</td></tr>
<tr><td>Name: Projects (PPKX)<br/>ID: esri_browseDialogFilters_projects_online</td></tr>
<tr><td>Name: Python Script Files (PY)<br/>ID: esri_browseDialogFilters_py_files</td></tr>
<tr><td>Name: Script Tool Files (BAT, CMD, EXE, PY)<br/>ID: esri_browseDialogFilters_pythonIDE</td></tr>
<tr><td>Name: Query Expression (EXP)<br/>ID: esri_browseDialogFilters_query_expression_file</td></tr>
<tr><td>Name: R Script Files (R)<br/>ID: esri_browseDialogFilters_r_file</td></tr>
<tr><td>Name: Raster Bands<br/>ID: esri_browseDialogFilters_rasterBands</td></tr>
<tr><td>Name: Raster Functions<br/>ID: esri_browseDialogFilters_RasterFunctions</td></tr>
<tr><td>Name: Rasters (All Local Types)<br/>ID: esri_browseDialogFilters_rasters</td></tr>
<tr><td>Name: Raster Layers (All Types)<br/>ID: esri_browseDialogFilters_rasters_GPrasterLayer</td></tr>
<tr><td>Name: Spatial Analysis GeoDatasets (All Types)<br/>ID: esri_browseDialogFilters_rasters_GPSAGeoData</td></tr>
<tr><td>Name: Spatial Analysis GeoDatasets (All Types)<br/>ID: esri_browseDialogFilters_rasters_GPSAGeoData_Sqlite</td></tr>
<tr><td>Name: Rasters And Image Services<br/>ID: esri_browseDialogFilters_rasters_imageServices</td></tr>
<tr><td>Name: Report Files (RPTX)<br/>ID: esri_browseDialogFilters_reports_rptx</td></tr>
<tr><td>Name: Tables and Attribute Tables (All Types)<br/>ID: esri_browseDialogFilters_reportSourcesMap</td></tr>
<tr><td>Name: BIM File Workspaces<br/>ID: esri_browseDialogFilters_revit_workspace</td></tr>
<tr><td>Name: Random Forest Classification (RFM)<br/>ID: esri_browseDialogFilters_rfm_files</td></tr>
<tr><td>Name: Raster Functions<br/>ID: esri_browseDialogFilters_RFT</td></tr>
<tr><td>Name: ASCII Remap Files (RMP)<br/>ID: esri_browseDialogFilters_rmp_file</td></tr>
<tr><td>Name: Topology Rule Sets (RUL)<br/>ID: esri_browseDialogFilters_rul_file</td></tr>
<tr><td>Name: Spatial Analyst Models<br/>ID: esri_browseDialogFilters_saModels</td></tr>
<tr><td>Name: Scene Service Layer<br/>ID: esri_browseDialogFilters_sceneServiceLayer</td></tr>
<tr><td>Name: Scene Layer Packages (SLPK)<br/>ID: esri_browseDialogFilters_sceneServiceLayerAndSlpkFiles</td></tr>
<tr><td>Name: 3DObject I3S layerType<br/>ID: esri_browseDialogFilters_sceneServiceLayers_3DObject</td></tr>
<tr><td>Name: IntegratedMesh I3S layerType<br/>ID: esri_browseDialogFilters_sceneServiceLayers_integratedMesh</td></tr>
<tr><td>Name: IntegratedMesh I3S layerType<br/>ID: esri_browseDialogFilters_sceneServiceLayers_line</td></tr>
<tr><td>Name: Point I3S layerType<br/>ID: esri_browseDialogFilters_sceneServiceLayers_point</td></tr>
<tr><td>Name: Point I3S layerType<br/>ID: esri_browseDialogFilters_sceneServiceLayers_pointCloud</td></tr>
<tr><td>Name: Point I3S layerType<br/>ID: esri_browseDialogFilters_sceneServiceLayers_polygon</td></tr>
<tr><td>Name: Statistical Data Collections<br/>ID: esri_browseDialogFilters_sdcxFiles</td></tr>
<tr><td>Name: Service Definition Files (SD)<br/>ID: esri_browseDialogFilters_sdFiles</td></tr>
<tr><td>Name: Web Layers and Services<br/>ID: esri_browseDialogFilters_services_addToMap</td></tr>
<tr><td>Name: Web Layers and Services<br/>ID: esri_browseDialogFilters_services_addToStereoMap</td></tr>
<tr><td>Name: Web Layers and Services<br/>ID: esri_browseDialogFilters_services_all</td></tr>
<tr><td>Name: Elevation Layers<br/>ID: esri_browseDialogFilters_services_elevation</td></tr>
<tr><td>Name: Feature Layers and Services<br/>ID: esri_browseDialogFilters_services_feature</td></tr>
<tr><td>Name: Geocoding Services<br/>ID: esri_browseDialogFilters_services_geocoding</td></tr>
<tr><td>Name: Geodata Services<br/>ID: esri_browseDialogFilters_services_geodata</td></tr>
<tr><td>Name: Web Toolboxes<br/>ID: esri_browseDialogFilters_services_geoprocessing</td></tr>
<tr><td>Name: Globe Layers and Services<br/>ID: esri_browseDialogFilters_services_globe</td></tr>
<tr><td>ID: esri_browseDialogFilters_services_hosted_features_hosted_tiles_map_image</td></tr>
<tr><td>ID: esri_browseDialogFilters_services_hosted_features_hosted_tiles_map_image_admin</td></tr>
<tr><td>Name: Web Feature Layers / Map Image Layers<br/>ID: esri_browseDialogFilters_services_hosted_features_hosted_tiles_map_image_all</td></tr>
<tr><td>Name: Web Feature Layers<br/>ID: esri_browseDialogFilters_services_hosted_features_new</td></tr>
<tr><td>Name: Web Feature Layers<br/>ID: esri_browseDialogFilters_services_hosted_features_new_exclude_view</td></tr>
<tr><td>Name: Web Feature Layers<br/>ID: esri_browseDialogFilters_services_hosted_features_new_exclude_view_admin</td></tr>
<tr><td>Name: Web Scene Layers<br/>ID: esri_browseDialogFilters_services_hosted_scenes_new</td></tr>
<tr><td>Name: Web Tile Layers<br/>ID: esri_browseDialogFilters_services_hosted_tiles_new</td></tr>
<tr><td>Name: Web Vector Tile Layers<br/>ID: esri_browseDialogFilters_services_hosted_vectortiles_new</td></tr>
<tr><td>Name: Imagery Layers and Services<br/>ID: esri_browseDialogFilters_services_image</td></tr>
<tr><td>Name: Map Dynamic Layers and Services<br/>ID: esri_browseDialogFilters_services_map</td></tr>
<tr><td>Name: Map Image Layers<br/>ID: esri_browseDialogFilters_services_mapimage</td></tr>
<tr><td>Name: Map Image Layers<br/>ID: esri_browseDialogFilters_services_mapimage_nosublayer</td></tr>
<tr><td>Name: Network Services<br/>ID: esri_browseDialogFilters_services_network</td></tr>
<tr><td>Name: Web Scene Layers<br/>ID: esri_browseDialogFilters_services_scene_sublayer</td></tr>
<tr><td>Name: Stream Services<br/>ID: esri_browseDialogFilters_services_stream</td></tr>
<tr><td>Name: Web Tile Layer / Image Service<br/>ID: esri_browseDialogFilters_services_tilingscheme</td></tr>
<tr><td>Name: Web Tile Layer / Image Service / Elevation Service<br/>ID: esri_browseDialogFilters_services_tilingscheme_elevationservice</td></tr>
<tr><td>Name: Vector Tile Layer<br/>ID: esri_browseDialogFilters_services_tilingscheme_vectortile</td></tr>
<tr><td>Name: WCS Dynamic Layers and Services<br/>ID: esri_browseDialogFilters_services_wcs</td></tr>
<tr><td>Name: WFS Dynamic Layers and Services<br/>ID: esri_browseDialogFilters_services_wfs</td></tr>
<tr><td>Name: WMS Dynamic Layers and Services<br/>ID: esri_browseDialogFilters_services_wms</td></tr>
<tr><td>Name: WMTS Tile Layers and Services<br/>ID: esri_browseDialogFilters_services_wmts</td></tr>
<tr><td>Name: Segmentation Profile<br/>ID: esri_browseDialogFilters_sgprofileFiles</td></tr>
<tr><td>Name: Segmentation Target Group<br/>ID: esri_browseDialogFilters_sgtargetgroupFiles</td></tr>
<tr><td>Name: Shapefiles (SHP)<br/>ID: esri_browseDialogFilters_shapefiles</td></tr>
<tr><td>Name: SketchUp File (SKP)<br/>ID: esri_browseDialogFilters_skpFiles</td></tr>
<tr><td>Name: Scene Layer Package (SLPK)<br/>ID: esri_browseDialogFilters_slpkFiles</td></tr>
<tr><td>Name: Scene Package (SPK)<br/>ID: esri_browseDialogFilters_spkFiles</td></tr>
<tr><td>Name: Spatial Datasets (All Types)<br/>ID: esri_browseDialogFilters_spRefImportDatasets</td></tr>
<tr><td>Name: SQlite Databases<br/>ID: esri_browseDialogFilters_sqlite</td></tr>
<tr><td>Name: Styles (STYLX)<br/>ID: esri_browseDialogFilters_styleFiles</td></tr>
<tr><td>Name: Styles (STYLE)<br/>ID: esri_browseDialogFilters_styleFilesLegacy</td></tr>
<tr><td>Name: Styles (STYLX)<br/>ID: esri_browseDialogFilters_styleFilesNew</td></tr>
<tr><td>Name: Styles (STYLX)<br/>ID: esri_browseDialogFilters_styleFilesNew_LeftPane</td></tr>
<tr><td>Name: Styles (STYLX, WEBSTYLE)<br/>ID: esri_browseDialogFilters_styles</td></tr>
<tr><td>Name: Web Styles<br/>ID: esri_browseDialogFilters_stylesPortal</td></tr>
<tr><td>Name: Project Styles<br/>ID: esri_browseDialogFilters_stylesProject</td></tr>
<tr><td>Name: Surfaces<br/>ID: esri_browseDialogFilters_surfaces</td></tr>
<tr><td>Name: Elevation Surfaces (All Types)<br/>ID: esri_browseDialogFilters_surfaces_elevation</td></tr>
<tr><td>Name: Scalable Vector Graphic (SVG)<br/>ID: esri_browseDialogFilters_svgFiles</td></tr>
<tr><td>Name: Spatial Weights Matrix Files (SWM)<br/>ID: esri_browseDialogFilters_swm_files</td></tr>
<tr><td>Name: Tables (All Types)<br/>ID: esri_browseDialogFilters_tables_all</td></tr>
<tr><td>Name: Tables<br/>ID: esri_browseDialogFilters_tables_DataStoreCatalogServices</td></tr>
<tr><td>Name: dBASE Tables (DBF)<br/>ID: esri_browseDialogFilters_tables_dbase</td></tr>
<tr><td>Name: Tables for Geocode File<br/>ID: esri_browseDialogFilters_tables_geocode_file</td></tr>
<tr><td>Name: Task Files (ESRITASKS)<br/>ID: esri_browseDialogFilters_taskFiles</td></tr>
<tr><td>Name: Text Files (TXT, CSV, TAB)<br/>ID: esri_browseDialogFilters_textFiles</td></tr>
<tr><td>Name: Text Files (CSV)<br/>ID: esri_browseDialogFilters_textFiles_csv</td></tr>
<tr><td>Name: Text Files (TAB)<br/>ID: esri_browseDialogFilters_textFiles_tab</td></tr>
<tr><td>Name: Text Files (TXT)<br/>ID: esri_browseDialogFilters_textFiles_txt</td></tr>
<tr><td>Name: TIN Datasets<br/>ID: esri_browseDialogFilters_tinDatasets</td></tr>
<tr><td>Name: Toolboxes (All Types)<br/>ID: esri_browseDialogFilters_toolboxes</td></tr>
<tr><td>Name: Toolboxes (All Types)<br/>ID: esri_browseDialogFilters_toolboxes_new</td></tr>
<tr><td>Name: Python Toolboxes (PYT)<br/>ID: esri_browseDialogFilters_toolboxes_pyt</td></tr>
<tr><td>Name: Toolboxes (TBX)<br/>ID: esri_browseDialogFilters_toolboxes_tbxFile</td></tr>
<tr><td>Name: Tools<br/>ID: esri_browseDialogFilters_tools</td></tr>
<tr><td>Name: Camera Files (CAM, CSV, TXT)<br/>ID: esri_browseDialogFilters_uav_camera_files</td></tr>
<tr><td>Name: Variable Lists<br/>ID: esri_browseDialogFilters_variablelistFiles</td></tr>
<tr><td>Name: Video Files (AVI, MOV)<br/>ID: esri_browseDialogFilters_video_files</td></tr>
<tr><td>Name: Video Files (AVI)<br/>ID: esri_browseDialogFilters_video_files_avi</td></tr>
<tr><td>Name: Video Files (MOV)<br/>ID: esri_browseDialogFilters_video_files_mov</td></tr>
<tr><td>Name: Video Files (All Types)<br/>ID: esri_browseDialogFilters_video_fullMotion</td></tr>
<tr><td>Name: WCS Server Connections<br/>ID: esri_browseDialogFilters_wcsFiles</td></tr>
<tr><td>Name: Web Folder<br/>ID: esri_browseDialogFilters_webFolder</td></tr>
<tr><td>Name: WFS Server Connections<br/>ID: esri_browseDialogFilters_wfsFiles</td></tr>
<tr><td>Name: World File 3D<br/>ID: esri_browseDialogFilters_wld3Files</td></tr>
<tr><td>Name: World File<br/>ID: esri_browseDialogFilters_wldFiles</td></tr>
<tr><td>Name: WMS Server Connections<br/>ID: esri_browseDialogFilters_wmsFiles</td></tr>
<tr><td>Name: WMTS Server Connections<br/>ID: esri_browseDialogFilters_wmtsFiles</td></tr>
<tr><td>Name: Workspaces (All Types)<br/>ID: esri_browseDialogFilters_workspaces_all</td></tr>
<tr><td>Name: Workspaces (All Types)<br/>ID: esri_browseDialogFilters_workspaces_egdb_portalFeature_only</td></tr>
<tr><td>Name: World Files (WLD3/WLD)<br/>ID: esri_browseDialogFilters_worldFiles</td></tr>
<tr><td>Name: World 3D Files (WLD3)<br/>ID: esri_browseDialogFilters_worldFiles3D</td></tr>
<tr><td>Name: Virtual Reality Modeling Language File (WRL)<br/>ID: esri_browseDialogFilters_wrlFiles</td></tr>
<tr><td>Name: XML Files (XML)<br/>ID: esri_browseDialogFilters_xmlFiles</td></tr>
<tr><td>Name: XSLT Files (XSL, XSLT)<br/>ID: esri_browseDialogFilters_xslt_files</td></tr>
<tr><td>Name: ZIP Files (ZIP, Z)<br/>ID: esri_browseDialogFilters_zip_files</td></tr>
<tr><td>Name: ZLAS Files (ZLAS)<br/>ID: esri_browseDialogFilters_zlas_file</td></tr>
</table>

