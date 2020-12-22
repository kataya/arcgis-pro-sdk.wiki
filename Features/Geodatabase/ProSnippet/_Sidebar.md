[Home](../wiki)

### ProSnippets: Geodatabase


#### [Geodatabases and Datastores](ProSnippets-Geodatabase#geodatabases-and-datastores)

* [Opening a File Geodatabase given the path](ProSnippets-Geodatabase#opening-a-file-geodatabase-given-the-path)<br>
* [Opening an Enterprise Geodatabase using connection properties](ProSnippets-Geodatabase#opening-an-enterprise-geodatabase-using-connection-properties)<br>
* [Opening an Enterprise Geodatabase using sde file path](ProSnippets-Geodatabase#opening-an-enterprise-geodatabase-using-sde-file-path)<br>
* [Obtaining Geodatabase from Project Item](ProSnippets-Geodatabase#obtaining-geodatabase-from-project-item)<br>
* [Getting Database Connection Properties from a Connection File](ProSnippets-Geodatabase#getting-database-connection-properties-from-a-connection-file)<br>
* [Obtaining Geodatabase from FeatureLayer](ProSnippets-Geodatabase#obtaining-geodatabase-from-featurelayer)<br>
* [Executing SQL Statements](ProSnippets-Geodatabase#executing-sql-statements)<br>

#### [Definitions](ProSnippets-Geodatabase#definitions)

* [Obtaining Definition from Geodatabase](ProSnippets-Geodatabase#obtaining-definition-from-geodatabase)<br>
* [Obtaining List of Defintions from Geodatabase](ProSnippets-Geodatabase#obtaining-list-of-defintions-from-geodatabase)<br>
* [Obtaining Related Definitions from Geodatabase](ProSnippets-Geodatabase#obtaining-related-definitions-from-geodatabase)<br>
* [Getting a Table Definition from a Layer](ProSnippets-Geodatabase#getting-a-table-definition-from-a-layer)<br>

#### [Datasets](ProSnippets-Geodatabase#datasets)

* [Opening datasets from Geodatabase](ProSnippets-Geodatabase#opening-datasets-from-geodatabase)<br>
* [Checking for the existence of a Table](ProSnippets-Geodatabase#checking-for-the-existence-of-a-table)<br>
* [Checking for the existence of a Feature Class](ProSnippets-Geodatabase#checking-for-the-existence-of-a-feature-class)<br>
* [Opening RelationshipClass between two Tables](ProSnippets-Geodatabase#opening-relationshipclass-between-two-tables)<br>
* [Obtaining related Feature Classes from a Relationship Class](ProSnippets-Geodatabase#obtaining-related-feature-classes-from-a-relationship-class)<br>
* [Opening a FeatureClass from a ShapeFile Datastore](ProSnippets-Geodatabase#opening-a-featureclass-from-a-shapefile-datastore)<br>

#### [Queries](ProSnippets-Geodatabase#queries)

* [Searching a Table using QueryFilter](ProSnippets-Geodatabase#searching-a-table-using-queryfilter)<br>
* [Searching a Table for non-Latin characters](ProSnippets-Geodatabase#searching-a-table-for-non-latin-characters)<br>
* [Searching a Table using a set of ObjectIDs](ProSnippets-Geodatabase#searching-a-table-using-a-set-of-objectids)<br>
* [Searching a FeatureClass using SpatialQueryFilter](ProSnippets-Geodatabase#searching-a-featureclass-using-spatialqueryfilter)<br>
* [Selecting Rows from a Table](ProSnippets-Geodatabase#selecting-rows-from-a-table)<br>
* [Selecting Features from a FeatureClass](ProSnippets-Geodatabase#selecting-features-from-a-featureclass)<br>
* [Gets the count of how many rows are currently in a Table](ProSnippets-Geodatabase#gets-the-count-of-how-many-rows-are-currently-in-a-table)<br>
* [Gets the feature count of a layer](ProSnippets-Geodatabase#gets-the-feature-count-of-a-layer)<br>
* [Sorting a Table](ProSnippets-Geodatabase#sorting-a-table)<br>
* [Calculating Statistics on a Table](ProSnippets-Geodatabase#calculating-statistics-on-a-table)<br>
* [Evaluating a QueryDef on a single table](ProSnippets-Geodatabase#evaluating-a-querydef-on-a-single-table)<br>
* [Evaluating a QueryDef on a Join using WHERE Clause](ProSnippets-Geodatabase#evaluating-a-querydef-on-a-join-using-where-clause)<br>
* [Evaluating a QueryDef on a OUTER JOIN](ProSnippets-Geodatabase#evaluating-a-querydef-on-a-outer-join)<br>
* [Evaluating a QueryDef on a INNER join](ProSnippets-Geodatabase#evaluating-a-querydef-on-a-inner-join)<br>
* [Evaluating a QueryDef on a nested (INNER & OUTER) join](ProSnippets-Geodatabase#evaluating-a-querydef-on-a-nested-inner--outer-join)<br>
* [Create Default QueryDescription for a Database table and obtain the ArcGIS.Core.Data.Table for the QueryDescription](ProSnippets-Geodatabase#create-default-querydescription-for-a-database-table-and-obtain-the-arcgiscoredatatable-for-the-querydescription)<br>
* [Create QueryDescription from a custom query for a Database table](ProSnippets-Geodatabase#create-querydescription-from-a-custom-query-for-a-database-table)<br>
* [Create QueryDescription from a join query where there is no non-nullable unique id column](ProSnippets-Geodatabase#create-querydescription-from-a-join-query-where-there-is-no-non-nullable-unique-id-column)<br>
* [Create QueryDescription from a query for a Database table which has more than one shape type](ProSnippets-Geodatabase#create-querydescription-from-a-query-for-a-database-table-which-has-more-than-one-shape-type)<br>
* [Create QueryDescription from a query for an SQLite Database table](ProSnippets-Geodatabase#create-querydescription-from-a-query-for-an-sqlite-database-table)<br>
* [Using SQLSyntax to form platform agnostic queries](ProSnippets-Geodatabase#using-sqlsyntax-to-form-platform-agnostic-queries)<br>
* [Joining a file geodatabase feature class to an Oracle database query layer feature class with a virtual relationship class](ProSnippets-Geodatabase#joining-a-file-geodatabase-feature-class-to-an-oracle-database-query-layer-feature-class-with-a-virtual-relationship-class)<br>
* [Joining two tables from different geodatabases](ProSnippets-Geodatabase#joining-two-tables-from-different-geodatabases)<br>
* [Creating a QueryTable using a query which joins two versioned tables in a geodatabase](ProSnippets-Geodatabase#creating-a-querytable-using-a-query-which-joins-two-versioned-tables-in-a-geodatabase)<br>
* [Checking a field value for null](ProSnippets-Geodatabase#checking-a-field-value-for-null)<br>
* [Get domain string from a field](ProSnippets-Geodatabase#get-domain-string-from-a-field)<br>

#### [Editing](ProSnippets-Geodatabase#editing)

* [Creating a Row](ProSnippets-Geodatabase#creating-a-row)<br>
* [Creating a Feature](ProSnippets-Geodatabase#creating-a-feature)<br>
* [Modifying a Row](ProSnippets-Geodatabase#modifying-a-row)<br>
* [Modifying a Feature](ProSnippets-Geodatabase#modifying-a-feature)<br>
* [Writing a value into a Guid column](ProSnippets-Geodatabase#writing-a-value-into-a-guid-column)<br>
* [Deleting a Row/Feature](ProSnippets-Geodatabase#deleting-a-rowfeature)<br>
* [Obtaining a memory stream to modify or create Attachment data](ProSnippets-Geodatabase#obtaining-a-memory-stream-to-modify-or-create-attachment-data)<br>
* [Adding Attachments](ProSnippets-Geodatabase#adding-attachments)<br>
* [Updating Attachments](ProSnippets-Geodatabase#updating-attachments)<br>
* [Deleting Attachments](ProSnippets-Geodatabase#deleting-attachments)<br>
* [Writing a Blob field](ProSnippets-Geodatabase#writing-a-blob-field)<br>
* [Reading a Blob field](ProSnippets-Geodatabase#reading-a-blob-field)<br>
* [Getting Rows related by RelationshipClass](ProSnippets-Geodatabase#getting-rows-related-by-relationshipclass)<br>
* [Creating a Relationship](ProSnippets-Geodatabase#creating-a-relationship)<br>
* [Deleting a Relationship](ProSnippets-Geodatabase#deleting-a-relationship)<br>
* [Using an Insert Cursor](ProSnippets-Geodatabase#using-an-insert-cursor)<br>

#### [Versioning](ProSnippets-Geodatabase#versioning)

* [Connecting to a Version](ProSnippets-Geodatabase#connecting-to-a-version)<br>
* [Reconciling and Posting a Version with its Parent](ProSnippets-Geodatabase#reconciling-and-posting-a-version-with-its-parent)<br>
* [Working with Versions](ProSnippets-Geodatabase#working-with-versions)<br>
* [Working with the Default Version](ProSnippets-Geodatabase#working-with-the-default-version)<br>
* [Creating a Version](ProSnippets-Geodatabase#creating-a-version)<br>
* [Partial Posting](ProSnippets-Geodatabase#partial-posting)<br>

#### [DDL](ProSnippets-Geodatabase#ddl)

* [Creating a Table](ProSnippets-Geodatabase#creating-a-table)<br>
* [Creating a feature class](ProSnippets-Geodatabase#creating-a-feature-class)<br>
* [Deleting a Table](ProSnippets-Geodatabase#deleting-a-table)<br>
* [Deleting a Feature Class](ProSnippets-Geodatabase#deleting-a-feature-class)<br>
* [Creating a File Geodatabase](ProSnippets-Geodatabase#creating-a-file-geodatabase)<br>
* [Deleting a File Geodatabase](ProSnippets-Geodatabase#deleting-a-file-geodatabase)<br>

