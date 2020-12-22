[Home](../wiki)

### ProSnippets: C# / Visual Basic

* [2.0 Migration for c#](ProSnippets-Migrating-to-2.0)  
* [2.0 Migration for Visual Basic](ProSnippets-Migrating-to-2.0-vb)  
* [1.4 ProSnippet Migration](ProSnippets-1.4-ProSnippet-Migration)  


--------------------------

**Content**

* [New project with specified name](#new-project-with-specified-name)<br>
* [New project using a particular template](#new-project-using-a-particular-template)<br>
* [Adds item to the current project](#adds-item-to-the-current-project)<br>
* [How to add a new map to a project](#how-to-add-a-new-map-to-a-project)<br>
* [Get all the project items](#get-all-the-project-items)<br>
* [Gets a specific folder connection](#gets-a-specific-folder-connection)<br>
* [Remove a specific folder connection](#remove-a-specific-folder-connection)<br>
* [Search project for a specific item](#search-project-for-a-specific-item)<br>
* [Get Item Categories](#get-item-categories)<br>
* [Using Item Categories](#using-item-categories)<br>
* [Method to Return The Default Template Folder](#method-to-return-the-default-template-folder)<br>
* [Get The List of Installed Templates](#get-the-list-of-installed-templates)<br>
* [Create Project With Template](#create-project-with-template)<br>

--------------------------

**Geodatabase**

* [Obtaining related Feature Classes from a Relationship Class](#obtaining-related-feature-classes-from-a-relationship-class)<br>
* [Opening a File Geodatabase given the path](#opening-a-file-geodatabase-given-the-path)<br>
* [Opening an Enterprise Geodatabase using connection properties](#opening-an-enterprise-geodatabase-using-connection-properties)<br>
* [Opening an Enterprise Geodatabase using sde file path](#opening-an-enterprise-geodatabase-using-sde-file-path)<br>
* [Obtaining Geodatabase from Project Item](#obtaining-geodatabase-from-project-item)<br>
* [Obtaining Geodatabase from FeatureLayer](#obtaining-geodatabase-from-featurelayer)<br>
* [Opening datasets from Geodatabase](#opening-datasets-from-geodatabase)<br>
* [Obtaining Definition from Geodatabase](#obtaining-definition-from-geodatabase)<br>
* [Obtaining List of Defintions from Geodatabase](#obtaining-list-of-defintions-from-geodatabase)<br>
* [Obtaining Related Defintions from Geodatabase](#obtaining-related-defintions-from-geodatabase)<br>
* [Searching a Table using QueryFilter](#searching-a-table-using-queryfilter)<br>
* [Searching a FeatureClass using SpatialQueryFilter](#searching-a-featureclass-using-spatialqueryfilter)<br>
* [Selecting Rows from a Table](#selecting-rows-from-a-table)<br>
* [Selecting Features from a FeatureClass](#selecting-features-from-a-featureclass)<br>
* [Creating a Row](#creating-a-row)<br>
* [Creating a Feature](#creating-a-feature)<br>
* [Modifying a Row](#modifying-a-row)<br>
* [Modifying a Feature](#modifying-a-feature)<br>
* [Deleting a Row/Feature](#deleting-a-row-feature)<br>
* [Obtaining a memory stream to modify or create Attachment data](#obtaining-a-memory-stream-to-modify-or-create-attachment-data)<br>
* [Adding Attachments](#adding-attachments)<br>
* [Updating Attachments](#updating-attachments)<br>
* [Deleting Attachments](#deleting-attachments)<br>
* [Working with Versions](#working-with-versions)<br>
* [Getting Rows related by RelationshipClass](#getting-rows-related-by-relationshipclass)<br>
* [Creating a Relationship](#creating-a-relationship)<br>
* [Deleting a Relationship](#deleting-a-relationship)<br>
* [Evaluating a QueryDef on a single table](#evaluating-a-querydef-on-a-single-table)<br>
* [Evaluating a QueryDef on a Join using WHERE Clause](#evaluating-a-querydef-on-a-join-using-where-clause)<br>
* [Evaluating a QueryDef on a OUTER JOIN](#evaluating-a-querydef-on-a-outer-join)<br>
* [Opening a FeatureClass from a ShapeFile Datastore](#opening-a-featureclass-from-a-shapefile-datastore)<br>
* [Create Default QueryDescription for a Database table and obtain the ArcGIS.Core.Data.Table for the QueryDescription](#create-default-querydescription-for-a-database-table-and-obtain-the-arcgis-core-data-table-for-the-querydescription)<br>
* [Create QueryDescription from a custom query for a Database table](#create-querydescription-from-a-custom-query-for-a-database-table)<br>
* [Create QueryDescription from a join query where there is no non-nullable unique id column](#create-querydescription-from-a-join-query-where-there-is-no-non-nullable-unique-id-column)<br>
* [Create QueryDescription from a query for a Database table which has more than one shape type](#create-querydescription-from-a-query-for-a-database-table-which-has-more-than-one-shape-type)<br>
* [Create QueryDescription from a query for a SQLite Database table](#create-querydescription-from-a-query-for-a-sqlite-database-table)<br>
* [Using SQLSyntax to form platform agnostic queries](#using-sqlsyntax-to-form-platform-agnostic-queries)<br>
* [Joining a file geodatabase feature class to an Oracle database query layer feature class with a virtual relationship class](#joining-a-file-geodatabase-feature-class-to-an-oracle-database-query-layer-feature-class-with-a-virtual-relationship-class)<br>
* [Creating a QueryTable using a query which joins two versioned tables in a geodatabase](#creating-a-querytable-using-a-query-which-joins-two-versioned-tables-in-a-geodatabase)<br>

--------------------------

**Geometry**

* [Construct a SpatialReference - from a Well Known ID](#construct-a-spatialreference-from-a-well-known-id)<br>
* [Construct a SpatialReference - from a string](#construct-a-spatialreference-from-a-string)<br>
* [Construct a SpatialReference with a vertical coordinate system - from Well Known IDs](#construct-a-spatialreference-with-a-vertical-coordinate-system-from-well-known-ids)<br>
* [Construct a SpatialReference with a verical coordinate system - from a string](#construct-a-spatialreference-with-a-verical-coordinate-system-from-a-string)<br>
* [SpatialReference Properties](#spatialreference-properties)<br>
* [Builder Properties](#builder-properties)<br>
* [Construct a MapPoint](#construct-a-mappoint)<br>
* [MapPoint Builder Properties](#mappoint-builder-properties)<br>
* [Construct a Polyline - from an enumeration of MapPoints](#construct-a-polyline-from-an-enumeration-of-mappoints)<br>
* [Get the points of a Polyline](#get-the-points-of-a-polyline)<br>
* [Reverse the order of points in a Polyline](#reverse-the-order-of-points-in-a-polyline)<br>
* [Build a multi-part Polyline](#build-a-multi-part-polyline)<br>
* [Split Polyline at distance](#split-polyline-at-distance)<br>
* [Construct a Polygon - from an enumeration of MapPoints](#construct-a-polygon-from-an-enumeration-of-mappoints)<br>
* [Get the points of a Polygon](#get-the-points-of-a-polygon)<br>
* [Build a donut polygon](#build-a-donut-polygon)<br>
* [Construct an Envelope](#construct-an-envelope)<br>
* [Expand an Envelope](#expand-an-envelope)<br>
* [Construct a Multipoint - from an enumeration of MapPoints](#construct-a-multipoint-from-an-enumeration-of-mappoints)<br>
* [Modify the points of a Multipoint](#modify-the-points-of-a-multipoint)<br>
* [Construct a LineSegment using two MapPoints](#construct-a-linesegment-using-two-mappoints)<br>
* [Construct a Cubic Bezier - from Coordinates](#construct-a-cubic-bezier-from-coordinates)<br>
* [Construct a Cubic Bezier - from MapPoints](#construct-a-cubic-bezier-from-mappoints)<br>
* [Construct a Cubic Bezier - from an enumeration of MapPoints](#construct-a-cubic-bezier-from-an-enumeration-of-mappoints)<br>
* [Cubic Bezier Builder Properties](#cubic-bezier-builder-properties)<br>
* [Construct a Circular Arc - using an interior point](#construct-a-circular-arc-using-an-interior-point)<br>
* [Construct a Circular Arc - using a chord length and bearing](#construct-a-circular-arc-using-a-chord-length-and-bearing)<br>
* [Construct a Circular Arc - using a center point and orientation](#construct-a-circular-arc-using-a-center-point-and-orientation)<br>
* [Construct a Circle](#construct-a-circle)<br>
* [Construct an Ellipse](#construct-an-ellipse)<br>
* [Elliptic Arc Builder Properties](#elliptic-arc-builder-properties)<br>
* [Get the outermost rings of a polygon](#get-the-outermost-rings-of-a-polygon)<br>
* [Retrieve Geometry from Geodatabase](#retrieve-geometry-from-geodatabase)<br>
* [Import and Export Geometries to Well Known Text](#import-and-export-geometries-to-well-known-text)<br>
* [Import and Export Geometries to Well Known Binary](#import-and-export-geometries-to-well-known-binary)<br>
* [Import and Export Geometries to EsriShape](#import-and-export-geometries-to-esrishape)<br>
* [Import and Export Geometries to JSON](#import-and-export-geometries-to-json)<br>
* [Determine area of a polygon](#determine-area-of-a-polygon)<br>
* [Determine the boundary of a multi-part Polygon](#determine-the-boundary-of-a-multi-part-polygon)<br>
* [Buffer a MapPoint](#buffer-a-mappoint)<br>
* [Buffer a Circular Arc](#buffer-a-circular-arc)<br>
* [Buffer multiple MapPoints](#buffer-multiple-mappoints)<br>
* [Buffer many different Geometry Types](#buffer-many-different-geometry-types)<br>
* [Interpolate Z values on a polyline](#interpolate-z-values-on-a-polyline)<br>
* [Interpolate M values on a polygon](#interpolate-m-values-on-a-polygon)<br>
* [Center an envelope around X,Y](#center-an-envelope-around-x-y)<br>
* [Find the centroid of geometries](#find-the-centroid-of-geometries)<br>
* [Clip a Polyline](#clip-a-polyline)<br>
* [Clip a Polyline by a Polygon](#clip-a-polyline-by-a-polygon)<br>
* [Polygon contains MapPoints, Polylines, Polygons](#polygon-contains-mappoints-polylines-polygons)<br>
* [Determine convex hull](#determine-convex-hull)<br>
* [Determine if two geometries cross](#determine-if-two-geometries-cross)<br>
* [Cut a geometry with a polyline](#cut-a-geometry-with-a-polyline)<br>
* [Densify By Length](#densify-by-length)<br>
* [Difference between two Polygons](#difference-between-two-polygons)<br>
* [Determine if two Geometries are disjoint](#determine-if-two-geometries-are-disjoint)<br>
* [Determine distance between two Geometries](#determine-distance-between-two-geometries)<br>
* [Determine 3D distance between two Geometries](#determine-3d-distance-between-two-geometries)<br>
* [Expand envelopes](#expand-envelopes)<br>
* [Extend a polyline](#extend-a-polyline)<br>
* [GeodesicBuffer](#geodesicbuffer)<br>
* [GeodeticDensifyByDeviation - polyline](#geodeticdensifybydeviation-polyline)<br>
* [GeodeticDensifyByLength - polygon](#geodeticdensifybylength-polygon)<br>
* [GeodesicEllipse](#geodesicellipse)<br>
* [Perform Geodetic Move on a set of MapPoints](#perform-geodetic-move-on-a-set-of-mappoints)<br>
* [GeodesicSector](#geodesicsector)<br>
* [Retrieve coordinate systems](#retrieve-coordinate-systems)<br>
* [Get Sub-curve of a polyline or polygon](#get-sub-curve-of-a-polyline-or-polygon)<br>
* [Intersection between two Polylines](#intersection-between-two-polylines)<br>
* [Intersection between two Polygons](#intersection-between-two-polygons)<br>
* [Determine label point for a Polygon](#determine-label-point-for-a-polygon)<br>
* [Move a MapPoint](#move-a-mappoint)<br>
* [Move a z-aware MapPoint](#move-a-z-aware-mappoint)<br>
* [Move a Polyline](#move-a-polyline)<br>
* [MovePointAlongLine](#movepointalongline)<br>
* [Nearest Point versus Nearest Vertex](#nearest-point-versus-nearest-vertex)<br>
* [Determine Nearest Point in 3D](#determine-nearest-point-in-3d)<br>
* [Determine if geometries overlap](#determine-if-geometries-overlap)<br>
* [Project from WGS84 to WebMercator](#project-from-wgs84-to-webmercator)<br>
* [Project from WGS84](#project-from-wgs84)<br>
* [QueryPointAndDistance](#querypointanddistance)<br>
* [Determine relationship between two geometries](#determine-relationship-between-two-geometries)<br>
* [Replace NaN Zs in a polygon](#replace-nan-zs-in-a-polygon)<br>
* [Reverse the order of points in a Polygon](#reverse-the-order-of-points-in-a-polygon)<br>
* [Rotate a MapPoint](#rotate-a-mappoint)<br>
* [Rotate a Polyline](#rotate-a-polyline)<br>
* [Set all Zs in a polyline](#set-all-zs-in-a-polyline)<br>
* [Calculate area of geometry on surface of Earth's ellipsoid - ShapePreservingArea](#calculate-area-of-geometry-on-surface-of-earth-s-ellipsoid-shapepreservingarea)<br>
* [Calculate length of geometry on surface of Earth's ellipsoid - ShapePreservingLength](#calculate-length-of-geometry-on-surface-of-earth-s-ellipsoid-shapepreservinglength)<br>
* [Scale a geometry](#scale-a-geometry)<br>
* [Simplify a polyline with intersections, overlaps](#simplify-a-polyline-with-intersections-overlaps)<br>
* [Polygon touches another Polygon](#polygon-touches-another-polygon)<br>
* [Union two MapPoints - creates a Multipoint](#union-two-mappoints-creates-a-multipoint)<br>
* [Union two Polygons](#union-two-polygons)<br>
* [Union many Polylines](#union-many-polylines)<br>
* [Union many Polygons](#union-many-polygons)<br>
* [MapPoints, Polylines, Polygons within Polygon](#mappoints-polylines-polygons-within-polygon)<br>
* [Create Projection Transformation](#create-projection-transformation)<br>
* [MapPoint - GeoCoordinateString Conversion](#mappoint-geocoordinatestring-conversion)<br>

--------------------------

**Geoprocessing**

* [Get Geoprocessing project items](#get-geoprocessing-project-items)<br>

--------------------------

**Layouts**

* [Retrieve layout project items](#retrieve-layout-project-items)<br>
* [Update Text Element properties](#update-text-element-properties)<br>
* [Update a picture element](#update-a-picture-element)<br>
* [Lock an element](#lock-an-element)<br>
* [Clone an element](#clone-an-element)<br>
* [Access map frame and map bookmarks from Layout](#access-map-frame-and-map-bookmarks-from-layout)<br>
* [Export a layout](#export-a-layout)<br>
* [Export a map frame](#export-a-map-frame)<br>
* [Export the active Mapview](#export-the-active-mapview)<br>

--------------------------

**MapAuthoring**

* [How to create a new style](#how-to-create-a-new-style)<br>
* [How to add a style to project](#how-to-add-a-style-to-project)<br>
* [How to remove a style from project](#how-to-remove-a-style-from-project)<br>
* [How to determine if a style can be upgraded](#how-to-determine-if-a-style-can-be-upgraded)<br>
* [How to determine if a style is read-only](#how-to-determine-if-a-style-is-read-only)<br>
* [How to determine if a style is current](#how-to-determine-if-a-style-is-current)<br>
* [How to upgrade a style](#how-to-upgrade-a-style)<br>
* [How to construct a point symbol of a specific color and size](#how-to-construct-a-point-symbol-of-a-specific-color-and-size)<br>
* [How to construct a point symbol of a specific color, size and shape](#how-to-construct-a-point-symbol-of-a-specific-color-size-and-shape)<br>
* [How to construct a point symbol from a marker](#how-to-construct-a-point-symbol-from-a-marker)<br>
* [How to construct a point symbol from a file on disk](#how-to-construct-a-point-symbol-from-a-file-on-disk)<br>
* [How to construct a polygon symbol of specific color and fill style](#how-to-construct-a-polygon-symbol-of-specific-color-and-fill-style)<br>
* [How to construct a polygon symbol of specific color, fill style and outline](#how-to-construct-a-polygon-symbol-of-specific-color-fill-style-and-outline)<br>
* [How to construct a polygon symbol without an outline](#how-to-construct-a-polygon-symbol-without-an-outline)<br>
* [How to construct a line symbol of specific color, size and line style](#how-to-construct-a-line-symbol-of-specific-color-size-and-line-style)<br>
* [How to construct a line symbol from a stroke](#how-to-construct-a-line-symbol-from-a-stroke)<br>
* [How to construct a multilayer line symbol with circle markers on the line ends](#how-to-construct-a-multilayer-line-symbol-with-circle-markers-on-the-line-ends)<br>
* [How to construct a multilayer line symbol with an arrow head on the end](#how-to-construct-a-multilayer-line-symbol-with-an-arrow-head-on-the-end)<br>
* [How to get symbol reference from a symbol](#how-to-get-symbol-reference-from-a-symbol)<br>
* [How to search for point symbols in a style](#how-to-search-for-point-symbols-in-a-style)<br>
* [How to search for line symbols in a style](#how-to-search-for-line-symbols-in-a-style)<br>
* [How to search for polygon symbols in a style](#how-to-search-for-polygon-symbols-in-a-style)<br>
* [How to search for colors in a style](#how-to-search-for-colors-in-a-style)<br>
* [How to search for color ramps in a style](#how-to-search-for-color-ramps-in-a-style)<br>
* [How to search for north arrows in a style](#how-to-search-for-north-arrows-in-a-style)<br>
* [How to search for scale bars in a style](#how-to-search-for-scale-bars-in-a-style)<br>
* [How to search for label placements in a style](#how-to-search-for-label-placements-in-a-style)<br>
* [How to apply a point symbol from a style to a feature layer](#how-to-apply-a-point-symbol-from-a-style-to-a-feature-layer)<br>
* [How to apply a color ramp from a style to a feature layer](#how-to-apply-a-color-ramp-from-a-style-to-a-feature-layer)<br>
* [Create a new map with a default basemap layer](#create-a-new-map-with-a-default-basemap-layer)<br>
* [Open a webmap](#open-a-webmap)<br>
* [Get Map Panes](#get-map-panes)<br>
* [Create and add a layer to the active map](#create-and-add-a-layer-to-the-active-map)<br>
* [Create a feature layer with class breaks renderer with defaults](#create-a-feature-layer-with-class-breaks-renderer-with-defaults)<br>
* [Create a feature layer with class breaks renderer](#create-a-feature-layer-with-class-breaks-renderer)<br>
* [Set unique value renderer to the selected feature layer of the active map](#set-unique-value-renderer-to-the-selected-feature-layer-of-the-active-map)<br>
* [Create a query layer](#create-a-query-layer)<br>
* [Create a raster layer](#create-a-raster-layer)<br>
* [Update the raster colorizer on a raster layer](#update-the-raster-colorizer-on-a-raster-layer)<br>
* [Update the RGB colorizer on a raster layer](#update-the-rgb-colorizer-on-a-raster-layer)<br>
* [Create a mosaic layer](#create-a-mosaic-layer)<br>
* [Update the sort order (mosaic method) on a mosaic layer](#update-the-sort-order-mosaic-method-on-a-mosaic-layer)<br>
* [Update the resolve overlap (mosaic operator) on a mosaic layer](#update-the-resolve-overlap-mosaic-operator-on-a-mosaic-layer)<br>
* [Create an image service layer](#create-an-image-service-layer)<br>
* [Update the raster colorizer on an image service layer](#update-the-raster-colorizer-on-an-image-service-layer)<br>
* [Update the RGB colorizer on an image service layer](#update-the-rgb-colorizer-on-an-image-service-layer)<br>
* [Update the sort order (mosaic method) on an image service layer](#update-the-sort-order-mosaic-method-on-an-image-service-layer)<br>
* [Update the resolve overlap (mosaic operator) on an image service layer](#update-the-resolve-overlap-mosaic-operator-on-an-image-service-layer)<br>
* [Create a Heatmap Renderer](#create-a-heatmap-renderer)<br>
* [Create an Unclassed Renderer](#create-an-unclassed-renderer)<br>
* [Create a Proportion Renderer with max and min symbol size capped](#create-a-proportion-renderer-with-max-and-min-symbol-size-capped)<br>
* [Create a True Proportion Renderer](#create-a-true-proportion-renderer)<br>
* [Enable labeling on a layer](#enable-labeling-on-a-layer)<br>
* [Access the display field for a layer](#access-the-display-field-for-a-layer)<br>
* [Find connected attribute field for rotation](#find-connected-attribute-field-for-rotation)<br>
* [Toggle "Scale layer symbols when reference scale is set"](#toggle-scale-layer-symbols-when-reference-scale-is-set)<br>
* [Set the layer cache](#set-the-layer-cache)<br>
* [Change the layer selection color](#change-the-layer-selection-color)<br>

--------------------------

**MapExploration**

* [Flash selected features](#flash-selected-features)<br>
* [Show a custom pop-up](#show-a-custom-pop-up)<br>
* [Project camera into a new spatial reference](#project-camera-into-a-new-spatial-reference)<br>
* [Graphic Overlay](#graphic-overlay)<br>
* [Change symbol for a sketch tool](#change-symbol-for-a-sketch-tool)<br>

--------------------------

**Tasks**

* [Retrieve all the Task Items in a Project](#retrieve-all-the-task-items-in-a-project)<br>
* [Open a Project Task Item](#open-a-project-task-item)<br>
* [Close a Task Item](#close-a-task-item)<br>
* [Export a Task Item](#export-a-task-item)<br>

--------------------------

**Sharing**

* [ArcGISPortalManager: Get a portal and Sign In, Set it Active](#arcgisportalmanager-get-a-portal-and-sign-in-set-it-active)<br>
* [ArcGISPortalManager:Listen for the Portal Events](#arcgisportalmanager-listen-for-the-portal-events)<br>
* [EsriHttpClient: Get the Current signed on User](#esrihttpclient-get-the-current-signed-on-user)<br>
* [Get the Groups for the Current Signed on User](#get-the-groups-for-the-current-signed-on-user)<br>
* [EsriHttpClient: Query for esri content on the active Portal](#esrihttpclient-query-for-esri-content-on-the-active-portal)<br>
* [EsriHttpClient: Get a Web Map for the Current User and Add it to Pro](#esrihttpclient-get-a-web-map-for-the-current-user-and-add-it-to-pro)<br>
* [EsriHttpClient: Get a Service Layer and Add it to Pro](#esrihttpclient-get-a-service-layer-and-add-it-to-pro)<br>
