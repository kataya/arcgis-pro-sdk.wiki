The Reports functionality in ArcGIS Pro is delivered through the ArcGIS.Desktop.Reports namespace in the ArcGIS.Desktop.Layouts assembly. This assembly provides classes and members that support managing reports, report elements and working with the report views. This includes creating new reports and report elements, modifying existing elements, managing selections, and report view control and navigation.

 * ArcGIS.Desktop.Reports namespace in the ArcGIS.Desktop.Layouts.dll
```
Language:      C#
Subject:       Reports
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          11/24/2020
ArcGIS Pro:    2.7
Visual Studio: 2017, 2019
```
<!-- This title is REQUIRED - DO NOT CHANGE -->
#### In this topic 

 * [Report class](#report-class)
 * [Reference an existing report](#reference-an-existing-report)
 * [Create a new report](#create-a-new-report)
    * [Summary](#summary)
    * [Report Datasource](#report-datasource)
       * [Sorting and Grouping data](#sorting-and-grouping-data)
    * [Design the report](#design-the-report)
       * [Report Template](#reporttemplate)
       * [Report Styling](#report-styling)
       * [Report Page](#report-page)
       * [Summary statistics](#summary-statistics)
 * [Report Sections](#report-sections)
    * [Create elements in a report section](#create-elements-in-a-report-section)
    * [Report element selection and navigation](#report-element-selection-and-navigation)	
 * [Report View class](#report-view-class)
    * [Activate a Report View](#activate-a-report-view)
* [Export a report](#export-a-report)
* [Related reports](#related-reports)
* [Supplemental pages](#supplemental-pages)
* [A complete, working example](#a-complete-working-example)

## Report class

The [Report](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic18662.html) class provides access to basic report properties, report elements, and export methods. Reports are stored within projects as report items (visible in the Catalog pane) and a project can contain many reports. Existing reports appear in the Catalog pane as individual project items, or as open (report) views. There can be multiple views open for a single report, though, same as with all other view types, only one report view can be active at any one time. 

## Reference an existing report
There are a two ways to reference an existing report in a project:  First, reference a report associated with an active report view, assuming there is one open and active in the application. The report is accessible off the ReportView's [Report](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30928.html) property (eg `ReportView.Active.Report`). If there is no active report view then "ReportView.Active" will be null.

```C#
//Reference a report associated with an active report view
ReportView activeReportView = ReportView.Active;
if (activeReportView != null)
{
  Report report = activeReportView.Report;
}
```

Second, reports can be accessed via their associated [ReportProjectItem](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic18672.html), located in the Catalog pane. Use [ReportProjectItem.GetReport](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic18677.html) to return the underlying Report. To activate the report (i.e. open a report view), call `ProApp.Panes.CreateReportPaneAsync(report);`. This is also covered in the [Activate a Report View](#activate-a-report-view) sub-section.

```C#
//Reference a report associated with a report project item
var reportItem = Project.Current.GetItems<ReportProjectItem>()
                             .FirstOrDefault(item => item.Name.Equals("Some Report Name"));

if (reportItem != null)
{
  //Get the report associated with the reportItem
  Report report = await QueuedTask.Run(() => reportItem.GetReport());
  //activate a view
  FrameworkApplication.Panes.CreateReportPaneAsync(report);//Must be called on the UI
}
```

## Create a new report

### Summary
Reports are created programmatically via the various [ReportFactory.Instance.CreateReport](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26301.html) method overloads. When a report is created a report project item is added to the Contents pane but it is not automatically opened in a new report view.  Call `FrameworkApplication.Panes.CreateReportPaneAsync(report)` to activate a new report view, as needed. FrameworkApplication.Panes.CreateReportPaneAsync must be called on the UI thread.

To create a new report with minimum parameters, use the overload that accepts a report name (string) and the [ReportDataSource](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/index.html#topic26274.html). Use the [ReportDataSource](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/index.html#topic26274.html) class to define properties such as the fields to be displayed in the report as well as a definition query that filters the underlying data. This is described in further detail in the [Report Datasource](#report-datasource) section:

```C#
//Create a new report using minimum properties
QueuedTask.Run(() =>
{
  var newReport = ReportFactory.Instance.CreateReport("New Report", reportDataSource);
//TODO use the report
});
```

You can also create a report with more advanced options by using a specific Report Template, styling options, field statistics, page size and margins. Detailed help on how to work with [ReportTemplate](#reporttemplate), [Report Styling](#report-styling) and [Report Page](#report-page) configurations are provided in the following sections.

```C#
   public Report CreateReport( 
   string name,
   ReportDataSource reportDataSource,
   CIMPage page,
   IEnumerable<ReportFieldStatistic> statistics,
   ReportTemplate template,
   string styling
)
```

Refer to the [Sorting and Grouping data](#sorting-and-grouping-data) section on how to sort and group report fields. You can also generate [summary statistics](#summary-statistics) for a report as well.

### Report Datasource

A Report is generated as a well-formatted, multipage representation of your data.  The [ReportDataSource](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26274.html) class represents the data source for a report. Use the [Report.DataSource](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26272.html) property to access its ReportDataSource.

```C#
var reportProjItem = Project.Current.GetItems<ReportProjectItem>().First(item => item.Name.Equals("USAReports"));
Report report = reportProjItem.GetReport();
ReportDataSource dataSource = report.DataSource;
```

To create a ReportDatasource, use one of two available constructors. The first constructor requires: a MapMember, an optional string definition query for features selection in the MapMember (pass an empty string if there is no definition query), a boolean that specifies if the existing selection (on the map member) should be used, and a collection of [CIMReportFields](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic16932.html) to include in the Report. The map member should point to either a standalone table or a feature layer.

```C#
//Get the MapMember whose datasource you want to use for the report
var featureLayerToUse = MapView.Active.Map.GetLayersAsFlattenedList().OfType<FeatureLayer>()
                                                       .FirstOrDefault(f => f.Name == "NewCities");
if (featureLayerToUse == null) return;
var listOfFields = new List<CIMReportField>
{
  new CIMReportField{Name = "STATE_NAME"},
  new CIMReportField{Name = "CITY_NAME"},
  new CIMReportField{Name = "ELEVATION"}
};
//Create the ReportDatasource using the MapMember, list of fields...
var reportDataSource = new ReportDataSource(featureLayerToUse, "", false, listOfFields);
```

The second constructor is similar, but takes a [CIMDataConnection](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic943.html) instead of a standalone table or feature layer map member. In this example, a CIMDataConnection is defined for a feature class "NewCities" within a local file geodatabase "TestingReports.gdb".

```C#
 //Get the file geodatabase
 Geodatabase geodatabase =  new Geodatabase(
                                 new FileGeodatabaseConnectionPath(new Uri(@"C:\Path\TestingReports.gdb")));

 //Build the CIMDataConnection
 CIMStandardDataConnection cimDataConnection = new CIMStandardDataConnection
 {
   WorkspaceConnectionString = geodatabase.GetConnectionString(),
   WorkspaceFactory = WorkspaceFactory.FileGDB,
   Dataset = "NewCities",
   DatasetType = esriDatasetType.esriDTFeatureClass
 };

 //Define fields to use for the ReportDataSource
 var listOfFields = new List<CIMReportField> {
	new CIMReportField{Name = "STATE_NAME"},
	new CIMReportField{Name = "CITY_NAME"},
	new CIMReportField{Name = "ELEVATION"}
  };

 //Create the ReportDataSource using the CIMDataConnection
 var reportDataSource = new ReportDataSource(cimDataConnection, "", false, listOfFields);
```

Once the ReportDataSource is constructed, call ReportFactory.Instance.CreateReport to generate the new Report:

```C#
//Create the ReportDataSource using the CIMDataConnection or MapMember
ReportDataSource reportDataSource = new ReportDataSource(cimDataConnection, "", false, listOfFields);
//Create a report
ReportFactory.Instance.CreateReport(reportName, reportDataSource);
```

Use the [Report.SetDataSource](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26265.html) to apply changes to the underlying report data source:

```C#
//On the QueuedTask
//Get the MapMember whose datasource you want to use for the report
var featureLayerToUse = MapView.Active.Map.GetLayersAsFlattenedList().OfType<FeatureLayer>().
						   FirstOrDefault(f => f.Name == "NewCities");
if (featureLayerToUse == null) return;

//Get the report whose datasource will be changed
var reportProjItem = Project.Current.GetItems<ReportProjectItem>().
						First(item => item.Name.Equals("USAReports"));
var report = reportProjItem.GetReport();

var listOfFields = new List<CIMReportField>
{
  new CIMReportField{Name = "STATE_NAME"},
  new CIMReportField{Name = "CITY_NAME"},
  new CIMReportField{Name = "ELEVATION"}
};
//Create the ReportDatasource using the MapMember, list of fields...
ReportDataSource rdsrc = new ReportDataSource(featureLayerToUse, "", false, listOfFields);
//Update the report's datasource
report.SetDataSource(rdsrc);

```

#### Sorting and Grouping data

Sorting organizes report records in alphabetical or numerical order based on the values in one or more fields. Grouping gathers together report records using a common value. Sorting and Grouping information is configured on each individual [CIMReportField](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic16932.html) added to the CIMReportField collection. Use the [CIMReportField.SortInfo](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic17046.html) and [CIMReportField .SortOrder](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic17047.html) properties

The collection is either passed to a ReportDataSource when it is being created or applied to an existing report via [Report.SetDataSourceFields](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26266.html):

```C#
//Must be on the QueuedTask
//Collection of fields where the CITY_NAME field is sorted in Ascending order
 var listOfFields = new List<CIMReportField>
{
  new CIMReportField{Name = "STATE_NAME"},
  new CIMReportField{Name = "CITY_NAME", SortOrder = 1, SortInfo = FieldSortInfo.Asc},
  new CIMReportField{Name = "ELEVATION"}
};

//To sort, either
//Create a ReportDatasource and create a report
var reportDatasource = new ReportDataSource(featureLayerToUse, "", false, listOfFields);
ReportFactory.Instance.CreateReport("report name", reportDatasource);

//Or, apply the sorting to an existing report via SetDataSourceFields
var existingReport = ...;
existingReport.SetDataSourceFields(listOfFields);
```

Grouping is defined similarly. Report data can be grouped on a common (repeating) value within the given field and is specified via the [CIMReportField.Group](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic16932.html) property. For example, this snippet is grouping a list of cities together based on which State they are in. As before, provide the list of CIMReportFields either as the parameter to a ReportDataSource when creating it or to an existing report via its SetDataSourceFields method:

```C#
 var listOfFields = new List<CIMReportField>
{
  new CIMReportField{Name = "STATE_NAME", Group = true}, //group on common state names
  new CIMReportField{Name = "CITY_NAME", SortOrder = 1, SortInfo = FieldSortInfo.Asc},
  new CIMReportField{Name = "ELEVATION"}
};
//To group, either
//Create a ReportDatasource and create a report
var reportDatasource = new ReportDataSource(featureLayerToUse, "", false, listOfFields);
ReportFactory.Instance.CreateReport("report name", reportDatasource);

//Or, apply the sorting to an existing report via SetDataSourceFields
var existingReport = ...;
existingReport.SetDataSourceFields(listOfFields);
```

Note: when a field is grouped, it is automatically sorted.

Fields on an existing report can also be grouped via the [Report.AddGroup](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26261.html) method. Grouping can be removed via [Report.RemoveGroups](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26264.html) passing in a list of one or more field names for which grouping will be removed. An overload of RemoveGroups allows you to specify a/the ReportSection(s) containing the group(s):

```C# 
 //On the QueuedTask
 //Add a Group.
 existingReport.AddGroup("STATE_NAME", true, true, "");
 //Remove a group
 existingReport.RemoveGroups(new List<string> { "STATE_NAME" });
```   

### Design the report

Predefined field placement and text color can be used to define the initial layout of the report upon creation without the need to alter each element individually. ReportTemplates, Report styling, page size, page orientation, and margin space options are available during report creation to expedite the report creation process. Summary statistics can also be defined.

#### ReportTemplate

Use the [ReportTemplateManager](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26327.html) class to dictate the location of elements within a report. ReportTemplateManager is a static class that allows you to access five pre-determined [ReportTemplates](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26318.html) available for use with Pro. Use the [GetTemplates](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26332.html) method, or its asynchronous equivalent [GetTemplatesAsync](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26333.html), to access them. Any one of these ReportTemplate choices can be passed as a parameter to ReportFactory.Instance.CreateReport.


The five templates available with Pro are:  
 1. **Attribute List**: Generates a list of rows, with columns for the chosen attributes. This is the default if **no** grouping is defined.  
 1. **Attribute List with Grouping**: Generates a list of rows, with columns for the chosen attributes, grouped by a unique field. This is the default if grouping **is** defined.  
 1. **Basic Summary**: Generates a list of the specified summary statistics. No individual rows are listed.  
 1. **Basic Summary with Grouping**: Generates a list of the specified summary statistics, grouped by a unique field. No individual rows are listed.  
 1. **Page Per Feature**: Generates a separate page for each feature, listing the chosen attributes.  

```c#
//Create report using the "Attribute List" ReportTemplate option.
var reportTemplate = ReportTemplateManager.GetTemplates().FirstOrDefault(rt => rt.Name == "Attribute List");
ReportFactory.Instance.CreateReport(
               ReportName, reportDataSource, reportCIMPage, reportFieldStats, reportTemplate, "Warm Tones");

```

#### Report Styling

With the Reports SDK, it is possible to designate the appearance properties of elements with one of four style options. Any one of these style options can be passed as a "string" to ReportFactory.Instance.CreateReport. The [ReportStylingManager](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26312.html) static class provides a [GetStylings](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26316.html) and a [GetStylingsAsync](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26317.html) method to access Pro's pre-determined styles. These are the four literal strings to use for the pre-determined styles:  

 1. No Styling  
 1. Black and White  
 1. Cool Tones  
 1. Warm Tones  

```c#
//Creates a report with the "Warm Tones" styling option.
ReportFactory.Instance.CreateReport(
            ReportName, reportDataSource, reportCIMPage, reportFieldStats, reportTemplate, "Warm Tones");
```

#### Report Page
You can modify the report page's height, width, units, or margins using the [CIMPage](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic3893.html) class. Pass in the configured [CIMPage](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic3893.html) object as a parameter to [ReportFactory.Instance.CreateReport](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26307.html):

```C#
//Create report using a custom CIMPage configuration.
var reportCIMPage = new CIMPage
{
  Units = LinearUnit.Inches,
  Height = 11,
  Width = 8.5,
  Margin = new CIMMargin { Bottom = 1, Top = 1, Left = .5, Right = .5},         
};
ReportFactory.Instance.CreateReport(ReportName, reportDataSource, reportCIMPage, reportFieldStats, 
                                                                    reportTemplate, "Black and White");
```

#### Summary Statistics

Summary Statistics that you can include in the report are:

 * **Count**: The count of all field values.
 * **Minimum**: The maximum field value.
 * **Maximum**: The minimum field value.
 * **Range**: The difference between the maximum and minimum field values.
 * **Sum**:  The sum of all field values.
 * **Mean**: The average of all field values.
 * **Median**: The middle value of all field values.
 * **Mode**: The most common value of all field values.
 * **StandardDeviation**:  The standard deviation of the field values.

[ReportFactory.Instance.CreateReport](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26307.html) method provides an overload for including summary statistics in your report. By default, summary statistics will be added to a ReportFooter or ReportGroupFooter section (depending on whether the summary statistics are being computed on a field that is grouped or not). 

```C#
public Report CreateReport( 
   string name,
   ReportDataSource reportDataSource,
   CIMPage page,
   IEnumerable<ReportFieldStatistic> statistics,
   ReportTemplate template,
   string styling
)
```

The IEnumerable&lt;[ReportFieldStatistic](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26254.html)&gt; parameter controls the statistic to generate for a given field. For each field that you need to generate a summary statistic for, a corresponding ReportFieldStatistic item must be provided in the ReportFieldStatistic collection parameter. Use [ReportFieldStatistic.Field](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26259.html) to define the field name and [ReportFieldStatistic.Statistic](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26260.html) to define the type of summary statistic to display. Statistic an enum is of type [FieldStatisticsFlag](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic16831.html). 

In the code snippet below, a summary statistic is being generated for the POP2000 field in a report on USA state information.

```C#
//Report field statistics
List<ReportFieldStatistic> reportFieldStats = new List<ReportFieldStatistic>{
	//Generate the total (sum) population statistics for the state in 2000
	new ReportFieldStatistic{ Field = "POP2000", Statistic = FieldStatisticsFlag.Sum }
};
//Set ReportDatasource object, style etc....
//Create report using the collection of ReportFieldStatistic
ReportFactory.Instance.CreateReport(ReportName, reportDataSource, null, reportFieldStats,
							reportTemplate, SelectedReportStyle);
```

To add summary statistics for a field to an _existing_ report, use [ReportElementFactory.Instance.CreateFieldStatisticTextElement](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30837.html). The parameters required for this method are:

 * A ReportFooter section of the report (see next section on report sections)
 * An envelope geometry that specifies the location at which to place statistic element on the report view
 * A ReportFieldStatistic object that defines the field and statistics info needed
 * A text symbol to be used to display the information on the report.

```C#
 var newReportFieldStatistics = new ReportFieldStatistic
{
  Field = "POP1990",
  Statistic = FieldStatisticsFlag.Maximum
};
//Get the ReportFooter
var mainReportSection = report.Elements.OfType<ReportSectionElement>().FirstOrDefault();
var reportFooter = mainReportSection1?.Elements.OfType<ReportFooter>().FirstOrDefault();
//Create field statistics
var ge = ReportElementFactory.Instance.CreateFieldStatisticTextElement(reportFooter, 
					newFieldEnvelope, newReportFieldStatistics, textSymbol);
```

## Report Sections

Each report is divided into sections to support arranging content in a consistent fashion. All reports contain a main [ReportSection](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30896.html) which can be accessed via the [Report.Elements](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30821.html) property. Retrieve the first element of type "ReportSection":


```C#
 //Either
 ReportSection mainReportSection = report.Elements.FirstOrDefault() as ReportSection;
 //or
 ReportSection mainReportSection = report.Elements.OfType<ReportSection>().FirstOrDefault();

```

The ReportSection contains a collection of child sections including:

 * A [ReportHeader](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30861.html)
 * A [ReportPageHeader](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30877.html)
 * A [ReportDetails](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30822.html)
 * A [ReportPageFooter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30872.html)
 * a [ReportFooter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30844.html). 

These five sections are available in the ReportSection by default. The ReportDetails section is where the attribute contents will be displayed.

![UnGroupedReport](https://Esri.github.io/arcgis-pro-sdk/images///ProConcepts-Reports/UnGroupedReport.png "Un-grouped report")

If the report is _grouped_ on an attribute, the following two sections also exist in the report:  

 * [ReportGroupHeader](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30855.html) 
 * [ReportGroupFooter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30849.html)
	
![GroupedReport](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts-Reports/GroupedReport.png "Grouped report")	

Summary statistics for a report are added to either the ReportFooter or the ReportGroupFooter sections. See [Sorting and Grouping data](#sorting-and-grouping-data) for how to group fields in a report and [Summary Statistics](#summary-statistics) for how to apply summary statistics.


```C#
 //Get the "ReportSectionElement"
 //ReportSectionElement contains the ReportHeader, ReportPageHeader, ReportDetails,
 //ReportPageFooter, ReportFooter sections.
 var mainReportSection = report.Elements.OfType<ReportSectionElement>().FirstOrDefault();

 //Get the ReportHeader
 var reportHeader = mainReportSection?.Elements.OfType<ReportHeader>().FirstOrDefault();

 //Get the ReportHeader
 var reportPageHeader = mainReportSection?.Elements.OfType<ReportPageHeader>().FirstOrDefault();

 //Get the "ReportDetails" within the ReportSectionElement. ReportDetails is where "fields" are.
 var reportDetailsSection = mainReportSection?.Elements.OfType<ReportDetails>().FirstOrDefault();

 //Get the ReportPageFooter
 var reportPageFooter = mainReportSection?.Elements.OfType<ReportPageFooter>().FirstOrDefault();

 //Get the ReportFooter
 var reportFooter = mainReportSection?.Elements.OfType<ReportFooter>().FirstOrDefault();
``` 

### Create elements in a report section

After obtaining a reference to a report, it can be modified by adding new content elements such as fields and statistics. It is important to understand the structure of a report and the report sections so that content elements can be added to the appropriate section(s). Report elements can be **static** (such as title or column header text) or **dynamic** (such as field values and statistics, chart frames, dynamic pictures, or attachments). Dynamic elements update with each report record or groups of records. 

Elements are created via the [ReportElementFactory](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30827.html) (a singleton). The _elementContainer_ parameter on the various ReportElementFactory methods identifies the section within which a particular element will be created. In all cases, when constructing an element, an Envelope that specifies the location of the element on the report must be provided. The ReportElementFactory.Instance provides the following methods for element creation:

 * [CreateAttachmentFrame](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30832.html): Creates an attachment frame element on a report from an envelope geometry.  If the report data source contains attachments, add an [AttachmentFrame](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic27690.html) to the ReportDetails section. Attachments are stored at the database level.
 * [CreateChartFrame](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30833.html): Creates a chartFrame element on a report from an envelope geometry. If the report data source is a map member and a chart frame already exists for the layer, insert a [ChartFrame](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic18556.html) into the Group Header, Group Footer, Report Header, or Report Footer.
 * [CreateDynamicPictureGraphicElement](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30834.html): Creates a dynamic picture element on a report from an envelope geometry. 
 * [CreateFieldStatisticTextElement ](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30837.html): Creates a field statistic dynamic text element on a report from an envelope geometry. Field statistics are added to summarize report records (Sum, Mean, Maximum, Count, etc) in the Group or Report Footer section. 
 * [CreateFieldValueTextElement](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30838.html): Creates a field value dynamic text element on a report from an envelope geometry. Field values are added to the Group Header, Group Footer, or Details section.
 * [CreateRectangleParagraphGraphicElement](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30839.html): Creates a graphic rectangle text element on a layout from an envelope geometry. This method allows you to create static text elements to any section of a report. The value does not change as the report records change. In this example, a field will be added to the ReportDetails section:


```C#
 //Must be on QueuedTask

 //Creates a new field value text element within the ReportDetails section of a report.
 //Field to add
 var newReportField = new CIMReportField
	{
	  Name = "POP1990",
	};
 //Create a field element in the ReportDetails section
 //Get the "ReportSectionElement"					
 var mainReportSection = report.Elements.OfType<ReportSectionElement>().FirstOrDefault();
 if (mainReportSection == null) return;

 //Get the "ReportDetails" within the ReportSectionElement. ReportDetails is where "fields" are.
 var reportDetailsSection = mainReportSection?.Elements.OfType<ReportDetails>().FirstOrDefault();
 if (reportDetailsSection == null) return;

 Envelope newFieldEnvelope = EnvelopeBuilder.CreateEnvelope(newMinPoint, newMaxPoint);

 //Create field
 var fieldGraphic = ReportElementFactory.Instance.CreateFieldValueTextElement(
                                      reportDetailsSection, newFieldEnvelope, newReportField);
```

### Report element selection and navigation

All report elements are contained in a ReportSection. To select elements in the report, access the ReportSection that contains the element and use the following methods to manipulate its element selection:

 * [ClearElementSelection](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30908.html)
 * [GetSelectedElements](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30909.html)
 * [SelectAllElements](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30910.html)
 * [SelectElements](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30911.html)
 * [GetElementsAsFlattenedList](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30727.html).  

When either getting or setting the selection, a collection of one or more elements is used. 

```C#
 if (ReportView.Active == null)
    return;
 var report = ReportView.Active.Report;

 // Find a field graphic in the ReportDetails section and zoom to it.
 //Get the "ReportSectionElement"					
 var mainReportSection = report.Elements.OfType<ReportSectionElement>().FirstOrDefault();
 if (mainReportSection == null) return;

 //Get the "ReportDetails" within the ReportSectionElement. ReportDetails is where "fields" are.
 var reportDetailsSection = mainReportSection?.Elements.OfType<ReportDetails>().FirstOrDefault();
 if (reportDetailsSection == null) return;
   
 var elements = reportDetailsSection.GetElementsAsFlattenedList();
 reportDetailsSection.SelectElements(elements);

 //Zoom to selection
 await QueuedTask.Run(() => reportView.ZoomToSelectedElements());
```

## Report View class
[Report views](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30913.html) are the primary interface used to display, navigate, select, and edit report elements in the report. The report being visualized in the view is accessed via the view's [Report](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30928.html) property (e.g. `ReportView.Active.Report`). Note that:
  
 * Multiple report views can reference the same report.
 * A report view may be open but may not be _active_.
 * The active view is not necessarily a report view.  

### Activate a Report View
Assuming a report view is open, but not active, iterate through the pane collection on the [FrameWorkApplication](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic10134.html) class, isolate the report pane of interest, and then active it. To open a **new view** (either for an existing report or a newly created report) call [FrameWorkApplication.Panes.CreateReportPaneAsync](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30718.html) method. Pane activation must be called on the UI thread:

```C#
 //Assume we want to open a view for a particular report or activate a view if one
 //is already open
 ReportProjectItem reportItem = Project.Current.GetItems<ReportProjectItem>()
                                         .FirstOrDefault(item => item.Name.Equals("some report"));
 if (reportItem != null)
 {
   Report report = await QueuedTask.Run(() => reportItem.GetReport());
        
  //Next check to see if a report view is already open that references the report
  foreach (var pane in ProApp.Panes)
  {
    var reportPane = pane as IReportPane; 

    //if not a report view, continue to the next pane
    if (reportPane == null)  //if not a report view, continue to the next pane
      continue;
    
    //if there is a match, activate the view
    if (reportPane.ReportView.Report == report) 
    {
      (reportPane as Pane).Activate();//Must be called on the UI
      return;
    }
  }
  //No pane found, activate a new one
  ProApp.Panes.CreateReportPaneAsync(report);
}
```

## Export a report

To export a report to a pdf format, use [Report.ExportToPDF](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26262.html). This method requires four parameters:  

 * The name of the output pdf file.
 * [PDFFormat](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic12064.html) to specify the options for the generated PDF (including full path).
 * [ReportExportOptions](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26291.html) to define export options such as page numbering (see below). 
 * A boolean parameter to specifying whether to use the current selected set of features.

 
```c#
 //On QueuedTask
 //var report = ...;

 //Create PDF format with appropriate settings
 var pdfFormat = new PDFFormat() {
    Resolution = 300;
    OutputFileName = Path.Combine(Project.Current.HomeFolderPath, report.Name)
 };

 //Define Export Options
 var exportOptions = new ReportExportOptions {
   ExportPageOption = ExportPageOptions.ExportAllPages,
   TotalPageNumberOverride = 12,
   StartingPageNumberLabelOffset = 0
 };
 var useSelection = true;
 report.ExportToPDF(report.Name, pdfFormat, reportExportOptions, useSelection);

```

ReportExportOptions has the following options:

 * [StartingPageNumberLabelOffset](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26299.html) property allows you to customize the starting page number of the exported pages. The reason to customize the starting page number would be if the report PDF is going to be included in a larger report.   For instance, if you needed to include a 3 page introduction to your report, the property would be set to 4. The first page of the exported report would start with a page number of 4 instead of 1. 
 * [TotalPageNumberOverride](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26300.html) property will specify the total page number for the report, taking into account the other pages in your larger report.
 * [ExportPageOption](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26298.html) property allows you to specify the collection of report pages to be exported. Use the [ExportPageOptions Enumeration](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26362.html) to set the collection type. 

| ExportPageOptions        	  | Description 						| 
| ------------- 			  |-------------						| 
| ExportAllPages			  | Export all pages. 					|
| ExportByPageRange			  | Export a custom page range.      	|
| ExportEvenPagesOnly 		  | Export even pages only.     		|
| ExportLastPage			  | Export the last page only. 			|
| ExportOddPagesOnly  		  | Export odd pages only.      		|
| ExportSelectedIndexFeatures | Export the selected index features. |
| ExportSelectedPage	      | Export the selected page.      		|
| ExportSelectedTOCPages	  | Export the selected TOC pages.      |

 * [CustomPages](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic26297.html) property is used in-conjunction with ExportPageOption = ExportPageOptions.ExportByPageRange. Use a hypen "-" to delimit a page range and a comma-delimited list to include multiple pages. The two can be combined. For example, "1-3" would export pages 1-3. The value "1-3,5,9-11" would export pages 1-3, 5, and 9-11. 

## Related reports

Data sources with defined relates or relationship classes can be added to show additional information about your main report. A report can have multiple related reports. For example, assuming a report about US states, there could be related reports for US counties and US cities included as well. The [Report.AddRelatedReport](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic29353.html) method supports adding a related report. Adding a related report is similar to creating a report, with parameters for the related report data source, field properties, template, and styling.

```C#
public void AddRelatedReport( 
   string relateName,
   string relateTitle,
   string insertSectionName,
   CIMReportDataSource reportDataSource,
   CIMReportElementFieldProperties[] statProperties,
   string templatePath,
   string styling
)
```

## Supplemental pages

Supplemental pages provide additional information for the report including a table of contents, an acknowledgment and credits page, or a map. Supplemental pages are Layout views which must already exist in the project. Use [Report.AddLayoutPage](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30816.html) to insert a supplemental page below the main report section.  

Note: Supplemental pages are represented as report sections. When these pages are added to a report, the view updates to show a Report _Document_ view. This view shows a list of all report sections. Unlike the main report, supplemental page sections can be moved. [Report.MoveReportSectionElement](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic30817.html) will move these sections to a new location in the report document.

Supplemental pages are also by-ref. Any updates made to the underlying layouts will be reflected in the final PDF export.

## A complete working example

A complete working example of creating a report from a data source and then modifying it to include new attribute fields is provided in this sample:
[CreateReport](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Layouts/CreateReport)