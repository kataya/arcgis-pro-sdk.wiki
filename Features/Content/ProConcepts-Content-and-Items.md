This ProConcepts will go cover content in Pro, its usage, and relevant API functionality.

 ```
Language:      C#
Subject:       Content
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          11/24/2020  
ArcGIS Pro:    2.7  
Visual Studio: 2017, 2019
 ```

********

**In this topic**

 * [Overview](#overview)
 * [Project Content](#project-content)
   * [Project Units](#project-units)
 * [Portal Content](#portal-content)
   * [Portal Items](#portal-items)
   * [Portal Folders](#portal-folders)
   * [Portal Groups](#portal-groups)
 * [External Content](#external-content)
 * [ItemFactory and AddItem](#itemfactory-and-additem)
 * [ItemFactory and Import](#itemfactory-and-import)
 * [Items and Factories](#items-and-factories)
 * [Getting Item Content](#getting-item-content)
   * [GetItems](#getitems)
   * [FindItem](#finditem)
 * [Item Metadata](#item-metadata)
 * [Catalog Context](#catalog-context)
   * [Getting Selected Items](#getting-selected-items)
   * [Selecting Items](#selecting-items)
   * [ProjectWindowSelectedItemsChangedEvent](#projectwindowselecteditemschangedevent)
 * [Browse Dialog Filters](#browse-dialog-filters)
   * [Composite Filters](#composite-filters)
   * [Customizing Filters By Type ID](#customizing-filters-by-type-id)
   * [Customizing Filters By Flags](#customizing-filters-by-flags)
   * [Browse Places](#browse-places)
   * [Configure Filters in DAML](#configure-filters-in-daml)
 
   
## Overview

In Pro, content is represented as Items &#40;[Item topic 9110](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic9110.html)&#41;. There are two categories of Items:
 * Content that is stored in, or referenced by, the Project document. This content, is referred to as _project content_ (or project "items")* and includes maps, layouts, styles, toolboxes, folders, etc.
 * Content that is browsed by Pro and is external to the project. Content can be browsed from folders, portal and online, geodatabases, and toolboxes and includes text files, xml files, folders, database connection files, layer files, task files, mxds, sxds, etc. This content, is referred to as _external content_ (or external "items").

A complete list of the supported data types and items for Pro can be found [here](http://pro.arcgis.com/en/pro-app/help/projects/supported-data-types-and-items.htm)

*Content can also be included within Favorites at 2.0.

### Project Content

Project content, or project "items", lives **within** the project. At some point in time, _project_ content was either added or imported into the project from an external source or was created (and saved) in a Pro session. Once in a project, content can packaged and shared &#40;see [Project Package](http://pro.arcgis.com/en/pro-app/help/sharing/overview/project-package.htm)&#41;

In the API, project "items" all include the suffix `ProjectItem` in their class name and derive from `ArcGIS.Desktop.Core.Item` (by way of a couple of internal classes not relevant to the public API). Project item classes implement the interface `IProjectItem`, [topic 15851](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic15851.html), which is the required parameter type for adding and removing content to and from Pro: `Project.Current.AddItem(IProjectItem item)`, [topic 15947](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic15947.html), and `Project.Current.RemoveItem(IProjectItem item)`, [topic 15951](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic15951.html). Adding content to the project is discussed in detail in [ItemFactory and AddItem](#itemfactory-and-additem).

The public API currently provides the following project items:

<table>
<tr><th>Class</th><th>Namespace</th><th>Assembly</th></tr>

<tr><td><a href="https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic8950.html">FolderConnectionProjectItem</a></td><td>ArcGIS.Desktop.Catalog</td><td>ArcGIS.Desktop.Catalog.dll</td></tr>
<tr><td><a href="https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic8955.html">GDBProjectItem</a></td><td>ArcGIS.Desktop.Catalog</td><td>ArcGIS.Desktop.Catalog.dll</td></tr>
<tr><td><a href="https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic8987.html">LocatorsConnectionProjectItem</a></td><td>ArcGIS.Desktop.Catalog</td><td>ArcGIS.Desktop.Catalog.dll</td></tr>
<tr><td><a href="https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic9011.html">ServerConnectionProjectItem</a></td><td>ArcGIS.Desktop.Catalog</td><td>ArcGIS.Desktop.Catalog.dll</td></tr>
<tr><td><a href="https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic20313.html">StatisticalDataCollectionProjectItem</a></td><td>ArcGIS.Desktop.Catalog</td><td>ArcGIS.Desktop.Catalog.dll</td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td><a href="https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic9429.html">ReviewerBatchJobProjectItem</a></td><td>ArcGIS.Desktop.DataReviewer</td><td>ArcGIS.Desktop.DataReviewer.dll</td></tr>
<tr><td><a href="https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic9434.html">ReviewerResultsProjectItem</a></td><td>ArcGIS.Desktop.DataReviewer</td><td>ArcGIS.Desktop.DataReviewer.dll</td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td><a href="https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic11036.html">GeoprocessingProjectItem</a></td><td>ArcGIS.Desktop.GeoProcessing</td><td>ArcGIS.Desktop.GeoProcessing.dll</td></tr>
<tr><td><a href="https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic11042.html">HistoryProjectItem</a></td><td>ArcGIS.Desktop.GeoProcessing</td><td>ArcGIS.Desktop.GeoProcessing.dll</td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td><a href="https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic11105.html">LayoutProjectItem</a></td><td>ArcGIS.Desktop.Layouts</td><td>ArcGIS.Desktop.Layouts.dll</td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td><a href="https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic11937.html">MapProjectItem</a></td><td>ArcGIS.Desktop.Mapping</td><td>ArcGIS.Desktop.Mapping.dll</td></tr>
<tr><td><a href="https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic12322.html">StyleProjectItem</a></td><td>ArcGIS.Desktop.Mapping</td><td>ArcGIS.Desktop.Mapping.dll</td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td><a href="https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic13019.html">TaskProjectItem</a></td><td>ArcGIS.Desktop.TaskAssistant</td><td>ArcGIS.Desktop.TaskAssistant.dll</td></tr>
</table>

<!--
<tr><td><a href="https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic27468.html">BusinessAnalystProjectItem</a></td><td>ArcGIS.Desktop.Catalog</td><td>ArcGIS.Desktop.Catalog.dll</td></tr>

<tr><td><a href="https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#27480.html">HuffModelProjectItem</a></td><td>ArcGIS.Desktop.Catalog</td><td>ArcGIS.Desktop.Catalog.dll</td></tr>

<tr><td><a href="https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic27498.html">SegmentationProfileProjectItem</a></td><td>ArcGIS.Desktop.Catalog</td><td>ArcGIS.Desktop.Catalog.dll</td></tr>
<tr><td><a href="https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic27506.html">SegmentationProjectItem</a></td><td>ArcGIS.Desktop.Catalog</td><td>ArcGIS.Desktop.Catalog.dll</td></tr>
<tr><td><a href="https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic27511.html">SegmentationTargetGroupProjectItem</a></td><td>ArcGIS.Desktop.Catalog</td><td>ArcGIS.Desktop.Catalog.dll</td></tr>

-->

#### Project Units

Application units in Pro are represented by the `ArcGIS.Desktop.Core.UnitFormats.DisplayUnitFormat` class. The class contains both a measurement unit, `displayUnitFormat.MeasurementUnit`, for calculating measurements and a `displayUnitFormat.UnitFormatType` which controls how unit values are formatted. A DisplayUnitFormat can have one of 8 different UnitFormatTypes matching the same organization of units into [8 sub categories](https://pro.arcgis.com/en/pro-app/get-started/units-options.htm) as on the Project options "units" dialog. The first five unit unit formats are geographic measures that are used to describe locations on the earth, while the last three are page and symbol measures that refer to the placement of objects on a page:

 * UnitFormatType.Distance: Distance units specify distances between locations.
 * UnitFormatType.Angular: Anglular units specify distances on a sphere or spheroid.
 * UnitFormatType.Area: Area units measure the size of two-dimensional planes.
 * UnitFormatType.Location: Location units describe an absolute geographic location in x,y format. They are related to the coordinate system of the project.
 * UnitFormatType.Direction: Direction units reference a meridian to describe the spatial relationship between a direction and a reference axis.
 * UnitFormatType.Page: Page units, usually millimeters or inches, are used to arrange map elements on a layout page for printing.&#42;
 * UnitFormatType.Symbol2D: Symbol2D units are used to render dimensions of shapes, distance tolerances, and offsets both on a computer screen and on a printed map.&#42;
 * UnitFormatType.Symbol3D: Symbol3D units are used to render dimensions of shapes, distance tolerances, and offsets for three-dimensional symbols.&#42;&#42;

The list of available units of a given UnitFormatType, currently available in the current project, can be accessed via `DisplayUnitFormats.Instance.GetProjectUnitFormats(unit_type)` and the full list of all possible units, whether available in the current project or not, is accessed off  `DisplayUnitFormats.Instance.GetPredefinedProjectUnitFormats(unit_type)`. The returned collections correspond to the list of units shown on the Project options unit dialog and the full list of units associated with each unit type, also on the Project options dialog, respectively.

&#42;The list of available units is fixed and cannot be changed.

&#42;&#42;The list of available Symbol3D units corresponds to the list of available UnitFormatType.Distance units. Changes made to the list of distance units automatically appear in the list of 3D symbol display unit formats.

Project unit format collections can always be accessed, even when a project is **_not_** open, however, changes made to the different collections of project unit formats can only be persisted if a project is currently open.

In this example, both the full list of all available units and current list of units in the project, is retrieved (for all UnitFormatTypes) from the DisplayUnitFormats singleton instance:

```cs
  QueuedTask.Run(() => {
    var unit_formats = Enum.GetValues(typeof(UnitFormatType)).OfType<UnitFormatType>().ToList();
   
    //The full list of unit formats
    System.Diagnostics.Debug.WriteLine("Full list\r\n");
    foreach(var unit_type in unit_formats) {
       System.Diagnostics.Debug.WriteLine($"Format: {unit_type.ToString()}");
       var units = DisplayUnitFormats.Instance.GetPredefinedProjectUnitFormats(unit_type);
       foreach(var unit in units) {
          var line = $"{unit.DisplayName}, {unit.UnitName}, {unit.UnitCode}:: {unit.MeasurementUnit.Name}";
          System.Diagnostics.Debug.WriteLine(line);
       }
    }

   System.Diagnostics.Debug.WriteLine("\r\nProject list\r\n");
    foreach(var unit_type in unit_formats) {
       System.Diagnostics.Debug.WriteLine($"Format: {unit_type.ToString()}");
       var units = DisplayUnitFormats.Instance.GetProjectUnitFormats(unit_type);
       foreach(var unit in units) {
          var line = $"{unit.DisplayName}, {unit.UnitName}, {unit.UnitCode}:: {unit.MeasurementUnit.Name}";
          System.Diagnostics.Debug.WriteLine(line);
       }
    }
    ...
```

The list of which unit format choices are available for the current project can be updated via `SetProjectUnitFormats(replacement_list, replacement_default)` where "replacement_default" can be null. This is a complete replacement (not an add or update). Whatever entries are in the replacement list are set as the new list of available choices (accessed off the `GetProjectUnitFormats(...)` method). If a replacement default unit format is not specified (i.e. the replacement default parameter is null) then the existing default unit is retained. The entries in the "replacement list" must all be of the same UnitFormatType or an ArgumentException will be thrown. Attempting to change the list of units for Page, Symbol2D, and Symbol3D&#42; will throw an InvalidOperationException.

```cs
 //Must be on the QueuedTask.Run()
 //Get the full list of distance units
 var all_units = DisplayUnitFormats.Instance.GetPredefinedProjectUnitFormats(UnitFormatType.Distance);
 //keep units with an even factory code
 var list_units = all_units.Where(du => du.UnitCode % 2 == 0).ToList();
 //set them as the new distance unit collection. A new default is not being specified...
 DisplayUnitFormats.Instance.SetProjectUnitFormats(list_units);
 
```

&#42;Recall that the list of units for Page and Symbol2D are fixed and the list of available UnitFormatType.Symbol3D units is changed via the list of UnitFormatType.Distance units.

The currently selected default unit format for the given UnitFormatType can be accessed via `DisplayUnitFormats.Instance.GetDefaultProjectUnitFormat(unit_type)` and can be changed via `DisplayUnitFormats.Instance.SetDefaultProjectUnitFormat(displayFormatUnit)`. If a project is not currently open when SetDefaultProjectUnitFormat(...) is called, the change will be ignored. In this example, the list of current project default format units is retrieved and the default of each list is set to the last entry in each respective list (whether it is the current default or not):

```cs

 QueuedTask.Run(() => {
    var unit_formats = Enum.GetValues(typeof(UnitFormatType)).OfType<UnitFormatType>().ToList();
    foreach(var unit_type in unit_formats) {
       var current_default = DisplayUnitFormats.Instance.GetDefaultProjectUnitFormat(unit_type);
       //Arbitrarily pick the last unit in each unit format list
       var replacement = DisplayUnitFormats.Instance.GetProjectUnitFormats(unit_type).Last();
       DisplayUnitFormats.Instance.SetDefaultProjectUnitFormat(replacement);

       var line = $"{current_default.DisplayName}, {current_default.UnitName}, {current_default.UnitCode}";
       var line2 = $"{replacement.DisplayName}, {replacement.UnitName}, {replacement.UnitCode}";

       System.Diagnostics.Debug.WriteLine($"Format: {unit_type.ToString()}");
       System.Diagnostics.Debug.WriteLine($" Current default: {line}");
       System.Diagnostics.Debug.WriteLine($" Replacement default: {line2}");

    }

```

Changes can be made to individual DisplayUnitFormat instances to customize their properties (such as name, display name, abbreviation, and format parameters) Changes made to individual DisplayUnitFormat instances must be applied back to the project unit format collection, via `SetProjectUnitFormats(...)`, in order for them to be persisted. The exception is the default format unit. In this case, just the default unit can be updated by passing in an updated DisplayUnitFormat instance to the `SetDefaultProjectUnitFormat(...)` method. Changes made to any of the list of units or to individual units themselves are persisted by saving the current project otherwise the changes will be lost when the project is closed. Changes made to DisplayUnitFormats are limited to just the project, or projects, within which changes are made.

In this example, the unit's abbreviation is appended to the end of each unit's display name in the list of UnitFormatType.Angular unit types and then applied back to the current project:

```cs

QueuedTask.Run(() => {
    var angle_units = DisplayUnitFormats.Instance.GetProjectUnitFormats(UnitFormatType.Angular);
    //Edit the display name of each unit
    foreach(var unit in angle_units) {
        unit.DisplayName = $"{unit.DisplayName} ({unit.Abbreviation})";
    }
    //apply the units and set the default to be the first entry
    DisplayUnitFormats.Instance.SetProjectUnitFormats(angle_units, angle_units.First());

    //The project must be saved to persist the changes...
    ...
```

Addins interested in changes to the project units should subscribe to the `ArcGIS.Desktop.Core.Events.ProjectUnitFormatsChangedEvent` event. Any change to the lists of project units fires this event (whether changes were made to the Project unit format lists, defaults, or to display unit format properties). The ProjectUnitFormatsChangedEventArgs instance contains a `ProjectUnitFormatsChangedEventArgs.DefaultsChangedHint` property with a list of the UnitFormatTypes for those default values that were changed. 

Note that the DefaultsChangedHint will _always_ contain a list of _all_ UnitFormatTypes if any change was made to the units via the Project options units dialog. All current default units for the project get overrwritten on an 'Ok' triggering an event with all UnitFormatTypes added to the DefaultsChangedHint collection. Only if an add-in makes a specific change to a project unit default will the DefaultsChangedHint contain just the specific UnitFormatType (or Types) whose default(s) were changed.

```cs
 ArcGIS.Desktop.Core.Events.ProjectUnitFormatsChangedEvent.Subscribe((args) => {
    //A change was made to the project units via an add-in or from the Pro UI

    //Check the hint - NOte: DefaultsChangedHint will contain all 8 UnitFormatTypes if the event 
    //was triggered by an update off the Project options unit dialog
    foreach (var hint in args.DefaultsChangedHint) {
      //TODO - use the event hint as needed
    }
    ...
 });

```

### Portal Content

Portal content is any content that is retrieved from a portal or online. In the Pro UI, portal content shows up in the catalog pane on the "Portal" tab (and in a Catalog view with "Portal" selected in the breadcrumb\text box). Portal content, in the Pro API, is organized into 3 types*:

 * Items
 * Folders
 * Groups

Portal content derives from `ArcGIS.Desktop.Core.Portal.OnlineItem` [topic 18241](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic18241.html), which, in turn, derives from `ArcGIS.Desktop.Core.Item` [topic 9109](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic9109.html), the base class for all content in Pro. Note: the  `ArcGIS.Desktop.Core.Portal` namespace is in _both_ the ArcGIS.Desktop._Core_.dll and the ArcGIS.Desktop._Catalog_.dll assemblies.

&ast;Use `portal.GetSignOnUsername` to get portal user information and `portal.GetPortalInfoAsync` to get the logged on user (or anonymous) view of a portal [topic 19170](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic19170.html).

#### Portal Items

Of the 3 types in the API, "Items" are the primary content item and represent over 100 different content types that are currently supported by portal such as web maps, feature services, packages, styles, microsoft office document files, images, mxds, add-ins, and so on &#40;see [supported data types and items](http://pro.arcgis.com/en/pro-app/help/projects/supported-data-types-and-items.htm) and [PortalItemType enumeration](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic18154.html) for the complete list of "item" content types&#41;. Items are represented by the `ArcGIS.Desktop.Core.Portal.PortalItem` class [topic 18175](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic18175.html). Because PortalItem "is a" Item, it can be passed as the parameter to any of the class factories that consume items (eg MapFactory or LayerFactory) assuming that the provided item represents content of the correct type. Portal items can be retrieved either by a `portal.GetUserContentAsync` call or via a search using `portal.SearchForContentAsync`.

```c#

  var portal = ArcGISPortalManager.Current.GetActivePortal();
  var owner = portal.GetSignOnUsername();
  //get the user content
  var userContent = await portal.GetUserContentAsync(owner);
  //folders...
  foreach (var pf in userContent.PortalFolders) {
    ...

  //items
  foreach (var pi in userContent.PortalItems) {
    ...

```

Execute a query to retrieve all web maps visible to the user, within his or her organization:

```c#
 //assume signed on user is a member of an organization...
 //get the organization id
 var portalInfo = await portal.GetPortalInfoAsync();
 var orgid = portalInfo.OrganizationId;

 var query = PortalQueryParameters.CreateForItemsOfType(PortalItemType.WebMap);
 query.Limit = 100;
 query.OrganizationId = orgid;
 //query the organization for web maps...
 PortalQueryResultSet<PortalItem> results = await portal.SearchForContentAsync(query);
 
 //create a map (in Pro) from the first item
 var result = results.Results.First();
 QueuedTask.Run(() => {
    if (MapFactory.Instance.CanCreateMapFrom(result))
        MapFactory.Instance.CreateMapFromItem(result);
    ...
```

Portal items that represent file types such as packages, documents, style files, images, etc. can be downloaded to disk via the `portalItem.GetItemDataAsync` method. This retrieves the original item that (was uploaded) from portal and streams it to the file name you provide, on disk, as the parameter to GetItemDataAsync. Portal items that have no downloadable content will write out an empty file.

```c#
 //assume we query for some content
 var results = await portal.SearchForContentAsync(query);

 var portalItem = results.Results.First();//first item
 var folder = @"E:\Temp\Download\";
 var path = System.IO.Path.Combine(folder, portalItem.Name);

 //download the item
 await portalItem.GetItemDataAsync(path);

```

#### Portal Folders

Users can organize their portal or online content into _folders_. Folders are represented by the `ArcGIS.Desktop.Core.Portal.PortalFolder` class [topic 18157](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic18157.html) and can be retrieved via a `portal.GetUserContentAsync` method call (which can return all of a user's content including their folders and items). The corollary for `portal.GetUserContentAsync` in the Pro UI is the content retrieved for the "My Content" tab in either of the catalog pane or a catalog view.

```c#
 //Retrieve all the portal folders for the active user
 var portal = ArcGISPortalManager.Current.GetActivePortal();
 var owner = portal.GetSignOnUsername();
 //get the user content
 var userContent = await portal.GetUserContentAsync(owner);
 //folders...
 foreach (var pf in userContent.PortalFolders) {
    ...
```

#### Portal Groups

Users can also participate in groups. Groups are represented by the `ArcGIS.Desktop.Core.Portal.PortalGroup` class [topic 18157](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic18157.html) and those groups visible to a particular portal user can be retrieved via a `portal.GetGroupsFromUserAsync` method call. This corresponds to the content retrieved via the "Groups" tab in the catalog pane or view.

```c#
 //Retrieve all the groups visible to the current signed on user
 var owner = portal.GetSignOnUsername();
 var groups = await portal.GetGroupsFromUserAsync(owner);
 foreach (var group in groups) {
   ...
```

### External Content

Any content that can be browsed (and can be indexed by Pro _for_ browsing) is considered "external content". External content items derive from `ArcGIS.Desktop.Core.Item` same as project content items. External content items represent the many different file types or folder types (images, text files, file geodatabase folder, style files, zip archives, etc.) that can exist online or on a physical disk drive whether it can be added to Pro or not. For example, when enumerating the contents of a folder, items are returned for all the content, not just the Pro specific content.

Note: The majority of the external content types derive from Item via "Desktop.Internal" classes (as do project items)*. This is an implementation detail not relevant to the public API. Simply treat them as "Items" in your code because that is what they are. The underlying "Desktop.Internal" classes provide Catalog the functionality it needs to show special icons, customize context menus, provide browsing support (for containers) and that sort of thing.

*Some items are instantiated as "ProjectItem" classes directly by ItemFactory.Instance.Create. These are covered in the next section.

### ItemFactory and AddItem

Creating and adding content to a project is a three step process:

1. Create a content item using `ItemFactory.Instance.Create` using the path or url to the content (whether on disk or online). 

2. Test the returned content for `IProjectItem`* to see if it can be added to the project.

3. If it implements IProjectItem, add the content to the project via `Project.Current.AddItem`. AddItem returns true if the item was successfully added. 

Internally, the process of "adding" ensures the item is stored within the correct container (Maps for Maps, Layouts for Layouts, Toolboxes for Toolboxes, etc.) and is added to the internal project repository. Note: Project.Current.AddItem must be called within a QueuedTask lambda.

This example creates a layer file item and tests it to see if it can be added to the Project. (The test will fail and show the message box - layer files can only be added to _maps_ (with LayerFactory) - not projects)

```c#
  //test to see if a layer file can be added
  string path = @"E:\Pro\USA\Us_States.lyrx";
  Item item = ItemFactory.Instance.Create(path, ItemFactory.ItemType.PathItem);
  if (item is IProjectItem)
      QueuedTask.Run(() => Project.Current.AddItem((IProjectItem)item));
   else
      //A layer file can NOT be added to a project. It can only be added to a map
      MessageBox.Show($"{item.Path} cannot be added to a project", "Content");

```

*If you already know that an item is an IProjectItem (e.g. experience, familiarity, snippet, etc.) skip #2 and simply cast the returned item from ItemFactory Create directly. In this example, we know a folder connection is a IProjectItem:

```c#
 //Add a folder connection
 string path = @"E:\Pro";
 //Cast item to IProjectItem directly
 var folderItem = ItemFactory.Instance.Create(path) as IProjectItem;
 //Add it
 QueuedTask.Run(() => Project.Current.AddItem(folderItem));
```

Calls to `ItemFactory.Instance.Create` create the project item directly in the following cases:

 * FolderConnectionProjectItem (e.g. folders)
 * GDBProjectItem (e.g. .gdb, .sde files)
 * GeoprocessingProjectItem (e.g. .tbx, .gpkx, .pyt files)
 * LocatorsConnectionProjectItem (e.g. .loc files)
 * ServerConnectionProjectItem (e.g. .ags, .wcs, .wms, .wfs, .wmts files)
 * TaskProjectItem (e.g. task files)

However, these content items still **have to be added** to the project with AddItem. For example:

```c#
//These are equivalent workflows
string folderPath = "@C:\\myDataFolder";

//Get an IProjectItem for the folder
var folderItem = ItemFactory.Instance.Create(path) as IProjectItem;

//Or, get a FolderConnectionProjectItem for the folder
var folderItem = ItemFactory.Instance.Create(path) as FolderConnectionProjectItem;

-- MUST call Project.Current.AddItem if you want to add it! --

```

### ItemFactory and Import

Certain file types are silently imported when they are added to a project such as map packages or 10x formatted files (mxds, sxds, styles, etc.) that require conversion. External content types that support importing via the API implement `ArcGIS.Desktop.Core.IProjectMultiItem` &#40;refer to [topic 15858](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic15858.html)&#41; and can be passed to `Project.Current.ImportItem` to "add" the content to the project as well using the standard `Project.Current.AddItem` call. Generally, all 10x file formats that can be imported to Pro support IProjectMultiItem as well as map packages and server connection files.

Using either of `Project.Current.ImportItem` or `Project.Current.AddItem` with a IProjectMultiItem adds the content to the project*. However, in those cases where more than one item may be created in the project, ImportItem returns the enumeration directly whereas AddItem does not. The canonical case being an mxd that contains both a map and a layout will create two items in the project when it is added.

*Internally, AddItem calls ImportItem for any IProjectMultiItems to perform the "add". Use the overloaded option of ImportItem to add the map or layout to the project _without opening a default pane to display it_ &#40;refer to [ImportItem topic22150.html](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic22150.html)&#41;

For example, either of these workflows can be used to import an mxd into Pro:

```c#

  string mxd = @"E:\Pro\USA\OceanBasemap.mxd";
  //Either...
  var addItem = ItemFactory.Instance.Create(mxd, ItemFactory.ItemType.PathItem) as IProjectItem;
  await QueuedTask.Run(() => Project.Current.AddItem(addItem));
  
  //Or...
  var importItem = ItemFactory.Instance.Create(mxd, ItemFactory.ItemType.PathItem) as IProjectMultiItem;
  var items = await QueuedTask.Run(() => Project.Current.ImportItem(importItem));
  //and also Project.Current.ImportItem(importItem, false) to import and ~not~ open a pane

  //And, of course, MapFactory.Instance.CreateMapFromItem.... not shown

```

To check whether an item can use Project.Current.ImportItem, test for the presence of the IProjectMultiItem interface:

```c#
  var item  = ItemFactory.Instance.Create(itemPath, ItemFactory.ItemType.PathItem);
  //Can it be imported?
  if (item is IProjectMultiItem) {
     //yes it can
  }
  //Can it be added?
  else if (item is IProjectItem) {
     //yes it can
  }

```

### Items and Factories

The following factories provide "create" methods that consume Items: 

 * ArcGIS.Desktop.Mapping.MapFactory
 * ArcGIS.Desktop.Mapping.LayerFactory
 * ArcGIS.Desktop.Mapping.StandaloneTableFactory

This is useful if you are adding layer files or feature classes (as standalone tables) to a map or maps to a project _and_ have already retrieved an item to the external content at some earlier point in your workflow (e.g. you retrieved a layer file item from a browse of a folder connection). For example:

```c#
  //Use the MapFactory to create a map from an external item (e.g. a mapx file or and mxd)

  Item mapItem = ...   //retrieved earlier from ItemFactory or from browsing a folder...

  return QueuedTask.Run(() => {
        // verify that a map can be created from the item
        if (MapFactory.Instance.CanCreateMapFrom(mapItem)) {
          // creates a new map and adds it to the project.  Also opens the mapview
          MapFactory.Instance.CreateMapFromItem(mapItem);
        }
      });
```

Of course, you can also use overloads on LayerFactory and StandaloneTableFactory that take the physical path ("Uri") to the content ~without~ creating an item first

### Getting Item Content

#### GetItems  
Content can either be accessed via a `GetItems<T>` call on the parent item (for example a folder or geodatabase) or on the project instance &#40;or via portal as portal items, ref. [portal content](#portal-content)&#41;. If an item has children that can be enumerated with GetItems then its `IsContainer` property will be true. Calling GetItems on the project instance enumerates all of the _project items_ - that is, all of the content that has been added to the project at that point in time - whereas calling GetItems on a folder or geodatabase item, for example, enumerates all of the _external items_ that they each contain (regardless of whether the folder or geodatabase have been added to the project or not). GetItems on a "container" (like a folder or geodatabase) always searches one level deep. To perform a multi-level search (e.g. to drill down through a folder hierarchy), the returned Items should be tested for "IsContainer" equals true and their content likewise enumerated with GetItems (recursively) and so on.

As `GetItems<T>` is a generic function, it can be constrained to return only items of a particular type using its template parameter "T". This is especially useful when searching the content of the project for just items of a particular type. For example:

```cs
  //get just the maps - use MapProjectItem
  var maps = Project.Current.Getitems<MapProjectItem>();

  //Get a specific map
  var map = Project.Current.GetItems<MapProjectItem>().FirstOrDefault(
                                               m => m.Name == "Map 1");

  //get just the database connections - use GDBProjectItem
  var gdbs = Project.Current.Getitems<GDBProjectItem>();

  //get just the layouts - use LayoutProjectItem
  var layouts = Project.Current.Getitems<LayoutProjectItem>();

  //etc.

  //Just get them all - no constraints
  var allItems = Project.Current.GetItems<Item>();

```

As `GetItems<T>` returns an `IEnumerable`, the result can be extended with Linq expressions to further refine and filter the retrieved content. For example, this is a search on the first folder connection of a given name in the project for any mxd files it contains:

```c#

    //Declarations in a view model, for example
    private static readonly object _lock = new object();
    private ObservableCollection<Item> _mxdResults = = new ObservableCollection<Item>();

    ...
    //Call to BindingOperations to sync access to the ObservableCollection, eg in the ctor
    BindingOperations.EnableCollectionSynchronization(_mxdResults , _lock);
    ...

    ///<summary>Property for binding of search results</summary>
    public ObservableCollection<Item> MxdResults => _mxdResults ;

    /// <summary>Performs the search for mxds on the given folder</summary>
    private async Task SearchFirstFolderForMxdsAsync(string Folder) {
       // find the folder project item - Use Ling FirstOrDefault extension on the returned IEnumerable
       var folder = Project.Current.GetItems<FolderConnectionProjectItem>().FirstOrDefault(f => f.Path == Folder);
       await QueuedTask.Run(() => {
          lock(_lock) {
             _mxdResults.Clear();
             //Call GetItems to get the folder content (one level deep)
             foreach (var item in folder.GetItems()) {
                 if (item.Name.EndsWith("mxd"))
                    _mxdResults.Add(item);
             }
        }
     }

```

Content returned from GetItems are **snapshot** collections. They are not refreshed if the child content of given parent project item changes (e.g. a new file or feature class is added). Content must be re-queried.

Project also provides a `public Task<IEnumerable<Item>> SearchAsync(string query)` function that supports a keyword search of project item content based on the information that a given project item may contain in its metadata (e.g. in its keywords, tags, summary, etc.). Refer to [topic 9205](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic9205.html) in the API Reference.

#### FindItems

FindItems is useful when you already have a path or catalog path to an item on disk or in a geodatabase. FindItems first searches for the content in the Pro index (which includes content that has been added to the project). If the item <u>is</u> found in the index, the item <u>is</u> returned. If the item is _not_ found in the index, FindItems checks the path to assure the content is valid, and, if so, creates a new item. Additionally, if the path is either to a folder or a file geodatabase, then the item is added to the project and will be indexed. If the path is bad, null is returned.

```c#
 //retrieve a pdf
 var pdfPath = @"E:\Temp\Layout1.pdf";
 var pdf = Project.Current.FindItem(pdfPath);

 //retrieve a folder (the folder will be added to the project)
 var folderPath = @"E:\Data\SampleData";
 var folder = Project.Current.FindItem(folderPath);

 //retrieve a feature class and select it in the Catalog pane (assuming the catalog pane has focus)
 var fcPath = @"E:\Pro\CommunitySampleData\Interacting with Maps.gdb\Crimes";
 var fc = Project.Current.FindItem(fcPath);

```

If the item(s) is a project content item, it can be further cast to the relevant "ProjectItem" class (i.e. "project items" like map, style, layout, scene, toolbox, etc.) 

### Item Metadata

The Item class includes these two properties which provide access to the item’s metadata as an XML document in the ArcGIS metadata format.
 * [GetXml](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic17180.html)
 * [SetXml](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic17181.html)

An item’s metadata lets you document the item’s content. For example, you can describe where the item’s data came from, how recent it is, what processes have been run on it, what information is available in the fields of its attribute table, and how the item should be used including any legal disclaimers regarding that use. Learn more about viewing and editing metadata in ArcGIS Pro: [view and edit metadata](http://pro.arcgis.com/en/pro-app/help/metadata/view-and-edit-metadata.htm).

The item’s metadata is returned as a string representing the ArcGIS metadata XML document. Use that string to create an XML document that can be manipulated using the XML parser of your choice. For example, you can transform the provided XML to an HTML page that can be displayed outside of ArcGIS Pro. Or, you can use the XML parser’s methods to programmatically update the metadata content and save the changes back to the original item using the SetXml method. The metadata saved back to the item must be in the ArcGIS metadata format. 

The ArcGIS metadata format is documented in the **ArcGIS Metadata Toolkit**, which can be downloaded from the Esri Support site. The toolkit contains an XML DTD that defines the structure of an ArcGIS metadata XML document. It also contains an Excel spreadsheet that documents the elements, and indicates if they are populated automatically by ArcGIS, which metadata styles they participate in, where they appear in the metadata editor, and so on. Sample XML documents are also provided to help correlate the ArcGIS metadata format with standard XML formats such as the FGDC CSDGM and ISO 19115/19139 standards.

### Catalog Context

The context (usually "what is selected") of either the Catalog Pane or a Catalog View can be accessed via their `ArcGIS.Desktop.Core.IProjectWindow` interface &#40;see [topic 14659](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic14659.html)&#41;.

To retrieve the catalog pane or any catalog view use:
 * `Project.GetActiveCatalogWindow()` if you want the active catalog view. If no catalog view is active, this returns null.
 * `Project.GetCatalogPane()` if you want the catalog pane (whether it is active or not). Specify `createIfNecessary=false` if you do not the catalog pane created if it has not been created previously.
 * `FrameworkApplication.ActiveWindow` and test it for `IProjectWindow`. If the ActiveWindow _is_ an IProjectWindow it can be either of the catalog pane or a catalog view otherwise the IProjectWindow will be null. 
 * `FrameworkApplication.Panes` enumeration for a specific catalog view (active or not).

```c#
 //Get the active catalog window - either the pane ~or~ a catalog view
 var window = FrameworkApplication.ActiveWindow as ArcGIS.Desktop.Core.IProjectWindow
 if(window != null) {
  ...

 //Get the Catalog pane (whether it is the active window or not)
 var catalog = Project.GetCatalogPane();//will create the pane if needed
 ...

 //enumerate the panes collection
 foreach (var pane in FrameworkApplication.Panes) {
 ...
```

#### Getting Selected Items

Accessing an item selection requires the IProjectWindow (catalog pane or view) whose selection you want access and enumerating its `IEnumerable<Item> SelectedItems { get; }` property. Each catalog window maintains its own independent selection (view or the pane). Subscribe to the `ProjectWindowSelectedItemsChangedEvent` event to be notified of selection changes.

```c#
//Get the active catalog window - either the pane ~or~ a catalog view
var window = FrameworkApplication.ActiveWindow as ArcGIS.Desktop.Core.IProjectWindow
var item = window?.SelectedItems.First();
//do something with the selection...

//Get the Catalog pane (whether it is the active window or not)
var catalog = Project.GetCatalogPane();//will create the pane if needed
//get whatever is selected on it
var items = catalog.SelectedItems;

```

#### Selecting Items

Selection is performed on project items on the project tab of the catalog pane or catalog views. To perform a selection of items on a catalog window, use its `IProjectWindow.SelectItemAsync` method &#40;[topic19182.html](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic19182.html)&#41;. In no particular order:
 * Retrieve the item to be selected
 * Get the IProjectWindow (catalog pane or view) you want to select the item on
 * [Optional] Get the container you want the item selected _in_ (some items can live in more than one container)

Retrieve the item using any of the methods available for searching or browsing for items such as GetItems. The IProjectWindow should be acquired as described in the [Catalog Context](#catalog-context) above. The last parameter to SelectItemAsync is the container within which you want the specified item to be selected. Catalog content can, in some cases, be browsed either via its "primary" container or, because it may represented as a physical file or folder, via the Folders container (assuming that its parent folder has been added to the project). The same is true of geodatabase content, such as a feature class, which can be browsed via its parent geodatabase item within the "Databases" container or, possibly, the "Folders" container. 

When the SelectItemAsync `container` parameter is set to `null`, the first occurrence of the item found in any container is the one that is selected. If Multiple containers can hold a particular item, they will be searched in the same order as their visual order/arrangement within the catalog window (pane or view) you are selecting it in. For example, selecting a map or toolbox:

```c#
  //"projectWindow" can be either the catalog pane or a catalog view...
  //Maps only occur in the "Maps" container so no container need be specified
  string mapName = "Map";
  var map = Project.Current.GetItems<MapProjectItem>().FirstOrDefault(m => m.Name == mapName);
  projectWindow.SelectItemAsync(map, true, null);//optionally "await"

  //Select the toolbox in the Toolboxes container. Because it is searched
  //before "Folders", and null is specified, the toolbox within the Toolboxes container 
  //will be selected.
  string gpName = "Interacting with Maps.tbx";
  var toolbox = Project.Current.GetItems<GeoprocessingProjectItem>().FirstOrDefault(tbx => tbx.Name == gpName);
  projectWindow.SelectItemAsync(toolbox, true, null);//optionally "await"

```

**Specifying a Container**  

For those cases where the container within which you want a particular item selected cannot be inferred, the container must be specified. To access the container for use in selecting items, use `Project.Current.ProjectItemContainers` to enumerate through the available containers.

Containers have a localizable display name (their "Name" attribute) which is shown in the catalog windows as well as a non-localizable "type" or "Path" attribute. The "Path" attribute is the preferred attribute to use when identifying a specific container. It correlates with the value for the "key" parameter for `Project.Current.GetProjectItemContainer(string key)` as well. The complete set of containers in catalog is listed below along with their display name and path. 

Note: `Project.Current.ProjectItemContainers`, like many collections in Pro, is a snapshot selection. What that means is, depending on the actual content of a given project at any given point in time, the list of instantiated project containers can __vary__. In other words, depending on your project content, some containers can be null. (Databases, Folders, Layouts, Locators, Maps, Styles, and Toolboxes are always present). There are also non-visible internal project containers within the collection of containers which can be ignored.

#### Public Containers
<table>
<tr><td><b>Display Name (English)</b></td><td><b>Path or "Key" (Non-localizable)</b></td><td><b>Item content</b></td></tr>
<tr><td>Databases</td><td>GDB</td><td>Database content</td></tr>
<tr><td>Folders</td><td>FolderConnection</td><td>Files and Folders</td></tr>
<tr><td>Layouts</td><td>Layout</td><td>Layouts</td></tr>
<tr><td>Locators</td><td>LocatorsConnection</td><td>Locators</td></tr>
<tr><td>Maps</td><td>Map</td><td>Maps</td></tr>
<tr><td>Raster Function Templates</td><td>RasterFunctionTemplates</td><td>Raster function templates</td></tr>
<tr><td>Reviewer Batch Jobs</td><td>DataReviewerBatchJobs</td><td>Reviewer batch jobs</td></tr>
<tr><td>Reviewer Results</td><td>DataReviewerResources</td><td>Reviewer results</td></tr>
<tr><td>Servers</td><td>ServerConnection</td><td>Server connections</td></tr>
<tr><td>Styles</td><td>Style</td><td>Styles</td></tr>
<tr><td>Tasks</td><td>Task</td><td>Tasks</td></tr>
<tr><td>Toolboxes</td><td>GP</td><td>Toolboxes</td></tr>
<tr><td>Workflows</td><td>WorkflowConnection</td><td>Workflows</td></tr>
</table>

**Internal Containers** (non-visible)
<table>
<tr><td>DisplayUnitEnvironment</td><td>DisplayUnitEnvironment</td><td>Internal use</td></tr>
<tr><td>FindProviderSettings</td><td>FindProviderSettings</td><td>Internal use</td></tr>
<tr><td>Geoprocessing History</td><td>GPHistory</td><td>Internal use</td></tr>
<tr><td>Ortho Mapping</td><td>OrthoMappingWorkspace</td><td>Internal use</td></tr>
<tr><td>Reports</td><td>Report</td><td>Internal use</td></tr>
<tr><td>Raster Function History</td><td>RFxHistory</td><td>Internal use</td></tr>
</table>

Use the path attribute to select a given container from the collection or the key value with `GetProjectItemContainer` - depending on your project content some containers can be null:

```c#
 //Selecting the maps container
 var maps = Project.Current.ProjectItemContainers.First(c => c.Path == "Maps");
 //or with key
 maps = Project.Current.GetProjectItemContainer("Map");

 //Selecting the Folders container
 var folders = Project.Current.ProjectItemContainers.First(c => c.Path == "FolderConnection");
 folders = Project.Current.GetProjectItemContainer("FolderConnection");

//Selecting the Databases container
 var databases = Project.Current.ProjectItemContainers.First(c => c.Path == "GDB");
 databases = Project.Current.GetProjectItemContainer("GDB");
```

Assuming the desired item has been retrieved along with the relevant catalog window and container, perform the selection:
Select the given item in the container using its `SelectItemAsync` method.

```c#
  //retrieve a feature class and select it in the Catalog pane (assuming the catalog pane has focus)
  var fcPath = @"E:\Pro\CommunitySampleData\Interacting with Maps.gdb\Crimes";
  var fc = Project.Current.FindItem(fcPath);

  //Get the Folders container
  var folderContainer = Project.Current.GetProjectItemContainer("FolderConnection");

  //Select the fc
  var projectWindow = Project.GetCatalogPane();
  await projectWindow.SelectItemAsync(fc, true, folderContainer);

 //Get a toolbox and select it in the Folder container, assuming its parent
 //folder has been added to the list of Folders
 string gpName = "Interacting with Maps.tbx";
 var toolbox = Project.Current.GetItems<GeoprocessingProjectItem>().FirstOrDefault(tbx => tbx.Name == gpName);
 var folderContainer = Project.Current.ProjectItemContainers.First(c => c.Path == "FolderConnection");
 
 var projectWindow = Project.GetCatalogPane();
 await projectWindow.SelectItemAsync(toolbox, true, folderContainer);
 
```

#### ProjectWindowSelectedItemsChangedEvent

Subscribe to `ArcGIS.Desktop.Core.Events.ProjectWindowSelectedItemsChangedEvent` to be notified of selection changes on any catalog window (pane or views). The `ProjectWindowSelectedItemsChangedEventArgs` identifies the `IProjectWindow` and its DAML Id, that triggered the selection changed event. The IProjectWindow con the event args an be accessed to retrieve what is selected.

```c#
//register for selection changed (eg in a dockpane)
internal class LayoutEventSpyViewModel : DockPane {

    protected override Task InitializeAsync() {
ArcGIS.Desktop.Core.Events.ProjectWindowSelectedItemsChangedEvent.Subscribe((args) => {
        var names = string.Join(",", args.IProjectWindow.SelectedItems.Select(i => i.Name).ToList());
        //etc
      });
    ...
```

### Browse Dialog Filters  

ArcGIS Pro allows developers to programmatically create and configure browse dialog filters for use with the [`OpenItemDialog`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic8992.html) and [`SaveItemDialog`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic9001.html) to control what is visible and can be browsed. 

To create browse dialog filters, developers can either create an instance of the [`BrowseProjectFilter class`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic27531.html) configuring it with the item types they wish to filter for, or can use one of the many predefined filters, or can do both. In Pro, filters are identified by DAML ids which are registered in the _"esri_browseFilters"_ category in the respective DAML files for each Pro extension. 

To retrieve a Pro filter at runtime, use the `BrowseProjectFilter.GetFilter(filterName)` static method where `filterName` is the DAML id of the filter to be retrieved. Pro also provides an [ArcGIS.Desktop.Catalog.ItemFilters](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic8983.html) class which has a number of properties defined representing the DAML ids for filters for many of the most common ArcGIS Pro content types. Refer to [ProSnippets: Browse Dialog Filters](ProSnippets-Browse-Dialog-Filters) for usage examples of every ArcGIS Pro filter. By default, a new (unconfigured) BrowseProjectFilter will browse all file types supported by Pro.

```cs
 //Retrieve the pre-defined filter for all file types 
 var fileFilter = BrowseProjectFilter.GetFilter("esri_browseDialogFilters_browseFiles");
 fileFilter.FileExtension = "*.*";//restrict to specific extensions as needed
 fileFilter.BrowsingFilesMode = true;
 //Specify a name to show in the filter dropdown combo box - otherwise the name
 //will show as "Default"
 fileFilter.Name = "All Files";

 //This is equivalent to configuring a filter to retrieve all supported file types
 var defaultFilter = new BrowseProjectFilter();
 //Specify a name to show in the filter dropdown combo box - otherwise the name
 //will show as "Default"
 defaultFilter.Name = "All Pro Files";

 //Retrieve the pre-defined filter for adding content to a map using ItemFilters
 //Note: this is an example of a composite filter which is covered in the next
 //section
 var contentFilter = BrowseProjectFilter.GetFilter(ItemFilters.composite_addToMap);
 
 //Use the filter with the OpenItemDialog
 var dlg = new OpenItemDialog() {
    BrowseFilter = fileFilter, //or use defaultFilter or contentFilter...
    Title = "Browse Content"
 };
 //show the dialog and retrieve the selection if there was one
 if (!dlg.ShowDialog().Value)
   return;
 var item = dlg.Items.First();
```

#### Composite Filters

Filters can be combined with other filters to build your own composites. Composite filters show up as multiple entries in the Open and Save ItemDialogs filter combos - with each entry representing an individual filter contained within the overall composite. For example, the screenshot below shows the names of the individual filters comprising the `esri_browseDialogFilters_composite_addToMap` filter - identified by the `ItemFilters.composite_addToMap` member (and used in the example above):

 ![OpenItemDialogCombo](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Content/BrowseFilters/filter_names_combo.png)

To create a composite filter, add each individual filter to be used in the composite to the BrowseProjectFilter's `Filters` collection via its [`AddFilter`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic27543.html) method. In the following example a composite filter is created to browse for both .lyr and .lyrx files:

```cs	
  var compositeFilter = new BrowseProjectFilter();//this will be our composite
  //Add the Pro filter for .lyr files
  compositeFilter.AddFilter(BrowseProjectFilter.GetFilter(
                                          "esri_browseDialogFilters_layers_lyr"));
  //Add the Pro filter for .lyr _X_ files
  compositeFilter.AddFilter(BrowseProjectFilter.GetFilter(
                                          "esri_browseDialogFilters_layers_lyrx"));

  //Display the composite filter in an Open Item dialog
  var dlg = new OpenItemDialog {
    Title = "Open LYR and LYRX files",
    InitialLocation = @"E:\Pro",
    BrowseFilter = compositeFilter
  };
  bool? ok = dlg.ShowDialog();
```	

Notice that the names of both the filters show up in the browse dialog:

![compositeFilter](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Content/BrowseFilters/compositeFilter2.png)

#### Customizing Filters By Type ID

At its most granular level, filters work by filtering in (or out) items based on their underlying _type id_. Type ids are string identifiers assigned to each, individual, item _type_ in Pro to uniquely identify its given content _type_. Content _types_ include file types such as mxds, layer files, package types and so forth as well as geodatabase types and online types as well. Content type ids are declared in the Pro extension daml files within the `esri_item` category. The complete Pro type id reference can be found here: [ArcGIS Pro TypeID Reference](ArcGIS-Pro-TypeID-Reference). The corresponding type id for a given item is accessed via its [Item.TypeID](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic9141.html) property.

Content types can be added or removed to an existing filter via the `BrowseProjectFilter` [AddCanBeTypeId](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/index.html#topic27539.html) and [AddMustNotBeTypeId](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/index.html#topic27546.html) methods. Using our previous example, instead of making a composite filter to show .lyr and .lyrx files, we will instead modify the `esri_browseDialogFilters_layers_lyrx` filter to also include .lyr files. The example uses `BrowseProjectFilter.AddCanBeTypeId("layer_general")` to add the type id "layer_general" to the filter. `layer_general` is the corresponding type id for .lyr files:

```cs
  var layerFileFilter = BrowseProjectFilter.GetFilter(
                          "esri_browseDialogFilters_layers_lyrx"));
  //Add lyr files to this browse filter by type id
  layerFileFilter.AddCanBeTypeId("layer_general");
  //Provide a display name for the filter (optional)
  layerFileFilter.Name = "Layer Files (LYRX) and Layer Files (LYR)";
 
  //TODO: Show the OpenItemDialog as before...
```

Notice this is a single filter for both .lyr and .lyrx files and not a composite as before:

  ![BrowseFilterNamedDAMLParameter](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Content/BrowseFilters/LyrLyrx.png)


Type ids can also be used in-lieu of predefined filters to create your own custom browse experience from scratch. In the following example, the filter is configured to browse only for polygon features. Notice the use of `BrowseProjectFilter.AddCanBeTypeId("fgdb_fc_polygon")` to specify just polygon feature classes as the filtered type to be shown in the dialog:

```cs
  //In this case we do not use a pre-defined filter
  var polyFilter = new BrowseProjectFilter();//this will be our polygon-only filter
  polyFilter.AddCanBeTypeId("fgdb_fc_polygon");//filter only polygons
  polyFilter.Name = "Polygons only";

  //Display the filter in an Open Item dialog
  var dlg = new OpenItemDialog {
    Title = "Open Polygon Feature Classes",
    InitialLocation = @"E:\Pro",
    BrowseFilter = polyFilter
  };
  bool? ok = dlg.ShowDialog();
```
<br/>

 ![BrowseFilterPolygonsOnly](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Content/BrowseFilters/polygons_only_filter.png)


You can further configure the browsing behavior of the filter by enabling or disabling browsing into specific container types (such as file geodatabases or folders) using [AddDoBrowseIntoTypeId](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/index.html#topic27540.html) and [AddDontBrowseIntoTypeId](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/index.html#topic27542.html) respectively.

#### Customizing Filters By Flags

In conjunction with type ids, filters also allow similar customizations via predefined `BrowseProjectFilter.FilterFlags`. The complete set of available filter flags are found here: [BrowseProjectFilter.FilterFlag enumeration](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/index.html#topic27529.html). They work in exactly the same way as type ids except that the flags operate at a higher-level of granularity (than type ids). An individual flag typically represents the consolidation of multiple type ids where the name of the flag gives an indication of the respective content types it filters. For example the flags `BrowseProjectFilter.FilterFlag.FeatureClass`, `BrowseProjectFilter.FilterFlag.Layer`, and `BrowseProjectFilter.FilterFlag.AddToMap` represent feature class, layer file, and "all types suitable for adding to a map" content types respectively. In many cases they are synonymous with equivalent (predefined) filters declared in `ItemFilters`.

Use flags in the same way as you use type ids. Add or Exclude content types via the [AddCanBeFlag](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic27538.html) and [AddMustNotBeFlag](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic27545.html) methods and configure the browse behavior of containers with flags via [AddDontBrowseIntoFlag](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic27541.html). 

Use of flags is **not** mutually exclusive from the use of type ids. In fact, Flags can be combined with type ids to provide both a coarse and very fine grained level of filter customization. For example a flag can be used to "add" a large number of content types to a filter which can then be refined by excluding or including very specific content types via their type id. For example, here we create a browse filter to show all feature content _except_ polygon feature classes using a combination of the `BrowseProjectFilter.FilterFlag.FeatureClass` flag and `fgdb_fc_polygon` type id.

```cs
 var noPolyFilter = new BrowseProjectFilter();//this will be our polygon-only filter
 //Show all feature class types using the FeatureClass flag
 noPolyFilter.AddMustBeFlag(BrowseProjectFilter.FilterFlag.FeatureClass);
 //Refine the filter to exclude polygons
 noPolyFilter.AddMustNotBeTypeId("fgdb_fc_polygon");
 noPolyFilter.Name = "No Polygons";

 //Display the filter in an Open Item dialog
 var dlg = new OpenItemDialog {
    Title = "No Polygon Feature Classes",
    InitialLocation = @"E:\Pro",
    BrowseFilter = noPolyFilter
 };
 bool? ok = dlg.ShowDialog();
```
<br/>

 ![BrowseFilterNoPolygons](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Content/BrowseFilters/no_polygons_filter.png)

#### Browse Places

Browse places are the set of available nodes shown in the treeview (in the left pane) of the Open and Save item dialogs. There are currently three available "browse places" (all shown by default): A Project, Portal (or "Online"), and Computer browse place, each of which can be expanded to browse its content. Which browse places are _included_ "in" or _excluded_ "from" the dialog can be controlled via the `BrowseProjectFilter` [Includes](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic27560.html) and [Excludes](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic27557.html) collections. Add the string identifier of the browse place to be included or excluded from the corresponding collection to the relevant "Includes" or "Excludes" collection (see below). Note: Browse Places are _**always implicitly included**_ so "including" a browse place is, in reality, equivalent to a no-op. 

The project browse place node can be further refined by including or excluding individual item containers from within it by specifying _their_ container _path_ or "**key**" in the same "Includes" or "Excludes" collections. By default, all project containers are included in the Project browse place.

**Open and Save Item Dialog Browse Place Identifiers**  

<table>
<tr><th>Browse Place</th><th>Identifier</th><th>Notes</th></tr>
<tr><td>Project</td><td>project_browse_place_project</td><td>Can be customized via container keys</td></tr>
<tr><td>Portal (Online)</td><td>esri_browsePlaces_Online</td><td></td></tr>
<tr><td>Computer</td><td>esri_browsePlaces_Computer</td><td></td></tr>
</table>

In this example, the Project browse place is limited to showing just the Folders, Databases, Styles, and Servers containers. The Portal browse place has been excluded. The dialog is using a default browse project filter (no explicit filtering specified). The Project and Computer browse places did **not** have to be _explicitly_ included to be shown:

```cs
  var defaultFilter = new BrowseProjectFilter();

  //Exclude Portal. Project and Computer are implicitly included.
  defaultFilter.Excludes.Add("esri_browsePlaces_Online");

  //Customize the containers shown in the Project Browse Place.
  //Listing _any_ included container restricts the Project Browse Place to
  //showing _just those explicitly included_ in the list.
  defaultFilter.Includes.Add("FolderConnection");
  defaultFilter.Includes.Add("Style");
  defaultFilter.Includes.Add("GDB");
  defaultFilter.Includes.Add("ServerConnection");

  var dlg = new OpenItemDialog {
    Title = "Customized Browse Places",
    InitialLocation = @"E:\Pro",
    BrowseFilter = defaultFilter
  };
  bool? ok = dlg.ShowDialog();
```
<br/>

 ![BrowsePlacesCustomized](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Content/BrowseFilters/customized_browse_places.png)

Note: The complete list of project containers can be found in the [Public Containers](#public-containers) table in this document.

#### Configure Filters in DAML

BrowseProjectFilters can be declared in DAML in addition to being configured in code.  A new browse filter in DAML must be registered as a component with the `esri_browseFilters` Pro category. The newly added browse filter component specifies: 
 
 * A unique identifier. This will be specified as the "id" attribute. This string will be passed as a parameter to the BrowseProjectFilter constructor to create an instance of the filter.
 * A `<content>` child element containing:
   * `displayName` attribute.
   * `include` attribute that corresponds to the BrowseProjectFilter.Includes collection.
   * `exclude` attribute that corresponds to the BrowseProjectFilter.Excludes collection.
 * One or more filter configuration child elements, each of which can have multiple `<type>` child elements with an id attribute. These elements are used to build the "Allow" and "Deny" list of typeIDs and/or flags to display in the filter:
  
   * `<canBeTypeIds>` - TypeIDs that will be displayed by the filter. 
   * `<canBeFlags>` - Content type flags to be displayed by the filter.
   * `<mustNotBeTypeIds>` - Specific TypeIDs to be excluded by the filter.
   * `<mustBeFlags>` - Content type flags that browsed content must be
   * `<mustNotBeFlags>` - Content type flags that will be excluded
   * `<doBrowseIntoTypeIds>` - TypeIDs that you can browse into. For example, using the typeID "raster_tiff" will allow the filter to browse into tiff images.
   * `<dontBrowseIntoTypeIds>` - Specific TypeIDs to prevent from being browsable.
   * `<dontBrowseIntoFlags>` - Content type flags of containers not to be browsed into
	
As an example, here is a DAML code snippet that creates a new filter to display just line feature classes within File Geodatabases only:

```xml
  <ArcGIS>
    ...
    <categories>
     <updateCategory refID="esri_browseFilters">
       <insertComponent id="NewLineFeatures_Filter">
        <content displayName="Line feature class in FGDB" include="FolderConnection, GDB"
                 exclude="esri_browsePlaces_Online">
           <canBeTypeIds>
             <type id="fgdb_fc_line"/>
           </canBeTypeIds>
           <dontBrowseIntoFlags>
             <type id="DontBrowseFiles" /><!-- note this is a flag not a type id -->
           </dontBrowseIntoFlags>
	   <doBrowseIntoTypeIds>
	      <type id="database_fgdb" />
	   </doBrowseIntoTypeIds>
	 </content>
        </insertComponent>
    </categories>
    ....
```

With this filter defined in the add-in Config.daml, it is available for use at anytime (by any add-in) in the Pro session. Invoke the BrowseFilterClass constructor passing in the DAML id of the custom filter as its parameter - `NewLineFeatures_Filter` in this case.

```cs
 var customFilterFromDaml = new BrowseProjectFilter("NewLineFeatures_Filter");
 var dlg= new OpenItemDialog {
   Title = "Open Line Feature classes",
   InitialLocation = @"C:\Data",
   BrowseFilter = customFilterFromDaml
 };
 bool? ok = dlg.ShowDialog();
```
<br/>
	
![LineFCOnly](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Content/BrowseFilters/lineFGDB.png)

An example of creating a custom filter to display your own custom items can be found in the following ProGuide: [ProGuide: Custom items](https://github.com/esri/arcgis-pro-sdk/wiki/ProGuide-Custom-Items), step 6.
