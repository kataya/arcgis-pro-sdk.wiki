[Home](../wiki)

### ProSnippets: Geometry


#### [SpatialReference](ProSnippets-Geometry#spatialreference)

* [Construct a SpatialReference - from a well-known ID](ProSnippets-Geometry#construct-a-spatialreference---from-a-well-known-id)<br>
* [Construct a SpatialReference - from a string](ProSnippets-Geometry#construct-a-spatialreference---from-a-string)<br>
* [Use WGS84 SpatialReference](ProSnippets-Geometry#use-wgs84-spatialreference)<br>
* [Construct a SpatialReference with a vertical coordinate system - from well-known IDs](ProSnippets-Geometry#construct-a-spatialreference-with-a-vertical-coordinate-system---from-well-known-ids)<br>
* [Construct a SpatialReference with a vertical coordinate system - from a string](ProSnippets-Geometry#construct-a-spatialreference-with-a-vertical-coordinate-system---from-a-string)<br>
* [Construct a SpatialReference with a custom PCS - from a string](ProSnippets-Geometry#construct-a-spatialreference-with-a-custom-pcs---from-a-string)<br>
* [SpatialReference Properties](ProSnippets-Geometry#spatialreference-properties)<br>
* [Import and Export Spatial Reference](ProSnippets-Geometry#import-and-export-spatial-reference)<br>
* [Determine grid convergence for a SpatialReference at a given point](ProSnippets-Geometry#determine-grid-convergence-for-a-spatialreference-at-a-given-point)<br>
* [Datum](ProSnippets-Geometry#datum)<br>
* [SpatialReference Datum and datum properties](ProSnippets-Geometry#spatialreference-datum-and-datum-properties)<br>

#### [Coordinate3D](ProSnippets-Geometry#coordinate3d)

* [Vector Polar Coordinates](ProSnippets-Geometry#vector-polar-coordinates)<br>
* [Getting vector inclination](ProSnippets-Geometry#getting-vector-inclination)<br>
* [Getting vector azimuth](ProSnippets-Geometry#getting-vector-azimuth)<br>
* [Vector Operations](ProSnippets-Geometry#vector-operations)<br>

#### [Builder Properties](ProSnippets-Geometry#builder-properties)

* [Builder Properties](ProSnippets-Geometry#builder-properties)<br>

#### [MapPoint](ProSnippets-Geometry#mappoint)

* [Construct a MapPoint](ProSnippets-Geometry#construct-a-mappoint)<br>
* [MapPoint Builder Properties](ProSnippets-Geometry#mappoint-builder-properties)<br>
* [MapPoint IsEqual](ProSnippets-Geometry#mappoint-isequal)<br>
* [Zoom to a specified point](ProSnippets-Geometry#zoom-to-a-specified-point)<br>

#### [Polyline](ProSnippets-Geometry#polyline)

* [Construct a Polyline - from an enumeration of MapPoints](ProSnippets-Geometry#construct-a-polyline---from-an-enumeration-of-mappoints)<br>
* [Get the points of a Polyline](ProSnippets-Geometry#get-the-points-of-a-polyline)<br>
* [Get the parts of a Polyline](ProSnippets-Geometry#get-the-parts-of-a-polyline)<br>
* [Enumerate the parts of a Polyline](ProSnippets-Geometry#enumerate-the-parts-of-a-polyline)<br>
* [Reverse the order of points in a Polyline](ProSnippets-Geometry#reverse-the-order-of-points-in-a-polyline)<br>
* [Get the segments of a Polyline](ProSnippets-Geometry#get-the-segments-of-a-polyline)<br>
* [Build a multi-part Polyline](ProSnippets-Geometry#build-a-multi-part-polyline)<br>
* [StartPoint of a Polyline](ProSnippets-Geometry#startpoint-of-a-polyline)<br>
* [Construct a Clothoid by Angle](ProSnippets-Geometry#construct-a-clothoid-by-angle)<br>
* [Construct a Clothoid by Length](ProSnippets-Geometry#construct-a-clothoid-by-length)<br>
* [Split Polyline at distance](ProSnippets-Geometry#split-polyline-at-distance)<br>

#### [Polygon](ProSnippets-Geometry#polygon)

* [Construct a Polygon - from an enumeration of MapPoints](ProSnippets-Geometry#construct-a-polygon---from-an-enumeration-of-mappoints)<br>
* [Construct a Polygon - from an Envelope](ProSnippets-Geometry#construct-a-polygon---from-an-envelope)<br>
* [Get the points of a Polygon](ProSnippets-Geometry#get-the-points-of-a-polygon)<br>
* [Get the parts of a Polygon](ProSnippets-Geometry#get-the-parts-of-a-polygon)<br>
* [Enumerate the parts of a Polygon](ProSnippets-Geometry#enumerate-the-parts-of-a-polygon)<br>
* [Get the segments of a Polygon](ProSnippets-Geometry#get-the-segments-of-a-polygon)<br>
* [Build a donut polygon](ProSnippets-Geometry#build-a-donut-polygon)<br>
* [Create an N-sided regular polygon](ProSnippets-Geometry#create-an-n-sided-regular-polygon)<br>
* [Get the exterior rings of a polygon - polygon.GetExteriorRing](ProSnippets-Geometry#get-the-exterior-rings-of-a-polygon---polygongetexteriorring)<br>

#### [Envelope](ProSnippets-Geometry#envelope)

* [Construct an Envelope](ProSnippets-Geometry#construct-an-envelope)<br>
* [Construct an Envelope - from a JSON string](ProSnippets-Geometry#construct-an-envelope---from-a-json-string)<br>
* [Union two Envelopes](ProSnippets-Geometry#union-two-envelopes)<br>
* [Intersect two Envelopes](ProSnippets-Geometry#intersect-two-envelopes)<br>
* [Expand an Envelope](ProSnippets-Geometry#expand-an-envelope)<br>
* [Update Coordinates of an Envelope](ProSnippets-Geometry#update-coordinates-of-an-envelope)<br>

#### [Multipoint](ProSnippets-Geometry#multipoint)

* [Construct a Multipoint - from an enumeration of MapPoints](ProSnippets-Geometry#construct-a-multipoint---from-an-enumeration-of-mappoints)<br>
* [Modify the points of a Multipoint](ProSnippets-Geometry#modify-the-points-of-a-multipoint)<br>
* [Retrieve Points, 2D Coordinates, 3D Coordinates from a multipoint](ProSnippets-Geometry#retrieve-points-2d-coordinates-3d-coordinates-from-a-multipoint)<br>

#### [Line Segment](ProSnippets-Geometry#line-segment)

* [Construct a LineSegment using two MapPoints](ProSnippets-Geometry#construct-a-linesegment-using-two-mappoints)<br>
* [Alter LineSegment Coordinates](ProSnippets-Geometry#alter-linesegment-coordinates)<br>

#### [Cubic Bezier](ProSnippets-Geometry#cubic-bezier)

* [Construct a Cubic Bezier - from Coordinates](ProSnippets-Geometry#construct-a-cubic-bezier---from-coordinates)<br>
* [Construct a Cubic Bezier - from MapPoints](ProSnippets-Geometry#construct-a-cubic-bezier---from-mappoints)<br>
* [Construct a Cubic Bezier - from an enumeration of MapPoints](ProSnippets-Geometry#construct-a-cubic-bezier---from-an-enumeration-of-mappoints)<br>
* [Cubic Bezier Builder Properties](ProSnippets-Geometry#cubic-bezier-builder-properties)<br>
* [Cubic Bezier Properties](ProSnippets-Geometry#cubic-bezier-properties)<br>
* [Construct a Polyline - from a Cubic Bezier](ProSnippets-Geometry#construct-a-polyline---from-a-cubic-bezier)<br>

#### [Arc](ProSnippets-Geometry#arc)

* [Construct a Circular Arc - using an interior point](ProSnippets-Geometry#construct-a-circular-arc---using-an-interior-point)<br>
* [Construct a Circular Arc - using a chord length and bearing](ProSnippets-Geometry#construct-a-circular-arc---using-a-chord-length-and-bearing)<br>
* [Construct a Circular Arc - using a center point, angle and radius](ProSnippets-Geometry#construct-a-circular-arc---using-a-center-point-angle-and-radius)<br>
* [Construct a Circular Arc - using a center point and rotation angle](ProSnippets-Geometry#construct-a-circular-arc---using-a-center-point-and-rotation-angle)<br>
* [Construct a Circular Arc - using a center point and orientation](ProSnippets-Geometry#construct-a-circular-arc---using-a-center-point-and-orientation)<br>
* [Construct a Circular Arc - using two segments and radius](ProSnippets-Geometry#construct-a-circular-arc---using-two-segments-and-radius)<br>
* [Construct a Circle](ProSnippets-Geometry#construct-a-circle)<br>
* [Construct an Ellipse](ProSnippets-Geometry#construct-an-ellipse)<br>
* [Elliptic Arc Builder Properties](ProSnippets-Geometry#elliptic-arc-builder-properties)<br>
* [Elliptic Arc Properties](ProSnippets-Geometry#elliptic-arc-properties)<br>

#### [GeometryBag](ProSnippets-Geometry#geometrybag)

* [Construct GeometryBag](ProSnippets-Geometry#construct-geometrybag)<br>
* [Construct GeometryBag - from an enumeration of geometries](ProSnippets-Geometry#construct-geometrybag---from-an-enumeration-of-geometries)<br>
* [Construct GeometryBag - from JSON, Xml](ProSnippets-Geometry#construct-geometrybag---from-json-xml)<br>
* [Construct GeometryBag - adding or inserting an enumeration of geometries](ProSnippets-Geometry#construct-geometrybag---adding-or-inserting-an-enumeration-of-geometries)<br>

#### [Multipatch](ProSnippets-Geometry#multipatch)

* [Construct Multipatch via Extrusion of Polygon or Polyline](ProSnippets-Geometry#construct-multipatch-via-extrusion-of-polygon-or-polyline)<br>
* [Multipatch Properties](ProSnippets-Geometry#multipatch-properties)<br>
* [Construct Multipatch](ProSnippets-Geometry#construct-multipatch)<br>
* [Construct Multipatch via MultipatchBuilderEx](ProSnippets-Geometry#construct-multipatch-via-multipatchbuilderex)<br>
* [Construct Multipatch from another Multipatch](ProSnippets-Geometry#construct-multipatch-from-another-multipatch)<br>
* [Construct Multipoint from a 3D model file](ProSnippets-Geometry#construct-multipoint-from-a-3d-model-file)<br>
* [Create BasicMaterial](ProSnippets-Geometry#create-basicmaterial)<br>
* [Create BasicMaterial with JPEG texture](ProSnippets-Geometry#create-basicmaterial-with-jpeg-texture)<br>
* [Create BasicMaterial with Uncompressed texture](ProSnippets-Geometry#create-basicmaterial-with-uncompressed-texture)<br>
* [Get the texture image of a multipatch](ProSnippets-Geometry#get-the-texture-image-of-a-multipatch)<br>
* [Get the normal coordinate of a multipatch](ProSnippets-Geometry#get-the-normal-coordinate-of-a-multipatch)<br>
* [Get the normals of a multipatch](ProSnippets-Geometry#get-the-normals-of-a-multipatch)<br>
* [Get the material properties of a multipatch](ProSnippets-Geometry#get-the-material-properties-of-a-multipatch)<br>

#### [Multiparts](ProSnippets-Geometry#multiparts)

* [Get the individual parts of a multipart feature](ProSnippets-Geometry#get-the-individual-parts-of-a-multipart-feature)<br>
* [Get the outermost rings of a polygon](ProSnippets-Geometry#get-the-outermost-rings-of-a-polygon)<br>

#### [Retrieve Geometry from Geodatabase](ProSnippets-Geometry#retrieve-geometry-from-geodatabase)

* [Retrieve Geometry from Geodatabase](ProSnippets-Geometry#retrieve-geometry-from-geodatabase)<br>

#### [Import, Export Geometries](ProSnippets-Geometry#import-export-geometries)

* [Import and Export Geometries to well-known Text](ProSnippets-Geometry#import-and-export-geometries-to-well-known-text)<br>
* [Import and Export Geometries to well-known Binary](ProSnippets-Geometry#import-and-export-geometries-to-well-known-binary)<br>
* [Import and Export Geometries to EsriShape](ProSnippets-Geometry#import-and-export-geometries-to-esrishape)<br>
* [Import and Export Geometries to JSON](ProSnippets-Geometry#import-and-export-geometries-to-json)<br>
* [Import and Export Geometries to XML](ProSnippets-Geometry#import-and-export-geometries-to-xml)<br>

#### [Transformations](ProSnippets-Geometry#transformations)

* [Create Geographic Transformation](ProSnippets-Geometry#create-geographic-transformation)<br>
* [Create Composite Geographic Transformation](ProSnippets-Geometry#create-composite-geographic-transformation)<br>
* [Create Projection Transformation](ProSnippets-Geometry#create-projection-transformation)<br>
* [Create HV Datum Transformation](ProSnippets-Geometry#create-hv-datum-transformation)<br>
* [Create Composite HV Datum Transformation](ProSnippets-Geometry#create-composite-hv-datum-transformation)<br>
* [Determine Transformations](ProSnippets-Geometry#determine-transformations)<br>

#### [MapPoint GeoCoordinateString](ProSnippets-Geometry#mappoint-geocoordinatestring)

* [MapPoint - GeoCoordinateString Conversion](ProSnippets-Geometry#mappoint---geocoordinatestring-conversion)<br>

#### [AngularUnit](ProSnippets-Geometry#angularunit)

* [AngularUnit - Convert between degrees and radians](ProSnippets-Geometry#angularunit---convert-between-degrees-and-radians)<br>
* [AngularUnit - Create an AngularUnit with a factory code](ProSnippets-Geometry#angularunit---create-an-angularunit-with-a-factory-code)<br>
* [AngularUnit - Create a Custom AngularUnit](ProSnippets-Geometry#angularunit---create-a-custom-angularunit)<br>

#### [LinearUnit](ProSnippets-Geometry#linearunit)

* [LinearUnit - Convert between feet and meters](ProSnippets-Geometry#linearunit---convert-between-feet-and-meters)<br>
* [LinearUnit - Convert between centimeters and millimeters](ProSnippets-Geometry#linearunit---convert-between-centimeters-and-millimeters)<br>
* [LinearUnit - Create a LinearUnit with a factory code](ProSnippets-Geometry#linearunit---create-a-linearunit-with-a-factory-code)<br>
* [LinearUnit - Create a Custom LinearUnit](ProSnippets-Geometry#linearunit---create-a-custom-linearunit)<br>

#### [AreaUnit](ProSnippets-Geometry#areaunit)

* [AreaUnit - Convert between square feet and square meters](ProSnippets-Geometry#areaunit---convert-between-square-feet-and-square-meters)<br>
* [AreaUnit - Convert between hectares and acres](ProSnippets-Geometry#areaunit---convert-between-hectares-and-acres)<br>
* [AreaUnit - Convert between hectares and square miles](ProSnippets-Geometry#areaunit---convert-between-hectares-and-square-miles)<br>
* [AreaUnit - How many Square meters in various units](ProSnippets-Geometry#areaunit---how-many-square-meters-in-various-units)<br>
* [AreaUnit - Create an AreaUnit](ProSnippets-Geometry#areaunit---create-an-areaunit)<br>

